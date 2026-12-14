# HotelBooking

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=c-sharp&logoColor=white) ![.NET 9](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat) ![xUnit](https://img.shields.io/badge/xUnit-2.9-512BD4?style=flat) ![License](https://img.shields.io/badge/license-MIT-green)

[![Build and Test](https://github.com/puzzlehead-dev/HotelBooking/actions/workflows/build.yml/badge.svg)](https://github.com/puzzlehead-dev/HotelBooking/actions/workflows/build.yml)

Консольное приложение для системы бронирования в отеле на C# / .NET 9

[Read in English](README.md)

## Возможности

- Регистрация и вход (пользователь / администратор).
- Бронирование и отмена брони.
- Просмотр доступных номеров на выбранные даты.
- Уведомления о статусе заявки.
- **Администратор:** принятие/отклонение заявок, управление номерами, просмотр всех заявок.
- Автоматическое завершение просроченных броней при запуске.

## Стек

- C# 13, .NET 9
- Консольный интерфейс
- Файловое хранилище (`Data/*.txt`, разделитель `|`)
- xUnit для тестов
- Основной проект без внешних зависимостей; тесты используют xUnit и стандартные тестовые пакеты

## Запуск

Требуется .NET 9 SDK

Способы:
1) В терминале: `dotnet run --project HotelBooking`
2) Откройте `HotelBooking.sln` в Visual Studio 2022, нажмите `F5` (или `Ctrl+F5` для запуска без отладки).
3) В Rider: откройте `HotelBooking.sln`, нажмите Run.

## Структура проекта

`HotelBooking/` — основной проект, слои внутри:

```text
HotelBooking/
├── HotelBooking.Domain/       # сущности и enum'ы
├── HotelBooking.Storage/      # работа с файлами
├── HotelBooking.Services/     # бизнес-логика
├── HotelBooking.UIConsole/    # консольные меню
└── Program.cs                 # точка входа, сборка зависимостей
```

`HotelBooking.Tests/` — xUnit-тесты. `docs/` — UML-диаграммы.

## Архитектура

Логические слои внутри одного проекта. Зависимости однонаправленные.

```mermaid
flowchart TD
    UI[HotelBooking.UIConsole] --> Services[HotelBooking.Services]
    UI --> Storage[HotelBooking.Storage]
    UI --> Domain[HotelBooking.Domain]
    Services --> Storage
    Services --> Domain
    Storage --> Domain
```

## Диаграмма классов

[Диаграмма классов Domain](docs/domain-class-diagram.svg)

## Тесты

```bash
dotnet test
```

Покрытие: Domain, Storage, Services, всего 256 тестов, все зелёные.

## Статус

На C# / .NET 9. См. [TECHDEBT.md](TECHDEBT.md) — известные ограничения и план улучшений (этапы A/B/C).

## Лицензия

MIT — см. [LICENSE](LICENSE)

## Контакты

[@puzzlehead-dev](https://github.com/puzzlehead-dev)
