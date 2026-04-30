# Конфигурация

> [English version](./Configuration) | [Русская версия](./Configuration.ru)

## Основная идея

После `php artisan telegram:install` пакет уже готов с базовыми значениями в `.env`.
На этой странице — настройки webhook, polling, HTTP-клиента и лимитов.

## Базовые настройки

```dotenv
TELEGRAM_BOT_TOKEN=123456:ABCDEF
TELEGRAM_BASE_URL=https://api.telegram.org
```

- `TELEGRAM_BOT_TOKEN`: токен бота из `@BotFather`
- `TELEGRAM_BASE_URL`: endpoint Telegram API (по умолчанию стандартный URL API)

## Настройки webhook

```dotenv
TELEGRAM_WEBHOOK_ENABLED=true
TELEGRAM_WEBHOOK_PATH=telegram/webhook
TELEGRAM_WEBHOOK_SECRET=your-generated-secret
```

- `TELEGRAM_WEBHOOK_ENABLED`: включает режим webhook
- `TELEGRAM_WEBHOOK_PATH`: путь роута для webhook endpoint
- `TELEGRAM_WEBHOOK_SECRET`: секретный токен для валидации запросов

## Настройки polling

```dotenv
TELEGRAM_POLL_LIMIT=100
TELEGRAM_POLL_TIMEOUT=30
TELEGRAM_POLL_SLEEP_MS=1000
TELEGRAM_POLL_ERROR_BACKOFF_INITIAL_MS=500
TELEGRAM_POLL_ERROR_BACKOFF_MAX_MS=8000
TELEGRAM_POLL_LOCK_SECONDS=40
TELEGRAM_POLL_OFFSET_CACHE_KEY=telegram.polling.offset
```

- `TELEGRAM_POLL_LIMIT`: количество update за запрос
- `TELEGRAM_POLL_TIMEOUT`: timeout long polling запроса
- `TELEGRAM_POLL_SLEEP_MS`: пауза между итерациями polling
- `TELEGRAM_POLL_ERROR_BACKOFF_*`: backoff для повторов при ошибках polling
- `TELEGRAM_POLL_LOCK_SECONDS`: TTL блокировки от параллельных polling-циклов
- `TELEGRAM_POLL_OFFSET_CACHE_KEY`: cache key для последнего обработанного offset

## Настройки HTTP

```dotenv
TELEGRAM_HTTP_TIMEOUT=20
TELEGRAM_HTTP_CONNECT_TIMEOUT=10
TELEGRAM_HTTP_RETRY_TIMES=3
TELEGRAM_HTTP_RETRY_SLEEP_MS=200
```

Эти значения можно подстроить под медленную сеть или более строгую стратегию retry.

## Настройки rate limit

```dotenv
TELEGRAM_RATE_LIMIT_RPS=30
TELEGRAM_RATE_LIMIT_MAX_IDENTICAL_COMMANDS=3
TELEGRAM_RATE_LIMIT_WINDOW_SECONDS=10
```

- `TELEGRAM_RATE_LIMIT_RPS`: максимум запросов к Telegram API в секунду
- `TELEGRAM_RATE_LIMIT_MAX_IDENTICAL_COMMANDS`: лимит одинаковых команд в окне
- `TELEGRAM_RATE_LIMIT_WINDOW_SECONDS`: размер окна для лимитера команд

## Следующий шаг

- Перейди к [Webhook](./Webhook.ru)
- Или посмотри [Console Polling](./ConsolePolling.ru)
