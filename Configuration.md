# Configuration

> [Русская версия](./Configuration.ru) | [English version](./Configuration)

## Main idea

After running `php artisan telegram:install`, the package is ready with basic `.env` values.
Use this page to tune webhook, polling, HTTP client, and rate limits.

## Base settings

```dotenv
TELEGRAM_BOT_TOKEN=123456:ABCDEF
TELEGRAM_BASE_URL=https://api.telegram.org
```

- `TELEGRAM_BOT_TOKEN`: your bot token from `@BotFather`
- `TELEGRAM_BASE_URL`: Telegram API endpoint (default is standard API URL)

## Webhook settings

```dotenv
TELEGRAM_WEBHOOK_ENABLED=true
TELEGRAM_WEBHOOK_PATH=telegram/webhook
TELEGRAM_WEBHOOK_SECRET=your-generated-secret
```

- `TELEGRAM_WEBHOOK_ENABLED`: enables webhook mode
- `TELEGRAM_WEBHOOK_PATH`: route path used by webhook endpoint
- `TELEGRAM_WEBHOOK_SECRET`: secret token for request validation

## Polling settings

```dotenv
TELEGRAM_POLL_LIMIT=100
TELEGRAM_POLL_TIMEOUT=30
TELEGRAM_POLL_SLEEP_MS=1000
TELEGRAM_POLL_ERROR_BACKOFF_INITIAL_MS=500
TELEGRAM_POLL_ERROR_BACKOFF_MAX_MS=8000
TELEGRAM_POLL_LOCK_SECONDS=40
TELEGRAM_POLL_OFFSET_CACHE_KEY=telegram.polling.offset
```

- `TELEGRAM_POLL_LIMIT`: updates per request
- `TELEGRAM_POLL_TIMEOUT`: long polling timeout
- `TELEGRAM_POLL_SLEEP_MS`: delay between polling iterations
- `TELEGRAM_POLL_ERROR_BACKOFF_*`: retry backoff on polling errors
- `TELEGRAM_POLL_LOCK_SECONDS`: lock TTL to avoid parallel polling loops
- `TELEGRAM_POLL_OFFSET_CACHE_KEY`: cache key for last processed update offset

## HTTP settings

```dotenv
TELEGRAM_HTTP_TIMEOUT=20
TELEGRAM_HTTP_CONNECT_TIMEOUT=10
TELEGRAM_HTTP_RETRY_TIMES=3
TELEGRAM_HTTP_RETRY_SLEEP_MS=200
```

Adjust these values for slow networks or stricter retry behavior.

## Rate limit settings

```dotenv
TELEGRAM_RATE_LIMIT_RPS=30
TELEGRAM_RATE_LIMIT_MAX_IDENTICAL_COMMANDS=3
TELEGRAM_RATE_LIMIT_WINDOW_SECONDS=10
```

- `TELEGRAM_RATE_LIMIT_RPS`: max Telegram API requests per second
- `TELEGRAM_RATE_LIMIT_MAX_IDENTICAL_COMMANDS`: same command limit in window
- `TELEGRAM_RATE_LIMIT_WINDOW_SECONDS`: window size for command limiter

## Next step

- Continue with [Webhook](./Webhook)
- Or review [Console Polling](./ConsolePolling)
