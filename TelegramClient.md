# Telegram Client

> [Русская версия](./TelegramClient.ru) | [English version](./TelegramClient)

## Main idea

`TelegramClient` is the main API layer for Telegram Bot requests.
You can use it via the `Telegram` facade or by resolving the client from the container.

## Basic usage

### Facade

```php
use Telegram;

Telegram::sendMessage([
    'chat_id' => 123456789,
    'text' => 'Hello from Laravel',
]);
```

### Container

```php
$telegram = app(\Lermal\LaravelTelegram\TelegramClient::class);

$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Hello from container client',
]);
```

## Common methods

- `sendMessage(array $payload)`
- `editMessageText(array $payload)`
- `deleteMessage(array $payload)`
- `sendPhoto(array $payload)`
- `sendDocument(array $payload)`
- `answerCallbackQuery(array $payload)`
- `sendVideo(array $payload)`
- `sendAudio(array $payload)`
- `sendVoice(array $payload)`

## Webhook and bot management methods

- `setWebhook(string $url, ?string $secret = null)`
- `getWebhookInfo()`
- `deleteWebhook(bool $dropPendingUpdates = false)`
- `setMyCommands(array $commands)`
- `getUpdates(?int $offset = null, ?int $limit = null, ?int $timeout = null)`

## Raw API calls

If you need a Telegram method that is not wrapped yet, use the raw caller:

```php
app(\Lermal\LaravelTelegram\Support\RawApiCaller::class)
    ->call('setMyCommands', [
        'commands' => [
            ['command' => 'start', 'description' => 'Start bot'],
        ],
    ]);
```

## Error behavior

- Telegram errors are converted to `TelegramApiException`.
- Client sanitizes bot token in exception messages and in returned payload fields.
- Outgoing payload is blocked if it contains your bot token by mistake.

## Next step

- Continue with [Webhook](./Webhook)
- Or review [Console Polling](./ConsolePolling)
