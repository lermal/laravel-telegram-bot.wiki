# Console Polling

> [Русская версия](./ConsolePolling.ru) | [English version](./ConsolePolling)

## Main idea

`telegram:poll` runs long polling and dispatches Telegram updates to configured handlers.
Use this mode for local development, fallback scenarios, or controlled worker setups.

## Command

```bash
php artisan telegram:poll
```

Available options:

- `--once`: run only one polling iteration
- `--max-iterations=N`: stop after `N` polling loops
- `--stop-when-empty`: stop when Telegram returns empty updates batch

## Practical examples

One iteration:

```bash
php artisan telegram:poll --once
```

Stop after two loops:

```bash
php artisan telegram:poll --max-iterations=2
```

Stop when no updates are returned:

```bash
php artisan telegram:poll --stop-when-empty
```

## Polling configuration

```dotenv
TELEGRAM_POLL_LIMIT=100
TELEGRAM_POLL_TIMEOUT=30
TELEGRAM_POLL_SLEEP_MS=1000
TELEGRAM_POLL_ERROR_BACKOFF_INITIAL_MS=500
TELEGRAM_POLL_ERROR_BACKOFF_MAX_MS=8000
TELEGRAM_POLL_LOCK_SECONDS=40
TELEGRAM_POLL_OFFSET_CACHE_KEY=telegram.polling.offset
TELEGRAM_HTTP_TIMEOUT=20
```

What these control:

- `TELEGRAM_POLL_LIMIT`: updates fetched per request
- `TELEGRAM_POLL_TIMEOUT`: long polling timeout
- `TELEGRAM_POLL_SLEEP_MS`: pause between loops
- `TELEGRAM_POLL_ERROR_BACKOFF_*`: retry backoff after errors
- `TELEGRAM_POLL_LOCK_SECONDS`: lock TTL to avoid parallel loops
- `TELEGRAM_POLL_OFFSET_CACHE_KEY`: cache key storing next offset
- `TELEGRAM_HTTP_TIMEOUT`: HTTP timeout used by client; polling timeout is auto-adjusted to stay below it

## Runtime behavior

- Command stores current active polling process id in cache.
- Newer polling process can replace older one safely.
- Offset is saved after processed updates (`max update_id + 1`).
- Connection and unexpected errors are logged, token is sanitized in messages.
- In non-`--once` mode, command applies exponential error backoff.

## Telemetry events

The command dispatches package events:

- `PollingStarted`
- `PollingStopped`
- `PollingError`
- `UpdateProcessed`
- `UpdateProcessingFailed`

## Troubleshooting

- Polling exits immediately:
  - check if `--once` or `--max-iterations` was passed
  - check if `--stop-when-empty` stopped it by design
- No updates processed:
  - verify bot receives messages in Telegram
  - verify handlers are registered in `config/telegram.php`
- Frequent timeout or connection errors:
  - increase `TELEGRAM_HTTP_TIMEOUT`
  - tune `TELEGRAM_POLL_TIMEOUT` and backoff values

## Next step

- Continue with [Webhook](./Webhook)
- Or review [Telegram Client](./TelegramClient)
