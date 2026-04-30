# Laravel Telegram Package Wiki

> [Русская версия](./Home.ru) | [English version](./Home)

## What is this package?

**Laravel Telegram Package** is a toolkit for integrating Telegram Bot API into Laravel applications.  
It provides a convenient client, webhook handling, polling command, and framework-friendly configuration.

## Quick links

- [Installation](./Installation)
- [Configuration](./Configuration)
- [Telegram Client](./TelegramClient)
- [Webhook](./Webhook)
- [Console Polling](./ConsolePolling)
- [Testing](./Testing)
- [FAQ](./FAQ)
- [Changelog](../CHANGELOG.md)

## Who is it for?

- Laravel developers integrating Telegram bots
- Teams building chat automation and notifications
- Projects needing webhook or polling update processing

## Supported stack

- PHP 8.4+
- Laravel 13+
- Pest / PHPUnit support

## Minimal example

```php
$telegram = app(\Lermal\LaravelTelegram\TelegramClient::class);
$telegram->sendMessage(chatId: 123456789, text: 'Hello from Laravel!');