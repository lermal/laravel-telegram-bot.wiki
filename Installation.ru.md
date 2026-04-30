# Установка

> [English version](./Installation) | [Русская версия](./Installation.ru)

## Требования

- PHP 8.3 или выше
- Laravel 13 или выше
- Токен Telegram-бота (от [@BotFather](https://t.me/BotFather))

## 1) Установка через Composer

```bash
composer require lermal/laravel-telegram-bot
```

## 2) Запуск установщика

```bash
php artisan telegram:install
```

Установщик:

- публикует конфигурацию пакета (`php artisan vendor:publish --tag=laravel-telegram-config`)
- спрашивает токен бота (`1234567890:ABCDEFG...`)
- спрашивает имя бота (`your_bot_name`)
- спрашивает базовый URL Telegram API (по умолчанию: `https://api.telegram.org`)
- генерирует и записывает webhook secret

## 3) Базовая проверка подключения

```php
$telegram = app(\Lermal\LaravelTelegram\TelegramClient::class);
```

Если код выполняется без исключений, пакет подключен корректно.

## Следующий шаг

- Перейди к [Configuration](./Configuration.ru)
- Затем открой [Telegram Client](./TelegramClient.ru)
