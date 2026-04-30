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

## Справочник методов

### `call(string $method, array $payload = [])`

Описание: универсальный метод для любого endpoint Telegram Bot API.
Возвращает: `array` с данными `result` от Telegram.

```php
$telegram->call('sendChatAction', [
    'chat_id' => 123456789,
    'action' => 'typing',
]);
```

### `sendMessage(array $payload)`

Описание: отправляет текстовое сообщение в чат.
Возвращает: `array` с данными отправленного сообщения.

```php
$telegram->sendMessage([
    'chat_id' => 123456789,
    'text' => 'Hello!',
]);
```

### `editMessageText(array $payload)`

Описание: редактирует текст существующего сообщения.
Возвращает: `array` с данными отредактированного сообщения (`Message`) или статус редактирования.

```php
$telegram->editMessageText([
    'chat_id' => 123456789,
    'message_id' => 42,
    'text' => 'Updated text',
]);
```

### `editMessageCaption(array $payload)`

Описание: редактирует подпись к медиа-сообщению.
Возвращает: `array` с данными отредактированного сообщения (`Message`) или статус редактирования.

```php
$telegram->editMessageCaption([
    'chat_id' => 123456789,
    'message_id' => 42,
    'caption' => 'Updated caption',
]);
```

### `deleteMessage(array $payload)`

Описание: удаляет сообщение из чата.
Возвращает: `array` со статусом операции от Telegram.

```php
$telegram->deleteMessage([
    'chat_id' => 123456789,
    'message_id' => 42,
]);
```

### `sendPhoto(array $payload)`

Описание: отправляет фото по URL или file id.
Возвращает: `array` с данными отправленного сообщения.

```php
$telegram->sendPhoto([
    'chat_id' => 123456789,
    'photo' => 'https://example.com/photo.jpg',
    'caption' => 'Photo example',
]);
```

### `sendDocument(array $payload)`

Описание: отправляет документ по URL или file id.
Возвращает: `array` с данными отправленного сообщения.

```php
$telegram->sendDocument([
    'chat_id' => 123456789,
    'document' => 'https://example.com/file.pdf',
]);
```

### `sendVideo(array $payload)`

Описание: отправляет видео.
Возвращает: `array` с данными отправленного сообщения.

```php
$telegram->sendVideo([
    'chat_id' => 123456789,
    'video' => 'https://example.com/video.mp4',
    'caption' => 'Video example',
]);
```

### `sendAudio(array $payload)`

Описание: отправляет аудиофайл.
Возвращает: `array` с данными отправленного сообщения.

```php
$telegram->sendAudio([
    'chat_id' => 123456789,
    'audio' => 'https://example.com/audio.mp3',
]);
```

### `sendVoice(array $payload)`

Описание: отправляет голосовое сообщение.
Возвращает: `array` с данными отправленного сообщения.

```php
$telegram->sendVoice([
    'chat_id' => 123456789,
    'voice' => 'https://example.com/voice.ogg',
]);
```

### `answerCallbackQuery(array $payload)`

Описание: отвечает на callback query после нажатия inline-кнопки.
Возвращает: `array` со статусом ответа на callback query.

```php
$telegram->answerCallbackQuery([
    'callback_query_id' => $callbackQueryId,
    'text' => 'Done',
    'show_alert' => false,
]);
```

### `setMyCommands(array $commands)`

Описание: задает список команд бота в интерфейсе Telegram.
Возвращает: `array` со статусом операции.

```php
$telegram->setMyCommands([
    ['command' => 'start', 'description' => 'Start bot'],
    ['command' => 'help', 'description' => 'Help'],
]);
```

### `setWebhook(string $url, ?string $secret = null)`

Описание: устанавливает webhook URL и опциональный secret token.
Возвращает: `array` со статусом операции.

```php
$telegram->setWebhook(
    'https://your-domain.com/telegram/webhook',
    'your-webhook-secret'
);
```

### `getWebhookInfo()`

Описание: возвращает текущий статус и параметры webhook.
Возвращает: `array` с метаданными webhook.

```php
$info = $telegram->getWebhookInfo();
```

### `deleteWebhook(bool $dropPendingUpdates = false)`

Описание: удаляет webhook и может сбросить отложенные update.
Возвращает: `array` со статусом операции.

```php
$telegram->deleteWebhook(true);
```

### `getUpdates(?int $offset = null, ?int $limit = null, ?int $timeout = null)`

Описание: получает update в режиме polling.
Возвращает: `array<int, array<string, mixed>>` со списком update.

```php
$updates = $telegram->getUpdates(
    offset: 0,
    limit: 100,
    timeout: 10
);
```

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
