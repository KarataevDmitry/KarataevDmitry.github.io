---
slug: guiders-dotnet-platform
title: "guiders-dotnet-platform"
description: "Modular suite of 50+ NuGet packages (AIGuiders.Platform.* and AIGuiders.*) in C# and F#: CommandPlane, notation parsers, code-relation graph, and data bus."
subtitle: "Shared platform contracts, command plane, and notation parsers in C# and F#"
repo_url: "https://github.com/AI-Guiders/guiders-dotnet-platform"
order: 3
---

`guiders-dotnet-platform` and `guiders-core` extract cross-cutting mechanics of the AI Guiders ecosystem into versioned **C# and F#** NuGet packages published via Trusted Publishing.

| Capability | Why it matters | Status |
|---|---|---|
| `CommandPlane` (Slash, Console, JSON/TOML/XML catalogs) | Unified command routing and completion across IDE, CLI, and agent surfaces | Shipped |
| `Notations` (Keyboard: Vim/Neovim/Emacs/KeyGesture; Argument: Kv/Cli/Positional) | Normalizes keybindings and command arguments into strongly typed IR | Shipped |
| `LanguageIntelligence.Relations` (F# SSOT) | Canonical F# domain model for semantic code relations (`RelationSpec`, `Locus`, `NavSeed`) | Shipped |
| `Cockpit.DataBus` & `Transport` (C# / F#) | Event catalog, dispatch policies, and projection graphs for cockpit UIs | Shipped |
