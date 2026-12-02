# Оновлення й резервні копії

## Що бекапити

| Що | Обов'язково | Де зберігати |
|---|---|---|
| База даних | так | Backblaze B2, зашифровано (автоматично) |
| `ENCRYPTION_KEY` | так | менеджер паролів, **окремо** від бази |
| `.env` | бажано | менеджер паролів / офлайн, поза git |
| CA-сертифікати MQTT | якщо використовуються | разом із `.env` |
| Приватний ключ `age` | так, якщо ввімкнено бекапи | офлайн-копія + `/etc/platform/age.key` |

Разом база й ключ дають повний доступ до секретів інтеграцій — тому їх не
можна тримати в одному місці. У дампі є персональні дані (Telegram ID, імена),
конфігурація й зашифровані секрети.

У копію потрапляє лише те, що потрібно для відновлення роботи: користувачі,
інтеграції, чати, підписки, заявки та стан моніторингу. **Історія не
копіюється**: черга подій, журнал аудиту, історія перевірок інтеграцій і
тимчасові діалоги майстра. Після відновлення вони порожні, а карти й
сповіщення з'являються самі на першому опитуванні інтеграції.

## Автоматичні копії в Backblaze B2

Після налаштування платформа сама щодня знімає копію БД, шифрує її та
завантажує в хмарне сховище. Копії робляться **на сервері, поза Docker**, тому
працюють, навіть якщо бот або моніторинг зупинені.

### Як це працює

1. `pg_dump -Fc` знімає узгоджений знімок БД (запис не блокується).
2. Дамп перевіряється: читається `pg_restore`, містить історію міграцій і дані.
   Дані історичних таблиць пропускаються (схема лишається).
3. `age` шифрує файл публічним ключем — у хмару їде лише шифротекст.
4. `rclone` завантажує файл у Backblaze B2 і звіряє розмір.
5. Старі копії видаляються за розкладом, але **лише після** успішного
   завантаження нової.

Перед стартом скрипт перевіряє вільне місце (типово потрібно 3 GB): під час
роботи в `/var/lib/platform` лежать і дамп, і шифротекст.

| Коли | Що | Скільки зберігається |
|---|---|---|
| щодня о 03:15 | добова копія | 7 останніх |
| перша копія тижня | тижневий знімок | 4 останніх |
| перша копія місяця | місячний знімок | 3 останніх |
| перед оновленням | `pre-update` копія | 10 останніх |
| щодня о 12:00 | перевірка свіжості | — |

Час — Europe/Kyiv. Якщо сервер був вимкнений, пропущений запуск виконається
після ввімкнення (`Persistent=true`).

### Що потрібно

