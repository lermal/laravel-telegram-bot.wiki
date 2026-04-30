# Webhook

> [English version](./Webhook) | [Русская версия](./Webhook.ru)

## Основная идея

В режиме webhook Telegram отправляет update в приложение через HTTP `POST` на роут пакета.
Это основной режим для production при наличии HTTPS.

## Роут и конфиг

Пакет регистрирует роут:

- `POST /{TELEGRAM_WEBHOOK_PATH}`
- имя роута: `telegram.webhook`

Основные ключи `.env`:

```dotenv
TELEGRAM_WEBHOOK_ENABLED=true
TELEGRAM_WEBHOOK_PATH=telegram/webhook
TELEGRAM_WEBHOOK_SECRET=your-generated-secret
```

## Валидация безопасности

`WebhookController` проверяет две вещи:

1. Secret token в заголовке:
   - заголовок: `X-Telegram-Bot-Api-Secret-Token`
   - если secret неверный, ответ `403`
2. Структуру payload:
   - ожидается целочисленный `update_id`
   - невалидный payload возвращает `422`

## Регистрация webhook в Telegram

Установить webhook URL:

```bash
php artisan telegram:webhook:set "https://your-domain.com/telegram/webhook"
```

Проверить статус webhook:

```bash
php artisan telegram:webhook:info
```

Удалить webhook:

```bash
php artisan telegram:webhook:delete
```

Удалить webhook и сбросить отложенные update:

```bash
php artisan telegram:webhook:delete --drop-pending-updates
```

## Типовой flow

1. Настрой `TELEGRAM_WEBHOOK_PATH` и `TELEGRAM_WEBHOOK_SECRET`.
2. Разверни приложение на HTTPS-домене.
3. Выполни `telegram:webhook:set` с публичным URL.
4. Проверь статус через `telegram:webhook:info`.
5. Обрабатывай входящие update в своих handler-классах.

## Диагностика проблем

- `403 Invalid webhook secret`:
  - проверь `TELEGRAM_WEBHOOK_SECRET`
  - проверь, что Telegram отправляет корректный заголовок
- `422 Invalid webhook payload`:
  - body запроса не соответствует формату Telegram update
- Webhook установлен, но update не приходят:
  - проверь публичный HTTPS URL
  - проверь, что путь совпадает с `TELEGRAM_WEBHOOK_PATH`
  - проверь, что сервер/фаервол принимает входящие запросы

## Следующий шаг

- Перейди к [Console Polling](./ConsolePolling.ru)
- Или посмотри [Telegram Client](./TelegramClient.ru)
