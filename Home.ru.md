# Laravel Telegram Package Wiki

> [English version](./Home) | [Русская версия](./Home.ru)

## Что это за пакет?

**Laravel Telegram Package** — это набор инструментов для интеграции Telegram Bot API в Laravel-приложения.  
Он предоставляет удобный клиент, обработку webhook, polling-команду и привычную для Laravel конфигурацию.

## Быстрые ссылки

- [Установка](./Installation.ru)
- [Конфигурация](./Configuration.ru)
- [Telegram Client](./TelegramClient.ru)
- [Webhook](./Webhook.ru)
- [Консольный polling](./ConsolePolling.ru)
- [Тестирование](./Testing.ru)
- [FAQ](./FAQ.ru)
- [Changelog](../CHANGELOG.md)

## Для кого пакет

- Laravel-разработчики, внедряющие Telegram-ботов
- Команды, строящие автоматизации и уведомления в чатах
- Проекты, где нужна обработка обновлений через webhook или polling

## Поддерживаемый стек

- PHP 8.4+
- Laravel 13+
- Поддержка Pest / PHPUnit

## Минимальный пример

```php
$telegram = app(\Lermal\LaravelTelegram\TelegramClient::class);
$telegram->sendMessage(chatId: 123456789, text: 'Привет из Laravel!');