# FAQ

> [Русская версия](./FAQ.ru) | [English version](./FAQ)

## General

### Should I use webhook or polling?

Use `webhook` for production with HTTPS and secret validation.
Use `polling` for local/dev, fallback mode, or controlled workers.

### Can I use both modes at once?

Usually no. Keep one active update delivery mode to avoid duplicated processing.

### Which PHP/Laravel versions are supported?

Use package versions and constraints from `composer.json` and release notes.

## Installation and config

### What does `telegram:install` configure?

It publishes config and writes these keys to `.env`:
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_BOT_NAME`
- `TELEGRAM_BASE_URL`
- `TELEGRAM_WEBHOOK_SECRET`

### Do I need to publish config manually?

Not required if you use `php artisan telegram:install`.
Manual publish is still possible with `vendor:publish`.

## Webhook

### What is `X-Telegram-Bot-Api-Secret-Token` and how is it used?

It is a webhook verification header sent by Telegram.
You set the same secret value when calling `setWebhook` (or via package config), and Telegram sends it in `X-Telegram-Bot-Api-Secret-Token` for each webhook request.
Your app must compare this header with `TELEGRAM_WEBHOOK_SECRET`; if they do not match, reject the request (typically with `403`).

### Why do I get `403 Invalid webhook secret`?

`TELEGRAM_WEBHOOK_SECRET` and header `X-Telegram-Bot-Api-Secret-Token` do not match.

### Why do I get `422 Invalid webhook payload`?

Incoming JSON is not a valid Telegram update (for example, missing integer `update_id`).

## Polling

### Why does polling stop unexpectedly?

Most common reasons:
- `--once` is enabled
- `--max-iterations` limit reached
- `--stop-when-empty` triggered on empty batch

### How is offset stored?

Offset is stored in cache by `TELEGRAM_POLL_OFFSET_CACHE_KEY` as `max update_id + 1`.

## Telegram client

### How do I call unsupported Telegram API methods?

Use:

```php
app(\Lermal\LaravelTelegram\Support\RawApiCaller::class)->call('methodName', []);
```

### How are Telegram API errors handled?

Client throws `TelegramApiException` and sanitizes bot token in error messages.

## Testing

### What command should I use for tests?

```bash
vendor/bin/pest --compact
```

Use `--filter` for focused test runs.

## Next step

- Continue with [Testing](./Testing)
- Or review [Configuration](./Configuration)
