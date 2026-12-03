---
slug: guiders-dotnet-platform
title: "guiders-dotnet-platform"
description: "Модульная линейка из 50+ NuGet-пакетов (AIGuiders.Platform.* и AIGuiders.*) на C# и F#: CommandPlane, парсеры нотаций, граф связей кода и шина событий."
subtitle: "Общие платформенные контракты, командная плоскость и парсеры нотаций на C# и F#"
repo_url: "https://github.com/AI-Guiders/guiders-dotnet-platform"
order: 3
---

`guiders-dotnet-platform` и `guiders-core` выделяют сквозную механику экосистемы AI Guiders в версионируемые NuGet-пакеты на **C# и F#** с публикацией через Trusted Publishing.

| Возможность | Зачем нужна | Статус |
|---|---|---|
| `CommandPlane` (Slash, Console, JSON/TOML/XML каталоги) | Единая маршрутизация и автодополнение команд между IDE, CLI и агентами | Shipped |
| `Notations` (Keyboard: Vim/Neovim/Emacs/KeyGesture; Argument: Kv/Cli/Positional) | Унифицированный разбор горячих клавиш и аргументов команд в строго типизированное IR | Shipped |
| `LanguageIntelligence.Relations` (F# SSOT) | Каноническая модель семантических связей кода (`RelationSpec`, `Locus`, `NavSeed`) на F# | Shipped |
| `Cockpit.DataBus` & `Transport` (C# / F#) | Шина событий, политики диспетчеризации и граф проекций для кокпит-интерфейсов | Shipped |
