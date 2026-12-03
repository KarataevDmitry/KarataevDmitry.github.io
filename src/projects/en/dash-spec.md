---
slug: dash-spec
title: "dash-spec"
description: "Declarative BI platform and DSL (.ds) on .NET 11 (C# 15 / F# 11) for operational dashboards with pluggable DB providers and Studio plugin."
subtitle: "Declarative BI platform and domain-specific language (.ds) on .NET 11 (C# 15 / F# 11)"
repo_url: "https://github.com/AI-Guiders/dash-spec"
order: 1
---

DashSpec decouples declarative report specifications (`.ds` in Git), database-provider deployment manifests (TOML), and modular plugins (`DashSpec.Plugin.Studio`, `DashSpec.Plugin.Commands`, `DashSpec.Plugin.Export`, `ECharts` / `Radzen` / `SelfMade` visualization stacks) without coupling the platform core to a specific database engine.

| Capability | Why it matters | Status |
|---|---|---|
| Typed `.ds` modules + F# 11 parser (`DashSpec.Modeling.Parse`) & LSP (`DashSpec.LanguageServer`) | Dashboards, schemas, and cross-filters live, validate, and get reviewed as code in Git | Shipped (0.5) |
| DB-agnostic core + provider plugins (`DashSpec.Connector.SqlServer`, etc.) | Connect data sources via TOML deployment manifests without recompiling the core | Shipped |
| Declarative `bind` and cross-filtering | Deterministic query pipeline with row limits and parameter binding | Shipped |
| Pluggable surface & authoring architecture (`DashSpec.Plugin.Studio`, `Commands`, `Export`, `ECharts`/`Radzen`) | Specification authoring, command plane, and visualization stacks mount as plugins on top of the core host | Shipped |
