# Змінні оточення

Усі налаштування задаються у файлі `.env` поруч із `docker-compose.yml`.
Файл містить секрети — не додавайте його в git і тримайте права `600`.

!!! note "Позначки"

    «Типово» — значення, яке діє, якщо змінну не задано. Порожнє значення
    зазвичай означає «використати вбудоване».

## Telegram

| Змінна | Призначення | Типово |
|---|---|---|
| `BOT_TOKEN` | токен бота від @BotFather | — (обов'язково) |
| `SUPER_ADMIN_IDS` | Telegram User ID суперадміністраторів через кому | — |
| `ADMIN_CHAT_ID` | системний чат адміністраторів; `0` — вимкнено | `0` |
| `CODE_TTL_MINUTES` | строк дії реєстраційного коду | `15` |
| `TG_POLL_TIMEOUT_SECONDS` | утримання запиту `getUpdates` (long polling); `0` = коротке опитування → 429 | `30` |
| `TG_POLL_LIMIT` | максимум оновлень у пакеті (1–100) | `100` |
| `TG_HTTP_CONNECT_TIMEOUT_SECONDS` | таймаут з'єднання з Telegram API | `10` |
| `TG_HTTP_READ_TIMEOUT_SECONDS` | таймаут читання; мусить бути більшим за poll-timeout | `60` |
| `TG_HTTP_WRITE_TIMEOUT_SECONDS` | таймаут запису | `60` |
| `TG_POLL_ERROR_BACKOFF_SECONDS` | базова пауза після мережевої помилки polling | `5` |
| `TG_POLL_MAX_ERROR_BACKOFF_SECONDS` | стеля паузи; для 429 використовується `retry_after` | `60` |
| `RATE_LIMIT_SEND_INTERVAL_MILLIS` | глобальний інтервал між надсиланнями | `100` |
| `RATE_LIMIT_CHAT_INTERVAL_MILLIS` | інтервал на один чат | `1100` |
| `RATE_LIMIT_MAX_WAIT_MILLIS` | скільки максимум чекати в черзі | `5000` |
| `SYSTEM_ALERT_INTERVAL_MINUTES` | вікно дедуплікації системних сповіщень | `30` |
| `SYSTEM_DIGEST_INTERVAL_MINUTES` | як часто нагадувати про тривалу проблему | `240` |
| `SERVER_PORT` | внутрішній порт Bot Service | `8081` |

## База даних

| Змінна | Призначення | Типово |
|---|---|---|
| `DB_HOST` | хост PostgreSQL | `postgres` |
| `DB_PORT` | порт | `5432` |
| `DB_NAME` | назва бази | `telegram_monitoring` |
| `DB_USER` | власник схеми (виконує міграції) | `bot` |
| `DB_PASSWORD` | його пароль | — (обов'язково) |
| `MONITORING_DB_USER` | окремий користувач для Monitoring Service | `monitoring` |
| `MONITORING_DB_PASSWORD` | його пароль | — (обов'язково) |

Monitoring Service має **лише читання** плюс точкові дозволи на оновлення
конкретних колонок. Це навмисно: помилка в моніторингу не може зіпсувати
конфігурацію.

## Секрети й ретенція

| Змінна | Призначення | Типово |
|---|---|---|
| `ENCRYPTION_KEY` | base64, 32 байти: `openssl rand -base64 32` | — (обов'язково) |
| `LOG_LEVEL` | рівень логів застосунку: `INFO` або `DEBUG` | `INFO` |
| `OUTBOX_RETENTION_DAYS` | скільки днів тримати оброблені події черги; `0` — не видаляти | `10` |
| `AUDIT_RETENTION_DAYS` | скільки днів тримати журнал аудиту | `30` |
| `CHECK_RETENTION_DAYS` | скільки днів тримати історію перевірок інтеграцій | `10` |

## Опитування джерел

| Змінна | Призначення | Типово |
|---|---|---|
| `DEFAULT_POLL_INTERVAL_SECONDS` | інтервал, якщо він не заданий в інтеграції | `180` |
| `RATE_LIMIT_PER_MINUTE` | ліміт запитів до хмар на тип провайдера; `0` — без ліміту | `30` |
| `MAX_CONCURRENT_API_REQUESTS` | скільки запитів до хмар одночасно; `0` — без обмеження | `1` |
| `IMAGE_RENDER_THREADS` | потоки рендера PNG-карт | `1` |
| `DEYE_API_BASE_URL` | альтернативна адреса Deye API; порожньо — вбудована | — |
| `VICTRON_API_BASE_URL` | альтернативна адреса VRM API | — |

## MQTT

| Змінна | Призначення | Типово |
|---|---|---|
| `MQTT_BROKERS` | список брокерів: id, назва, url і (необов'язково) CA-сертифікат через вертикальну риску | — |
| `MQTT_CERT_PATH` | каталог CA-сертифікатів у контейнері monitoring | `/etc/platform/certs` |

Приклад:

```text
MQTT_BROKERS=prod|Виробничий|ssl://mqtt.example.com:8883|prod-ca.crt,local|Локальний|tcp://192.168.1.10:1883
```

## Що змінювати не варто

- `TG_POLL_TIMEOUT_SECONDS=0` — перетворює long polling на цикл запитів і
  гарантовано ловить 429.
- `RATE_LIMIT_CHAT_INTERVAL_MILLIS` менше `1000` — Telegram почне відповідати
  помилками на кожне друге повідомлення.
- `ENCRYPTION_KEY` після першого запуску — зламає всі збережені секрети.

Після зміни `.env`:

```bash
docker compose up -d
```

Compose перезапустить лише ті контейнери, чия конфігурація змінилася.
