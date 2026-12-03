---
slug: cdp-mcp
title: "cdp-mcp"
description: "Unified agent-IDE substrate (Cognitive Dev Platform) over Roslyn C#, F#, TypeScript, DAP debugging, build, terminal, and memory."
subtitle: "Cognitive Dev Platform — durable agent-IDE substrate and MCP facade"
repo_url: "https://github.com/AI-Guiders/cdp-mcp"
order: 2
---

`cdp-mcp` unifies compiler semantics (C#, F#, TypeScript), semantic-anchor buffers, build/test execution, DAP debugging (`netcoredbg`), IDE terminal, hybrid codebase indexing, and memory into a single durable service (`CdpService` + `CdpGatekeeper`).

| Capability | Why it matters | Status |
|---|---|---|
| Phase-routed catalog `catalog = f(phase, object, language)` | Exposes only tools relevant to the active phase (`recall → explore → clarify → act → verify → handoff`) | Shipped |
| Semantic buffers and anchors (C#, F#, XML) | Structural AST-aware edits without losing buffer state or corrupting files | Shipped |
| Durable `CdpService` + `CdpGatekeeper` | Session state, loaded solutions, and terminals survive client restarts and hot deployments | Shipped |
| Integrated DAP debugging, `csx_run_plan` & `Bug Δradius gate` | Verify hypotheses via breakpoints and isolated git-worktree sandboxes instead of log guessing | Shipped |
