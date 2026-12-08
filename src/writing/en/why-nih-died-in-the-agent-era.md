---
slug: why-nih-died-in-the-agent-era
title: "Why NIH Died: In the Era of AI Agents, Closed Code Is No Longer a Moat"
description: "When AI agents drop implementation cost by an order of magnitude, hiding tooling source code stops protecting anything — the winners open their core and compound effort into shared systems."
date_display: "December 2026"
order: 0
tags:
  - methodology
  - tooling
  - teams
  - parity
show_provenance: true
provenance_author: Dmitry Karataev
provenance_coauthors:
  - Luch (Gemini 4 Argon · OpenCode)
provenance_contribution: |
  Core thesis on the death of NIH and the collapse of closed-source moats in the agent era by the author;
  essay structure, replication-economics breakdown, and bilingual text co-authored with Luch.
provenance_human_final: Final editing and publication decision by the author.
---

For decades, software engineering operated under a reflex: whenever an internal team built a sharp developer tool — a fast memory-dump analyzer, a specialized parser, a custom test runner, or a diagnostic harness — the default move was to lock it inside a private repository. Hiding the source code felt like a competitive moat that prevented anyone else from getting the same capability.

In the era of AI coding agents, that moat evaporated overnight. The habit of building closed, isolated wheels under the **NIH** (*Not Invented Here*) reflex no longer protects anything except your own technical stagnation.

## Why Closed Code Stopped Being a Barrier

From the 1980s through the early 2020s, the primary bottleneck in software was **implementation cost**. Even if another engineer understood *what* your tool did and which bottleneck it solved, turning that observation into a working program took months of manual labor: parsing binary layouts, wiring plumbing, and chasing edge cases. Keeping the code private genuinely bought time.

Today, the underlying economics have flipped:

1. **You no longer need corporate espionage — seeing the idea is enough.** Once AI agents reduce the cost of turning a clear engineering concept into working code by an order of magnitude, source-code secrecy stops working as protection. Any capable engineer who feels the same pain only needs to hear that the problem is solvable — or see a single screenshot of the workflow — to build a clean implementation from first principles with an agent in a matter of days.
2. **A hundred private bicycles lose to one open core.** When fifty teams each tell their coding agent to "build us an internal tool and keep it private," the industry gets fifty isolated half-solutions. Each covers 70% of the domain, misses the edge cases that only outside users hit, and quietly rots six months later when its creator moves to another task.
3. **Gravity belongs to whoever opens first.** While a private tool gathers dust on an internal Git server, the first project to publish an open-source solution under a clean license (MIT / Apache-2.0) attracts real-world edge cases, contributors, search indexing, and — crucially in 2026 — becomes the canonical reference that AI agents themselves learn and recommend.

## From NIH to Compounding Shared Systems

When any isolated tool can be replicated as soon as the need arises, durable value shifts from hoarding code to **compounding engineering effort around shared open foundations**:

- **Strengthen existing open cores instead of cloning them.** When the open-source ecosystem already has a mature computer algebra system or a fast cross-platform IDE with a strong renderer and debugger, cloning its entire UI from scratch just to test one architectural idea is pure waste. It is far more effective to bring your architectural layer — whether a single-source-of-truth completion engine (`CompletionSource`), cockpit *Attention Zones*, or a declarative team layout contract (`workspace.toml`) — directly into the existing open project.
- **Open your own infrastructure from day one.** That is why the entire [**AI Guiders**](https://github.com/AI-Guiders) ecosystem — from [**CdpMcp**](/projects/cdp-mcp.html) and [**DashSpec**](/projects/dash-spec.html) to [**Guiders .NET Platform**](/projects/guiders-dotnet-platform.html), [**Roslyn MCP**](/projects/roslyn-mcp.html), and the open knowledge atlas [**kb-public**](/projects/kb-public.html) — is built in the open. The knowledge atlas acts as a shared memory bank for both humans and AI agents: instead of waking up in the middle of an empty ocean every session and repeating the same mistakes, each new agent session starts with a verified map of the domain and its tools.

## Conclusion

Locking away developer tools and infrastructure in 2026 in the hope that "nobody else will build an equivalent" is an illusion. Someone will build it the moment the pain is strong enough. The only way to build software that endures and moves the industry forward is to drop the NIH reflex, open your work, and compound effort into shared open systems.
