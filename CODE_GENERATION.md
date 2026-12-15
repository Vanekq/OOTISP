# Настройка генерации исходного кода

Модель ЛР7 в `LevisJeans.qea` настроена по паттерну NVIDIA:

- **Язык генерации:** PHP (`GenType = PHP`) для классов моделей, контроллеров и перечислений.
- **Целевой стек проекта:** PHP 8.4 / Laravel 13.x; PostgreSQL 16.
- **Путь моделей:** `Generated/Models/<ClassName>.php` (`GenFile` stores the class filename).
- **Путь контроллеров:** `Generated/Controllers/<ClassName>.php` (`GenFile` stores the class filename).
- **Типы атрибутов:** типы PostgreSQL, соответствующие существующему справочнику EA (например `INTEGER`, `SMALLINT`, `TIMESTAMP`, `NUMERIC`, `BOOLEAN`, `BYTEA`, `CHAR(n)`, `TEXT`). Коллекции представлены типом `array`; перечисления имеют значения.

## Генерация в Enterprise Architect

1. Открой `LevisJeans.qea` в Enterprise Architect.
2. В Browser найди **Лабораторная работа №7 — Диаграмма классов → Models** или **Controllers**.
3. Выбери нужный класс или пакет и вызови **Generate Source Code**.
4. Убедись, что выбран язык **PHP**; если EA запрашивает папку назначения, выбери `Generated/Models` или `Generated/Controllers` относительно каталога проекта.
5. Повтори генерацию для второго пакета.

Созданы настройки для генерации PHP-заготовок из UML. Это не готовая реализация контроллеров Laravel и не сгенерированные SQL-миграции; тела методов и ORM-маппинг нужно наполнить отдельно. Если EA показывает диалог выбора папки, он относится к локальной установке и должен быть подтверждён на компьютере, где открыт проект.