- Акаунт [Backblaze B2](https://www.backblaze.com/cloud-storage) — картка не
  потрібна, перші 10 GB безкоштовні. Копія невелика — типово одиниці MB, бо
  історія в неї не входить.
- `rclone` і `age` на VPS.
- 10–15 хвилин на налаштування.

### Крок 1. Бакет і ключ B2

1. Зареєструйтеся й відкрийте **B2 Cloud Storage → Buckets → Create a Bucket**.
2. Назва — унікальна в межах B2, доступ — **Private**.
3. **File Lock вимкніть** — інакше ротація не зможе видаляти старі копії.
4. **Application Keys → Add a New Application Key**:
   - ім'я `platform-backup`;
   - доступ лише до створеного бакета;
   - права Read and Write.
5. Збережіть `keyID` і `applicationKey` — секрет показується один раз.

### Крок 2. Пакети на VPS

```bash
curl https://rclone.org/install.sh | sudo bash
sudo apt update && sudo apt install -y age      # Debian/Ubuntu
# sudo dnf install -y age                        # Fedora/RHEL
docker compose version
```

### Крок 3. Ключ age

```bash
sudo install -d -m 0700 /etc/platform
sudo age-keygen -o /etc/platform/age.key
sudo chmod 600 /etc/platform/age.key
sudo age-keygen -y /etc/platform/age.key        # публічний ключ age1…
```

Публічний ключ потрібен для шифрування (змінна `AGE_RECIPIENT`). Приватний
(`AGE-SECRET-KEY-…`) — для відновлення: збережіть його в менеджері паролів і
на офлайн-носії. **Без приватного ключа копії неможливо розшифрувати.**

### Крок 4. rclone

```bash
sudo rclone --config /etc/platform/rclone.conf config create b2 b2 \
  account=<keyID> key=<applicationKey> hard_delete=true
sudo chmod 600 /etc/platform/rclone.conf

sudo rclone --config /etc/platform/rclone.conf lsd b2:<bucket>
```

`hard_delete=true` обов'язковий: інакше B2 тримає приховані версії видалених
файлів, і місце не звільняється.

### Крок 5. Налаштування й таймери

З теки репозиторію:

```bash
sudo bash ops/install.sh
sudo nano /etc/platform/platform.env
```

Заповніть `BOT_TOKEN`, `ADMIN_CHAT_ID` (або `SUPER_ADMIN_IDS`), `AGE_RECIPIENT`
і `RCLONE_DEST` (наприклад, `b2:<bucket>/telegram-monitoring`). Повний перелік —
[Змінні оточення](env.md#резервне-копіювання-ops).

`install.sh` створює `/etc/platform/platform.env` з правами `600`, каталоги
`/var/lib/platform` і `/var/log/platform`, ставить команди
`platform-backup`/`platform-verify-restore`/`platform-alert` і вмикає таймери.

!!! warning "Редагуйте файл на сервері"

    `platform.env` має бути у UTF-8 **без BOM** і з LF. Якщо зберегти його в
    Windows-редакторі, bash видає `line 1: #: command not found` (BOM) або
    отримує зайвий `\r` у кожному значенні. Правте через `sudo nano
    /etc/platform/platform.env`; виправлення: `sudo sed -i '1s/^\xef\xbb\xbf//' …`
    для BOM і `sudo sed -i 's/\r$//' …` для CRLF.

### Крок 6. Перший запуск

```bash
sudo platform-alert "Перевірка алертів: бекапи налаштовано"
sudo systemctl start platform-backup.service
sudo journalctl -u platform-backup -n 100 --no-pager
sudo platform-verify-restore
```

У лозі має бути `Готово: daily/platform-….dump.age`, у B2 — файл `.dump.age`,
`.sha256` і `.manifest.txt`. `platform-verify-restore` завантажить копію,
розшифрує її, відновить у тимчасову БД і видалить її — продуктивна БД не
змінюється.

!!! tip "Перевіряйте відновлення"

    Бекап, який жодного разу не відновлювали, — це не бекап. Запускайте
    `sudo platform-verify-restore` раз на місяць (або після зміни ключа чи
    сховища).

## Щоденна експлуатація

```bash
# розклад і статус
systemctl list-timers 'platform-backup*'

# останній запуск і лог
journalctl -u platform-backup -n 50 --no-pager
sudo tail -n 50 /var/log/platform/backup-$(date +%F).log

# ручний запуск
sudo platform-backup daily

# перевірка свіжості (маркер + наявність файлу в B2)
sudo platform-backup check
```

Перед оновленням обов'язково:

```bash
sudo platform-backup pre-update
```

Копія ляже в `pre-update/` і не перезапише щоденну. Якщо в цей момент іде
щоденний бекап, команда зачекає до 5 хвилин.

### Сповіщення

Про збої платформа пише **напряму в Telegram** — без БД і без бота, тому
повідомлення доходить, навіть коли стек лежить. Одержувач — `ADMIN_CHAT_ID`, а
якщо там `0` — перший ID зі `SUPER_ADMIN_IDS`. Успішні копії типово не
сповіщаються; `NOTIFY_SUCCESS=true` вмикає щоденний звіт.

Перевірити канал: `sudo platform-alert "тест"`.

## Відновлення

### Тестове (без ризику)

```bash
sudo platform-verify-restore
```

Скрипт бере останню добову копію, звіряє `sha256`, розшифровує її, відновлює в
тимчасову БД на тому ж кластері, порівнює кількості з маніфестом і видаляє
тимчасову БД. Можна вказати конкретний файл:

```bash
sudo platform-verify-restore b2:<bucket>/telegram-monitoring/weekly/platform-2026-W49.dump.age
```

### Справжнє відновлення

!!! warning "Відновлення замінює БД"

    Усе, що з'явилося після дампа, буде втрачено. Якщо поточна БД частково
    жива — спершу зніміть її копію.

Спершу отримайте й розшифруйте копію:

```bash
RCLONE_CONFIG=/etc/platform/rclone.conf \
  rclone lsf --files-only b2:<bucket>/telegram-monitoring/daily | LC_ALL=C sort

NAME=platform-2026-12-02.dump.age          # виберіть потрібну копію
RCLONE_CONFIG=/etc/platform/rclone.conf \
  rclone copyto "b2:<bucket>/telegram-monitoring/daily/$NAME" "./$NAME"
RCLONE_CONFIG=/etc/platform/rclone.conf \
  rclone copyto "b2:<bucket>/telegram-monitoring/daily/$NAME.sha256" "./$NAME.sha256"
sha256sum -c "$NAME.sha256"
age --decrypt -i /etc/platform/age.key -o backup.dump "$NAME"
```

Далі — з теки репозиторію:

```bash
# 1. Зупинити сервіси, щоб ніхто не писав у БД
docker compose stop bot-service monitoring-service

# 2. Зберегти поточний стан (рекомендовано)
docker compose exec -T postgres sh -c \
  'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc' > before-restore.dump

# 3. Перестворити порожню БД
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -v ON_ERROR_STOP=1 \
  -c "DROP DATABASE IF EXISTS \"$POSTGRES_DB\" WITH (FORCE);" \
  -c "CREATE DATABASE \"$POSTGRES_DB\" OWNER \"$POSTGRES_USER\";"'

# 4. Роль monitoring (у дамп однієї БД ролі не входять)
docker compose exec -T postgres sh <<'EOF'
set -e
exists=$(psql -U "$POSTGRES_USER" -d postgres -tAc \
  "SELECT 1 FROM pg_roles WHERE rolname = '$MONITORING_DB_USER'")
if [ "$exists" = "1" ]; then
  psql -U "$POSTGRES_USER" -d postgres -c \
    "ALTER USER \"$MONITORING_DB_USER\" WITH PASSWORD '$MONITORING_DB_PASSWORD'"
else
  psql -U "$POSTGRES_USER" -d postgres -c \
    "CREATE USER \"$MONITORING_DB_USER\" WITH PASSWORD '$MONITORING_DB_PASSWORD'"
fi
EOF

# 5. Відновити дані
docker compose exec -T postgres sh -c \
  'pg_restore -U "$POSTGRES_USER" -d "$POSTGRES_DB" --no-owner' < backup.dump

# 6. Базові права monitoring (рівень БД/схеми в дамп не потрапляє)
docker compose exec -T postgres sh <<'EOF'
set -e
psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1 <<SQL
GRANT CONNECT ON DATABASE "$POSTGRES_DB" TO "$MONITORING_DB_USER";
GRANT USAGE ON SCHEMA public TO "$MONITORING_DB_USER";
GRANT SELECT ON ALL TABLES IN SCHEMA public TO "$MONITORING_DB_USER";
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO "$MONITORING_DB_USER";
SQL
EOF

# 7. Підняти стек і перевірити
docker compose up -d
docker compose ps
docker compose logs --since=5m bot-service | grep -iE 'flyway|Самоперевірка|error'
```

Після відновлення перевірте: `/myintegrations` показує інтеграції, карти
оновлюються, у системному чаті немає потоку помилок. Якщо сервіс не стартує з
повідомленням про `ENCRYPTION_KEY` — у `.env` інший ключ, ніж на момент копії.

Що очікувати після відновлення:

- карти й сповіщення з'являються на першому опитуванні інтеграції (до
  інтервалу опитування, типово 180 с);
- журнал `/audit` порожній, черга подій теж — старі сповіщення не повторюються;
- заявки й зміни, зроблені між дампом і аварією, втрачено: користувачі подають
  їх знову.

!!! warning "Відновлення на чистому сервері"

    Якщо база створюється з нуля, службовий користувач `monitoring` має існувати
    до старту сервісів — інакше Monitoring Service не підключиться. На новому
    томі його створює init-скрипт PostgreSQL при першій ініціалізації; при
    відновленні в уже наявний кластер він там буде.

## Оновлення версії

1. **Копія перед оновленням** — обов'язково:

   ```bash
   sudo platform-backup pre-update
   ```

2. Зберегти поточні образи під версією, щоб було куди відкотитися:

   ```bash
   docker tag monitoring-bot:latest monitoring-bot:2026-12-01
   docker tag monitoring-service:latest monitoring-service:2026-12-01
   ```

3. Зібрати нові jar і образи (Maven → `docker build`).
4. Підняти стек:

   ```bash
   docker compose up -d
   ```

   Міграції застосуються автоматично на старті. Якщо міграція не пройшла,
   сервіс не підніметься — дивіться логи, це краще за «піднявся, але зіпсована
   схема».

5. Перевірити: healthcheck, логи, одну карту в чаті, `/sysstatus`.

### Відкат

```bash
docker tag monitoring-bot:2026-12-01 monitoring-bot:latest
docker tag monitoring-service:2026-12-01 monitoring-service:latest
docker compose up -d
```

!!! danger "Відкат коду не відкочує міграції"

    Flyway не виконує «вниз» автоматично. Якщо нова версія змінила схему,
    після відкату коду потрібно відновити базу з pre-update копії. Тому пункт 1 —
    не формальність.

## Ретенція даних

Старі записи прибираються автоматично раз на добу:

| Що | Змінна | Типово |
|---|---|---|
| Оброблені події черги | `OUTBOX_RETENTION_DAYS` | 10 днів |
| Журнал аудиту | `AUDIT_RETENTION_DAYS` | 30 днів |
| Історія перевірок інтеграцій | `CHECK_RETENTION_DAYS` | 10 днів |

`0` вимикає очищення — база ростиме. Для невеликої інсталяції дефолтів
достатньо; якщо диск заповнюється, зменшуйте ці значення, а не видаляйте
таблиці вручну.

!!! note "Ретенція й розмір резервної копії"

    Історія (`outbox_events`, `audit_log`, `integration_checks`) у резервну
    копію не потрапляє, тому її розмір на копію не впливає. Ретенція лише
    тримає під контролем диск сервера. Зображення карт `IMAGE` зберігаються в
    базі окремим рядком на підписку, а не в історії подій, тож вона не
    роздувається.

    Якщо ви хочете зберігати аудит у копіях — приберіть `audit_log` зі змінної
    `BACKUP_EXCLUDE_TABLE_DATA` у `/etc/platform/platform.env`
    ([Змінні оточення](env.md#резервне-копіювання-ops)).

## Логи

Файли лежать на хості в `data/bot` і `data/monitoring`, ротація — 10 MB на
файл, 31 день, стиснення `.gz`. Розмір теки варто тримати під контролем:

```bash
du -sh data/bot data/monitoring
```

Логи резервного копіювання — `journalctl -u platform-backup` і
`/var/log/platform/`. Вони не входять у хмарний бекап.
