# Installation

> [Русская версия](./Installation.ru) | [English version](./Installation)

## Requirements

- PHP 8.3 or higher
- Laravel 13 or higher
- A Telegram bot token (from [@BotFather](https://t.me/BotFather))

## 1) Install via Composer

```bash
composer require lermal/laravel-telegram-bot
```

## 2) Run installer

```bash
php artisan telegram:install
```

The installer will:

- publish package config (`php artisan vendor:publish --tag=laravel-telegram-config`)
- ask for bot token (`1234567890:ABCDEFG...`)
- ask for bot username (`your_bot_name`)
- ask for Telegram API base URL (default: `https://api.telegram.org`)
- generate and write webhook secret

## 3) Basic setup check

```php
$telegram = app(\Lermal\LaravelTelegram\TelegramClient::class);
```

If this works without exceptions, the package is connected properly.

## Next step

- Continue with [Configuration](./Configuration)
- Then check [Telegram Client](./TelegramClient)
