<div align="center">

# 🍳 System Design Cookbook

**A practical, opinionated playbook for designing systems that survive real traffic — and real interviews.**

*Requirements → API → data model → high-level design → deep dives. No fluff, no buzzword bingo.*

[![Stars](https://img.shields.io/github/stars/saranshbansal/system-design-cookbook?style=for-the-badge&logo=github&color=181717)](https://github.com/saranshbansal/system-design-cookbook/stargazers)
[![Forks](https://img.shields.io/github/forks/saranshbansal/system-design-cookbook?style=for-the-badge&logo=github&color=181717)](https://github.com/saranshbansal/system-design-cookbook/forks)
[![Last commit](https://img.shields.io/github/last-commit/saranshbansal/system-design-cookbook?style=for-the-badge)](https://github.com/saranshbansal/system-design-cookbook/commits/main)
[![Guides](https://img.shields.io/badge/guides-16-6f42c1?style=for-the-badge)](#at-a-glance)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](#contributing)

[**Core concepts**](core-concepts) · [**Design walkthroughs**](design-walkthroughs) · [**Learning paths**](#learning-paths) · [**Framework**](#the-six-step-interview-framework)

</div>

---

> Most system-design resources hand you a glossary. This one hands you the **reasoning**: what to decide, when to decide it, and what it costs. Every walkthrough shows the tradeoffs behind the diagram — including the designs that look fine on a whiteboard and fall apart at scale.

## Table of Contents

- [Why This Cookbook](#why-this-cookbook)
- [At a Glance](#at-a-glance)
- [Repository Map](#repository-map)
- [Core Concepts](#core-concepts)
- [Design Walkthroughs](#design-walkthroughs)
- [Learning Paths](#learning-paths)
- [Anatomy of a Walkthrough](#anatomy-of-a-walkthrough)
- [The Six-Step Interview Framework](#the-six-step-interview-framework)
- [Capacity Cheat Sheet](#capacity-cheat-sheet)
- [How to Use This Repository](#how-to-use-this-repository)
- [Turn Any Walkthrough Into a Mock Interview](#turn-any-walkthrough-into-a-mock-interview)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [Further Reading](#further-reading)
- [License](#license)

## Why This Cookbook

- **Decision-first, not tool-first.** We start from requirements and constraints, then choose technologies. Not the other way around.
- **Bad → Good → Great.** Walkthroughs don't pretend there's one correct answer. They show why the obvious design fails and what a senior engineer does instead.
- **Numbers when they matter.** Capacity math justifies (or rejects) sharding, caching, and fan-out. It's never recited for show.
- **Interview-grade depth.** Every walkthrough covers functional and non-functional requirements, the system interface, the data model, the hard deep-dives, and the questions an interviewer will actually ask.
- **Real diagrams.** 20+ architecture and sequence diagrams live under [`resources/img`](resources/img).

## At a Glance

| | |
| :-- | :-- |
| 📚 Core concepts | **9** deep-dive notes |
| 🏗️ End-to-end walkthroughs | **7** complete system designs |
| 🖼️ Diagrams & figures | **20+** architecture, flow, and sequence diagrams |
| ✍️ Distilled notes | **2,300+** lines of decision-ready writing |

## Repository Map

```text
system-design-cookbook/
├── core-concepts/                 # Timeless building blocks, one file per topic
│   ├── important-numbers.MD       # Latency, throughput, and storage envelopes
│   ├── networking.MD              # Protocols, load balancing, the physics of latency
│   ├── CAP-theorem.MD             # Consistency vs. availability in practice
│   ├── consistent-hashing.MD      # Elastic distribution without mass data movement
│   ├── data-modelling.MD          # Relational vs. NoSQL, normalization tradeoffs
│   ├── db-indexing.MD             # How indexes work and how to reason about them
│   ├── sharding.MD                # Shard keys, hot spots, and when *not* to shard
│   ├── caching.MD                 # Strategies, eviction, stampedes, invalidation
│   └── api-design.MD              # REST vs. GraphQL vs. gRPC, pagination, idempotency
├── design-walkthroughs/           # Full systems, from requirements to final design
│   ├── design-url-shortner.MD
│   ├── design-rate-limiter.MD
│   ├── design-object-store.MD
│   ├── design-twitter-feed.MD
│   ├── design-uber.MD
│   ├── design-ad-click-aggregator.MD
│   └── design-top-k-video.MD
└── resources/
    └── img/                       # Architecture + sequence diagrams used throughout
```

## Core Concepts

The fundamentals that show up in almost every design problem. Read these first — they turn a walkthrough from a story into a set of decisions.

| Concept | What you'll learn | Level |
| :-- | :-- | :-- |
| [**Numbers to Know**](core-concepts/important-numbers.MD) | The latency, throughput, and storage figures that actually drive decisions — and when one node is enough. | ⭐ Start here |
| [**Networking Essentials**](core-concepts/networking.MD) | HTTP vs. WebSockets vs. SSE vs. gRPC, L4 vs. L7 load balancing, and the physics of latency. | ⭐ Start here |
| [**CAP Theorem**](core-concepts/CAP-theorem.MD) | Consistency vs. availability during partitions, and how to mix consistency models within one system. | Core |
| [**Consistent Hashing**](core-concepts/consistent-hashing.MD) | Why `hash % N` breaks on scale-out — and the ring that keeps data movement small. | Core |
| [**Data Modeling**](core-concepts/data-modelling.MD) | Relational vs. NoSQL, normalization vs. denormalization, and designing around access patterns. | Core |
| [**Database Indexing**](core-concepts/db-indexing.MD) | Index types, query planning, write amplification, and how to reason about indexes out loud. | Deep dive |
| [**Sharding**](core-concepts/sharding.MD) | Shard-key selection, hot spots, cross-shard transactions — and why you probably shouldn't shard yet. | Deep dive |
| [**Caching**](core-concepts/caching.MD) | Strategies, eviction, distributed caches, stampedes, warming, invalidation, and observability. | Deep dive |
| [**API Design**](core-concepts/api-design.MD) | REST vs. GraphQL vs. gRPC, pagination, idempotency, versioning, and operational concerns. | Deep dive |

## Design Walkthroughs

Seven systems, each taken from a blank page to a defensible final design. Every one follows the same structure so you can compare decisions across problems.

| System | The hard problem | What makes it worth reading |
| :-- | :-- | :-- |
| [**URL Shortener**](design-walkthroughs/design-url-shortner.MD) | Generating unique short codes and redirecting fast at 1B URLs / 100M DAU. | Base62 counters vs. hashing, cache + CDN layers, and the capacity math behind scaling. |
| [**Distributed Rate Limiter**](design-walkthroughs/design-rate-limiter.MD) | Enforcing limits at 1M req/s with low latency and high availability. | Client identity, a configurable rules engine, `429` semantics, hot keys, and dynamic config. |
| [**Object Store (Dropbox)**](design-walkthroughs/design-object-store.MD) | Uploads, downloads, sharing, and multi-device sync — safely and at scale. | Explicit **Bad → Good → Great** comparisons, chunked resumable uploads, share tables, and security. |
| [**Twitter Feed**](design-walkthroughs/design-twitter-feed.MD) | Fan-out for the home timeline when a few users have tens of millions of followers. | Push vs. pull vs. hybrid, ranking, hot-user handling, caching/TTLs, and SLOs. |
| [**Uber**](design-walkthroughs/design-uber.MD) | Real-time location updates and matching riders to drivers. | Proximity search, overload control, exactly-one matching, request durability, and scaling levers. |
| [**Ad Click Aggregator**](design-walkthroughs/design-ad-click-aggregator.MD) | Producing 1-minute metrics over massive click volume. | Real-time aggregation, data flow, count consistency, and the tradeoffs behind the final design. |
| [**Top K Video**](design-walkthroughs/design-top-k-video.MD) | Computing trending videos at massive scale. | A three-level progression: single server → distributed time windows → hybrid approximation. |

## Learning Paths

### Path 1 — Build the foundation (≈ 1 week)

Read the core concepts in dependency order, then immediately apply each one to a walkthrough.

```mermaid
flowchart LR
    A["Numbers<br/>& Networking"] --> B["CAP<br/>& Data Modeling"]
    B --> C["Indexing<br/>& Sharding"]
    C --> D["Caching &<br/>Consistent Hashing"]
    D --> E["API<br/>Design"]
    E --> F["Apply to a<br/>walkthrough"]
    F --> G["Mock<br/>interview"]
    style A fill:#eef2ff,stroke:#6366f1
    style G fill:#ecfdf5,stroke:#10b981
```

### Path 2 — Interview sprint (≈ 1 week)

| Day | Focus | Apply it to |
| :-- | :-- | :-- |
| 1 | Numbers, Networking | URL Shortener |
| 2 | CAP, Data Modeling | Rate Limiter |
| 3 | Indexing, Sharding | Object Store |
| 4 | Caching, Consistent Hashing | Twitter Feed |
| 5 | API Design | Uber |
| 6 | Review weak spots | Ad Click Aggregator |
| 7 | Full mock, no notes | Top K Video |

### Path 3 — Senior/Staff depth

Read [Object Store](design-walkthroughs/design-object-store.MD), [Rate Limiter](design-walkthroughs/design-rate-limiter.MD), [Ad Click Aggregator](design-walkthroughs/design-ad-click-aggregator.MD), and [Top K Video](design-walkthroughs/design-top-k-video.MD) for the *Great* designs, failure modes, and the tradeoff discussions — not just the happy path.

## Anatomy of a Walkthrough

Every walkthrough is designed to mirror a real interview loop:

1. **Problem framing** — restate the system in one sentence and expose the ambiguity.
2. **Requirements** — functional and non-functional, plus an explicit *out of scope* line.
3. **Core entities & data model** — what exists, how it's keyed, and what access patterns matter.
4. **System interface / API** — the contract before the architecture.
5. **High-level design** — boxes, arrows, and the request path.
6. **Deep dives** — the 2–4 things that actually make the problem hard, often as **Bad → Good → Great**.
7. **Final design & interviewer questions** — the version you'd actually defend.

## The Six-Step Interview Framework

A reusable script for any design question:

1. **Frame the problem** *(~2 min)* — what are we building, for whom, and at what scale?
2. **Nail the requirements** *(~5 min)* — functional, non-functional, and out-of-scope.
3. **Do the math that matters** *(~3 min)* — only when it changes a decision.
4. **Sketch the interface and data model** *(~5 min)* — API first, then keys and indexes.
5. **Draw the high-level design** *(~10 min)* — read path, write path, and storage.
6. **Deep-dive the riskiest parts** *(~15 min)* — failure modes, hot keys, consistency, and what you'd monitor.

> If a decision can't change because of a number, don't do the math. If it can, show the arithmetic out loud.

## Capacity Cheat Sheet

From [Numbers to Know](core-concepts/important-numbers.MD) — the orders of magnitude behind most scaling decisions.

| Layer | Typical single-node envelope | Start thinking about scaling when… |
| :-- | :-- | :-- |
| **Cache** | ~1 ms latency · 100k+ ops/s · memory-bound | latency > 1 ms · memory > 80% · heavy churn/thrashing |
| **Database** | up to ~50k tx/s · sub-5 ms cached reads · 64 TiB+ storage | writes > 10k TPS · uncached reads > 5 ms · geographic needs |
| **App server** | 100k+ connections · 8–64 cores · 64–512 GB RAM | CPU > 70% · latency over SLA · ~100k connections/instance |
| **Message queue** | up to ~1M msgs/s per broker · sub-5 ms · ~50 TB | ~800k msgs/s · ~200k partitions · growing consumer lag |

## How to Use This Repository

```bash
git clone https://github.com/saranshbansal/system-design-cookbook.git
cd system-design-cookbook
```

- **Studying:** read a concept, then immediately open the walkthrough that uses it.
- **Practicing:** cover the diagrams and design the system yourself first. Diff your answer against the walkthrough.
- **Searching:** the notes are plain Markdown — grep them.
  ```bash
  rg -n "consistent hashing|cache stampede|fan-out" .
  ```
- **Reviewing:** keep the [six-step framework](#the-six-step-interview-framework) open during mock interviews.

## Turn Any Walkthrough Into a Mock Interview

Paste this into your favorite LLM, then pick a system:

```text
You are a senior staff engineer running a system design interview.
Problem: <pick one system from the repository>.
Do not reveal the design. Ask me clarifying questions one at a time,
push back on vague requirements, and challenge my scaling assumptions
with numbers. At the end, score me on: requirements, data model,
API, high-level design, deep dives, and tradeoff communication.
```

## Contributing

Contributions are welcome — especially new walkthroughs and sharper explanations of tradeoffs.

- **Keep the structure:** requirements → interface → high-level design → deep dives → final design.
- **Prefer decisions over definitions.** Explain *when* and *why*, not just *what*.
- **Add diagrams** under [`resources/img`](resources/img) and reference them relatively (`../resources/img/...`).
- **Update this README** if you add a concept or walkthrough.
- **One topic per file**, `.MD` extension, matching the existing naming.

Open a PR with a short description of the problem and the key tradeoffs you cover.

## Roadmap

- [x] 9 core-concept deep dives
- [x] 7 end-to-end design walkthroughs
- [ ] More systems: notification service, news feed, payments/ledger, web crawler, distributed cache, chat
- [ ] Flashcard / quiz mode for spaced repetition
- [ ] Published, searchable site
- [ ] Repository license

## Further Reading

These notes are meant to be used alongside the classics and real-world engineering writing:

- *Designing Data-Intensive Applications* — Martin Kleppmann
- *System Design Interview, Vol. 1 & 2* — Alex Xu
- *Site Reliability Engineering* — Google
- Engineering blogs from Netflix, Uber, Discord, Cloudflare, and AWS Architecture

## License

No license has been added yet. Until one is chosen, treat the content as shared for personal learning. If you'd like to reuse or redistribute it, please open an issue.

---

<div align="center">

**If this helped you reason through a design, ⭐ the repo — it helps others find it.**

Maintained by [Saransh Bansal](https://github.com/saranshbansal)

</div>
