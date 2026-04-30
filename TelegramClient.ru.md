# Telegram Client

> [English version](./TelegramClient) | [Русская версия](./TelegramClient.ru)

## Основная идея

`TelegramClient` — основной API-слой для запросов к Telegram Bot API.
Использовать его можно через фасад `Telegram` или через контейнер.

## Базовое использование

### Через фасад

```php
use Telegram;

Telegram::sendMessage([
    'chat_id' => 123456789,
    'text' => 'Hello from Laravel',
]);
```

### Через контейнер

```php
$telegram = app(\Lermal\LaravelTelegram\TelegramClient::class);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Hello from container client',
]);
```

## Основные методы

- `sendMessage(array $payload)`
- `editMessageText(array $payload)`
- `deleteMessage(array $payload)`
- `sendPhoto(array $payload)`
- `sendDocument(array $payload)`
- `answerCallbackQuery(array $payload)`
- `sendVideo(array $payload)`
- `sendAudio(array $payload)`
- `sendVoice(array $payload)`

## Методы для webhook и управления ботом

- `setWebhook(string $url, ?string $secret = null)`
- `getWebhookInfo()`
- `deleteWebhook(bool $dropPendingUpdates = false)`
- `setMyCommands(array $commands)`
- `getUpdates(?int $offset = null, ?int $limit = null, ?int $timeout = null)`

## Raw API вызовы

Если нужный метод Telegram пока не обёрнут в клиент, используй raw caller:

```php
app(\Lermal\LaravelTelegram\Support\RawApiCaller::class)
    ->call('setMyCommands', [
        'commands' => [
            ['command' => 'start', 'description' => 'Start bot'],
        ],
    ]);
```

## Поведение ошибок

- Ошибки Telegram преобразуются в `TelegramApiException`.
- Клиент маскирует токен бота в сообщениях исключений и в возвращаемых полях.
- Исходящий payload блокируется, если в нем случайно найден токен бота.

## Следующий шаг

- Перейди к [Webhook](./Webhook.ru)
- Или посмотри [Console Polling](./ConsolePolling.ru)
