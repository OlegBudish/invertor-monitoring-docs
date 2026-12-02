# Розгортання

## Що потрібно

- VPS з Linux і встановленими Docker + Docker Compose.
- Токен бота від [@BotFather](https://t.me/BotFather).
- Ваш Telegram User ID (дізнатися можна в будь-якого «ID-бота»).
- Бажано — група для системних сповіщень адміністраторів (її `chat_id`
  від'ємний).
- Домен **не обов'язковий**: бот працює через long polling, вхідні порти
  назовні не потрібні.

## Вимоги до сервера

| Параметр | Мінімум | Комфортно |
|---|---|---|
| CPU | 1 vCPU | 2 vCPU |
| RAM | 1 GB | 2 GB |
| Диск | 10 GB | 20 GB |
| Swap | 1 GB (рекомендовано) | 2 GB |

Контейнери обмежені по пам'яті (приблизно 192 MB для PostgreSQL і по 384 MB для
ботів), тож на 1 GB усе працює, але запас невеликий. **Зі зростанням кількості
інтеграцій і чатів конфігурацію доведеться піднімати**: більше пам'яті під
JVM-купи й CPU на опитування джерел та рендер карт-зображень.

## Крок 1. Підготувати `.env`

```bash
cp .env.example .env
chmod 600 .env
```

Мінімум, що треба заповнити:

| Змінна | Що вписати |
|---|---|
| `BOT_TOKEN` | токен від @BotFather |
| `SUPER_ADMIN_IDS` | ваш Telegram User ID (можна кілька через кому) |
| `ADMIN_CHAT_ID` | id групи для системних сповіщень; `0` — вимкнено |
| `DB_PASSWORD` | пароль користувача бази `bot` |
| `MONITORING_DB_PASSWORD` | пароль користувача `monitoring` |
| `ENCRYPTION_KEY` | `openssl rand -base64 32` |

Повний перелік — [Змінні оточення](env.md).

!!! danger "Ключ шифрування"

    `ENCRYPTION_KEY` шифрує паролі й токени інтеграцій. Згенеруйте його один раз,
    збережіть у менеджері паролів і більше не змінюйте: з новим ключем старі
    секрети не читаються.

## Крок 2. Зібрати застосунки

```bash
mvn -q package                      # тести + fat-jar
docker build -t monitoring-bot:latest ./bot-service
docker build -t monitoring-service:latest ./monitoring-service
```

Dockerfile-и лише копіюють готовий jar — збірка всередині образу не виконується.
Тому спершу Maven, потім `docker build`. У репозиторії є скрипти, які роблять це
послідовно (збірка, тести, образи).

## Крок 3. Запустити стек

```bash
docker compose up -d
docker compose ps
```

Піднімаються три контейнери: PostgreSQL, Bot Service, Monitoring Service.
Міграції бази застосовуються автоматично під час старту.

## Крок 4. Перевірити

```bash
# стан контейнерів і healthcheck
docker compose ps

# логи
docker compose logs -f bot-service
docker compose logs -f monitoring-service
```

Ознаки здорового старту:

- у `bot-service` — повідомлення про підключення до бази й запуск long polling без
  повторів 429;
- у `monitoring-service` — рядки про запуск і «heartbeat», файл `data/monitoring/heartbeat`
  оновлюється кожні 15 секунд;
- healthcheck обох сервісів — `healthy`.

## Крок 5. Перший вхід

1. Напишіть боту `/start` у приватному чаті.
2. Переконайтеся, що ви стали суперадміністратором (з'явився `/clients`).
3. Перевірте системний чат: туди має прийти тестове службове повідомлення.
4. Подайте першу інтеграцію — [Де брати значення](../setup/index.md).

## Крок 6. Резервні копії

Коли стек стабільно працює, увімкніть щоденні копії в Backblaze B2:

```bash
curl https://rclone.org/install.sh | sudo bash
sudo apt install -y age
sudo install -d -m 0700 /etc/platform
sudo age-keygen -o /etc/platform/age.key
sudo age-keygen -y /etc/platform/age.key          # публічний ключ → AGE_RECIPIENT
sudo rclone --config /etc/platform/rclone.conf config create b2 b2 \
  account=<keyID> key=<applicationKey> hard_delete=true
sudo bash ops/install.sh
sudo nano /etc/platform/platform.env              # BOT_TOKEN, ADMIN_CHAT_ID, AGE_RECIPIENT, RCLONE_DEST
sudo systemctl start platform-backup.service
sudo platform-verify-restore
```

Приватний ключ `age` збережіть офлайн — без нього копії не розшифрувати.
Повна інструкція: [Оновлення й резервні копії](maintenance.md#автоматичні-копії-в-backblaze-b2).

## Що вже налаштовано з коробки

- PostgreSQL **не має** публічного порту — доступний лише всередині
  Docker-мережі.
- Порт бота відкритий тільки на `127.0.0.1` (для healthcheck).
- `restart: unless-stopped` — контейнери піднімаються після перезавантаження
  сервера.
- Ліміти CPU/RAM на кожен контейнер і `no-new-privileges`.
- Ротація файлових логів (10 MB на файл, 31 день) у теках `data/bot` і
  `data/monitoring`.

## Далі

- [Оновлення й резервні копії](maintenance.md)
- [Діагностика](diagnostics.md)
- [Змінні оточення](env.md)
