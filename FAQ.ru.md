# FAQ

> [English version](./FAQ) | [Русская версия](./FAQ.ru)

## Общие вопросы

### Что лучше использовать: webhook или polling?

Для production с HTTPS и секретом лучше `webhook`.
Для локальной разработки, fallback-режима и контролируемых воркеров удобнее `polling`.

### Можно ли использовать оба режима одновременно?

Обычно нет. Лучше держать один активный режим получения update, чтобы не получить дубли обработки.

### Какие версии PHP/Laravel поддерживаются?

Ориентируйся на ограничения в `composer.json` и changelog релизов.

## Установка и конфигурация

### Что настраивает `telegram:install`?

Команда публикует конфиг и записывает в `.env`:
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_BOT_NAME`
- `TELEGRAM_BASE_URL`
- `TELEGRAM_WEBHOOK_SECRET`

### Нужно ли отдельно публиковать конфиг вручную?

Нет, если используешь `php artisan telegram:install`.
Но вручную это можно сделать через `vendor:publish`.

## Webhook

### Что такое `X-Telegram-Bot-Api-Secret-Token` и как он используется?

Это заголовок проверки webhook-запроса от Telegram.
Ты задаешь тот же секрет при вызове `setWebhook` (или через конфигурацию пакета), и Telegram передает его в `X-Telegram-Bot-Api-Secret-Token` в каждом webhook-запросе.
Приложение должно сравнить этот заголовок с `TELEGRAM_WEBHOOK_SECRET`; если значения не совпадают, запрос нужно отклонить (обычно с `403`).

### Почему приходит `403 Invalid webhook secret`?

`TELEGRAM_WEBHOOK_SECRET` не совпадает с заголовком `X-Telegram-Bot-Api-Secret-Token`.

### Почему приходит `422 Invalid webhook payload`?

Входящий JSON не соответствует формату Telegram update (например, нет целочисленного `update_id`).

## Polling

### Почему polling неожиданно останавливается?

Частые причины:
- включен `--once`
- достигнут лимит `--max-iterations`
- сработал `--stop-when-empty` на пустом batch

### Где хранится offset?

Offset хранится в cache по ключу `TELEGRAM_POLL_OFFSET_CACHE_KEY` как `max update_id + 1`.

## Telegram client

### Как вызвать Telegram API метод, которого нет в обертке?

Используй:

```php
app(\Lermal\LaravelTelegram\Support\RawApiCaller::class)->call('methodName', []);
```

### Как обрабатываются ошибки Telegram API?

Клиент выбрасывает `TelegramApiException` и маскирует токен бота в тексте ошибок.

## Тестирование

### Какой командой запускать тесты?

```bash
vendor/bin/pest --compact
```

Для точечных прогонов используй `--filter`.

## Следующий шаг

- Перейди к [Testing](./Testing.ru)
- Или посмотри [Configuration](./Configuration.ru)
