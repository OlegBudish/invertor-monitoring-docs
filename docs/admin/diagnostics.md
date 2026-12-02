# Діагностика

## З чого почати

Три рівні, від швидкого до глибокого:

1. **Картка інтеграції** — статус, стан зв'язку, остання помилка, час наступної
   спроби.
2. **`/sysstatus`** (суперадмін) — інциденти, проблеми зв'язку, черга доставки.
3. **Логи й база** — коли перших двох не вистачає.

## Стан контейнерів

```bash
docker compose ps
docker inspect --format '{{.State.Health.Status}}' $(docker compose ps -q bot-service)
docker inspect --format '{{.State.Health.Status}}' $(docker compose ps -q monitoring-service)
```

- `bot-service` перевіряється HTTP-запитом до `/actuator/health`. `unhealthy` означає,
  зокрема, втрату бази: бот без БД працює, але нічого не робить.
- `monitoring-service` перевіряється за файлом `data/monitoring/heartbeat`, який
  оновлює цикл опитування кожні 15 секунд.

Healthcheck нічого не перезапускає — це індикатор для `docker ps`.

## Логи

```bash
docker compose logs -f bot-service
docker compose logs -f monitoring-service
docker compose logs --since 1h bot-service | grep -i -E 'error|fail'
```

Файлові логи — JSON, по одному рядку на запис: зручно фільтрувати.

```bash
tail -f data/bot/bot-service.log | jq 'select(.level=="ERROR")'
tail -f data/monitoring/monitoring-service.log | jq 'select(.integrationId==42)'
```

Корисні поля: `component`, `integrationId`, `chatId`, `updateId`, `outboxId`.
Секретів у логах немає — якщо раптом побачили пароль, це дефект, про який варто
повідомити.

## `/sysstatus`

Показує:

- відкриті інциденти з кількістю повторів;
- проблеми зв'язку по інтеграціях;
- чергу доставки: скільки подій чекає, скільки вичерпало спроби;
- під подіями з вичерпаними спробами — кнопку **«🔁 Повторити #N»**, яка
  скидає лічильник і повертає подію в чергу.

## Черга доставки

```sql
-- скільки подій чекає обробки
SELECT count(*) FROM outbox_events WHERE processed_at IS NULL;

-- події, що вичерпали спроби
SELECT id, event_type, attempts, created_at
FROM outbox_events
WHERE processed_at IS NULL AND attempts >= 5;

-- інтеграції зі збоями опитування
SELECT id, name, status, failure_count, next_attempt_at
FROM integrations
WHERE failure_count > 0
ORDER BY next_attempt_at;
```

Запити виконуйте під користувачем `bot` (у `monitoring` лише читання частини
таблиць).

## Типові симптоми

| Симптом | Імовірна причина | Що робити |
|---|---|---|
| Карта не оновлюється, у чаті тихо | бота видалено з чату або забрали право писати | перевірте `docker compose logs bot-service`, поверніть бота; підписки ввімкнуться самі |
| «Немає даних N» | джерело не публікує свіжі дані (Deye оновлює хмару раз на 1–5 хв) | перевірте сам пристрій у застосунку виробника |
| «Офлайн» і червона позначка | помилка API, невірні дані, розрив MQTT | відкрийте картку інтеграції: там причина й «Перевірити зараз» |
| Бот не відповідає на команди | бот не бачить БД або polling стоїть на 429 | `docker compose logs bot-service`, перевірте `unhealthy`, `TG_POLL_TIMEOUT_SECONDS` |
| У логах `429 Too Many Requests` | коротке опитування замість long polling або забагато надсилань | перевірте `TG_POLL_TIMEOUT_SECONDS` (має бути 30) і `RATE_LIMIT_*` |
| `chat not found` / `bot was blocked` | чат видалено або бота заблокували | це постійна помилка: подія відкидається одразу, подивіться системний чат |
| Контейнер `monitoring-service` вічно перезапускається | усі потоки daemon → JVM завершується з кодом 0 → політика перезапуску | перевірте, що цикл опитування живий; це дефект, а не налаштування |
| `OutOfMemoryError`, контейнер убито | глобальний OOM хоста вбиває найбільший процес | додайте swap, зменшіть ліміти heap, підніміть RAM VPS |
| Після оновлення сервіс не стартує, `validate` падає | схема й сутності розійшлися | дивіться конкретну колонку в логах; відкат + відновлення з дампу |
| Monitoring не підключається до бази | застарілий том: роль `monitoring` не створена | перевірте `SELECT rolname FROM pg_roles;`, створіть роль або переініціалізуйте том на порожній базі |
| Системний чат мовчить | `ADMIN_CHAT_ID=0` або бот не в групі | перевірте `.env` і склад чату |
| Немає нових резервних копій або прийшов алерт про збій | таймер не ввімкнений, B2/ключ age змінилися | `systemctl list-timers 'platform-backup*'`, `journalctl -u platform-backup -n 100`; докладно — [Оновлення й резервні копії](maintenance.md#автоматичні-копії-в-backblaze-b2) |

## Перевірка «ланцюга» вручну

1. Опитування живе? — `data/monitoring/heartbeat` оновлюється.
2. Події створюються? — `SELECT count(*) FROM outbox_events WHERE created_at > now() - interval '10 min';`
3. Події доставляються? — `processed_at` заповнюється, `attempts` не росте.
4. Telegram приймає? — у логах бота немає `SEND_FAILED_4xx`.

Якщо крок 1 і 2 зелені, а 3 ні — проблема в Bot Service. Якщо 3 зелений, а
повідомлень немає — проблема в чаті (права, видалення, тема форуму).

## Куди дивитися далі

- [FAQ](../faq.md)
- [Оновлення й резервні копії](maintenance.md)
- [Змінні оточення](env.md)
