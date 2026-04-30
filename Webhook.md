# Webhook

> [Русская версия](./Webhook.ru) | [English version](./Webhook)

## Main idea

Webhook mode receives Telegram updates via HTTP `POST` request to your app route.
This is the preferred mode for production when HTTPS is available.

## Route and config

The package registers route:

- `POST /{TELEGRAM_WEBHOOK_PATH}`
- route name: `telegram.webhook`

Main `.env` keys:

```dotenv
TELEGRAM_WEBHOOK_ENABLED=true
TELEGRAM_WEBHOOK_PATH=telegram/webhook
TELEGRAM_WEBHOOK_SECRET=your-generated-secret
```

## Security validation

`WebhookController` validates two things:

1. Secret token header:
   - header: `X-Telegram-Bot-Api-Secret-Token`
   - if secret is wrong, response is `403`
2. Payload structure:
   - expects integer `update_id`
   - invalid payload returns `422`

## Register webhook in Telegram

Set webhook URL:

```bash
php artisan telegram:webhook:set "https://your-domain.com/telegram/webhook"
```

Check webhook status:

```bash
php artisan telegram:webhook:info
```

Delete webhook:

```bash
php artisan telegram:webhook:delete
```

Delete webhook and drop pending updates:

```bash
php artisan telegram:webhook:delete --drop-pending-updates
```

## Typical flow

1. Configure `TELEGRAM_WEBHOOK_PATH` and `TELEGRAM_WEBHOOK_SECRET`.
2. Deploy app to HTTPS domain.
3. Run `telegram:webhook:set` with public URL.
4. Verify status using `telegram:webhook:info`.
5. Process incoming updates in your handlers.

## Troubleshooting

- `403 Invalid webhook secret`:
  - check `TELEGRAM_WEBHOOK_SECRET`
  - check Telegram sends correct header
- `422 Invalid webhook payload`:
  - request body does not match Telegram update format
- Webhook set succeeds, but updates do not arrive:
  - verify public HTTPS URL
  - verify route path matches `TELEGRAM_WEBHOOK_PATH`
  - verify server/firewall allows incoming requests

## Next step

- Continue with [Console Polling](./ConsolePolling)
- Or review [Telegram Client](./TelegramClient)
