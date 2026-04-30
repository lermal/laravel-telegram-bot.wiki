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

## Methods reference

### `call(string $method, array $payload = [])`

Description: universal method for any Telegram Bot API endpoint.

```php
$telegram->call('sendChatAction', [
    'chat_id' => 123456789,
    'action' => 'typing',
]);
```

### `sendMessage(array $payload)`

Description: sends a text message to chat.

```php
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Hello!',
]);
```

### `editMessageText(array $payload)`

Description: edits text of an existing message.

```php
$telegram->editMessageText([
    'chat_id' => 123456789,
    'message_id' => 42,
    'text' => 'Updated text',
]);
```

### `editMessageCaption(array $payload)`

Description: edits caption for media message.

```php
$telegram->editMessageCaption([
    'chat_id' => 123456789,
    'message_id' => 42,
    'caption' => 'Updated caption',
]);
```

### `deleteMessage(array $payload)`

Description: deletes a message from chat.

```php
$telegram->deleteMessage([
    'chat_id' => 123456789,
    'message_id' => 42,
]);
```

### `sendPhoto(array $payload)`

Description: sends a photo by URL or file id.

```php
$telegram->sendPhoto([
    'chat_id' => 123456789,
    'photo' => 'https://example.com/photo.jpg',
    'caption' => 'Photo example',
]);
```

### `sendDocument(array $payload)`

Description: sends a document by URL or file id.

```php
$telegram->sendDocument([
    'chat_id' => 123456789,
    'document' => 'https://example.com/file.pdf',
]);
```

### `sendVideo(array $payload)`

Description: sends a video.

```php
$telegram->sendVideo([
    'chat_id' => 123456789,
    'video' => 'https://example.com/video.mp4',
    'caption' => 'Video example',
]);
```

### `sendAudio(array $payload)`

Description: sends an audio file.

```php
$telegram->sendAudio([
    'chat_id' => 123456789,
    'audio' => 'https://example.com/audio.mp3',
]);
```

### `sendVoice(array $payload)`

Description: sends a voice message.

```php
$telegram->sendVoice([
    'chat_id' => 123456789,
    'voice' => 'https://example.com/voice.ogg',
]);
```

### `answerCallbackQuery(array $payload)`

Description: answers callback query from inline button click.

```php
$telegram->answerCallbackQuery([
    'callback_query_id' => $callbackQueryId,
    'text' => 'Done',
    'show_alert' => false,
]);
```

### `setMyCommands(array $commands)`

Description: sets bot command list shown in Telegram UI.

```php
$telegram->setMyCommands([
    ['command' => 'start', 'description' => 'Start bot'],
    ['command' => 'help', 'description' => 'Help'],
]);
```

### `setWebhook(string $url, ?string $secret = null)`

Description: sets webhook URL and optional secret token.

```php
$telegram->setWebhook(
    'https://your-domain.com/telegram/webhook',
    'your-webhook-secret'
);
```

### `getWebhookInfo()`

Description: returns current webhook status/details.

```php
$info = $telegram->getWebhookInfo();
```

### `deleteWebhook(bool $dropPendingUpdates = false)`

Description: deletes webhook and can drop pending updates.

```php
$telegram->deleteWebhook(true);
```

### `getUpdates(?int $offset = null, ?int $limit = null, ?int $timeout = null)`

Description: receives updates in polling mode.

```php
$updates = $telegram->getUpdates(
    offset: 0,
    limit: 100,
    timeout: 10
);
```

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
