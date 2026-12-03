---
slug: dash-spec
title: "dash-spec"
description: "Declarative BI platform and DSL (.ds) for operational dashboards with pluggable database providers."
subtitle: "Declarative BI platform and domain-specific language (.ds) for operational dashboards"
repo_url: "https://github.com/AI-Guiders/dash-spec"
order: 1
---

DashSpec decouples declarative report specifications (`.ds` in Git), database-provider deployment manifests (TOML), and visual surfaces (**Web Host**, **[DashSpec Studio](https://github.com/AI-Guiders/dash-spec-studio)**) without coupling the platform core to a specific database engine.

| Capability | Why it matters | Status |
|---|---|---|
| Typed `.ds` modules (`host`, `catalog`, `dashboard`, `section`) | Dashboards, schemas, and cross-filters live and get reviewed as code in Git | Shipped (0.x) |
| DB-agnostic core + provider plugins (`DashSpec.Connector.SqlServer`, etc.) | Connect data sources via TOML deployment manifests without recompiling the core | Shipped |
| Declarative `bind` and cross-filtering | Deterministic query pipeline with row limits and parameter binding | Shipped |
| Platform / surface split (Web Host / DashSpec Studio) | One specification engine powers both the web viewer and the authoring studio | Active development |
