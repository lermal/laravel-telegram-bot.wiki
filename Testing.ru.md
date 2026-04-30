# Testing

> [English version](./Testing) | [Русская версия](./Testing.ru)

## Основная идея

Пакет тестируется через Pest на базе PHPUnit/Testbench.
Эта страница нужна для быстрого запуска тестов и проверки ключевых flow бота.

## Запуск тестов

Полный прогон:

```bash
vendor/bin/pest
```

Короткий вывод:

```bash
vendor/bin/pest --compact
```

Запуск одного теста по фильтру:

```bash
vendor/bin/pest --compact --filter="polls updates once and stores next offset"
```

## Структура тестов

- `tests/Feature`: поведение команд и интеграционные сценарии
- `tests/Unit`: поведение клиента и низкоуровневая логика
- `tests/TestCase.php`: bootstrap пакета через Testbench

## Что проверять после изменений

- `telegram:install`:
  - задает обязательные вопросы
  - записывает значения в `.env`
- Webhook flow:
  - валидация секрета (`403` при несовпадении)
  - валидация payload (`422` при невалидном body)
- Polling flow:
  - корректное движение offset
  - поведение retry/backoff
  - опции остановки (`--once`, `--max-iterations`, `--stop-when-empty`)

## Полезные паттерны тестирования

- Мокай Telegram-клиент через `TelegramClientInterface`.
- Для telemetry-assert используй `Event::fake()`.
- Во время разработки используй точечные прогоны через `--filter`.

## Диагностика проблем

- `Could not open input file: artisan`:
  - запускай тесты через `vendor/bin/pest` из корня пакета
- Нестабильные падения в polling-тестах:
  - проверь изоляцию cache key в setup тестов
- Ошибки, завязанные на сеть:
  - тесты должны мокать API, а не ходить в реальный Telegram

## Следующий шаг

- Перейди к [FAQ](./FAQ.ru)
- Или посмотри [Console Polling](./ConsolePolling.ru)
