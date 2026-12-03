---
slug: dash-spec
title: "dash-spec"
description: "Декларативная BI-платформа и DSL (.ds) на .NET 11 (C# 15 / F# 11) для операционных дашбордов с плагинными провайдерами БД и Studio-плагином."
subtitle: "Декларативная BI-платформа и предметно-ориентированный язык (.ds) на .NET 11 (C# 15 / F# 11)"
repo_url: "https://github.com/AI-Guiders/dash-spec"
order: 1
---

DashSpec разделяет декларативную спецификацию отчёта (`.ds` в Git), манифест провайдеров данных (TOML) и модульные плагины (`DashSpec.Plugin.Studio`, `DashSpec.Plugin.Commands`, `DashSpec.Plugin.Export`, стеки визуализации `ECharts` / `Radzen` / `SelfMade`), не привязывая ядро платформы к конкретной СУБД.

| Возможность | Зачем нужна | Статус |
|---|---|---|
| Типизированные модули `.ds` + F# 11 парсер (`DashSpec.Modeling.Parse`) и LSP (`DashSpec.LanguageServer`) | Дашборды, схемы и кросс-фильтры хранятся, проверяются и ревьюятся как код в Git | Shipped (0.5) |
| Ядро без привязки к СУБД + плагины провайдеров (`DashSpec.Connector.SqlServer` и др.) | Подключение источников данных через deployment-манифест TOML без перекомпиляции ядра | Shipped |
| Декларативный `bind` и кросс-фильтрация | Предсказуемый конвейер запросов, лимитов строк и параметров | Shipped |
| Плагинная архитектура поверхностей (`DashSpec.Plugin.Studio`, `Commands`, `Export`, `ECharts`/`Radzen`) | Авторинг спецификаций, командная плоскость и визуальные стеки подключаются плагинами к единому ядру | Shipped |
