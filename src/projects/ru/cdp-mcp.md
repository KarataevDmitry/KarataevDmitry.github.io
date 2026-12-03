---
slug: cdp-mcp
title: "cdp-mcp"
description: "Единая агентная IDE-подложка (Cognitive Dev Platform) поверх Roslyn C#, F#, TypeScript, DAP-отладки, сборки, терминала и памяти."
subtitle: "Cognitive Dev Platform — устойчивая агентная IDE-подложка и MCP-фасад"
repo_url: "https://github.com/AI-Guiders/cdp-mcp"
order: 2
---

`cdp-mcp` объединяет компиляторную семантику (C#, F#, TypeScript), буферы с семантическими якорями, сборку/тесты, DAP-отладчик (`netcoredbg`), IDE-терминал, гибридный индекс кода и память в один durable-сервис (`CdpService` + `CdpGatekeeper`).

| Возможность | Зачем нужна | Статус |
|---|---|---|
| Фазовый каталог `catalog = f(phase, object, language)` | Показывает агенту только релевантные инструменты текущей фазы (`recall → explore → clarify → act → verify → handoff`) | Shipped |
| Семантические буферы и якоря (C#, F#, XML) | Точечные правки по структуре AST без потери контекста и случайного затирания файла | Shipped |
| Durable `CdpService` + `CdpGatekeeper` | Состояние сессии, открытые решения и терминалы переживают рестарты клиента и деплои на лету | Shipped |
| Встроенная DAP-отладка, `csx_run_plan` и `Bug Δradius gate` | Проверка гипотез точками останова и изолированными worktree-песочницами вместо гадания по логам | Shipped |
