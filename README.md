<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banners/lighthouse-readme-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banners/lighthouse-readme-banner-light.png">
    <img alt="Lighthouse — Discover what matters. Preserve what you learn. Improve what you build." src="assets/banners/lighthouse-readme-banner-light.png" width="100%">
  </picture>
</h1>

<p align="center"><strong>Persistent, self-hosted research intelligence for an evolving world.</strong></p>

<p align="center">
  <a href="#current-public-preview">Public preview</a> &nbsp;·&nbsp;
  <a href="#capability-tiers">Capability tiers</a> &nbsp;·&nbsp;
  <a href="#the-research-cycle">Research cycle</a> &nbsp;·&nbsp;
  <a href="#long-term-direction">Long-term direction</a> &nbsp;·&nbsp;
  <a href="#case-studies-and-demonstrations">Case studies</a> &nbsp;·&nbsp;
  <a href="#participating">Participate</a>
</p>

<p align="center"><sub>Public developer preview &nbsp;·&nbsp; MIT licensed &nbsp;·&nbsp; Python 3.11+ &nbsp;·&nbsp; no releases yet</sub></p>

---

Lighthouse is an open-source initiative building a self-hosted, profile-driven research intelligence and preservation platform. Its mission is to connect discovery, trustworthy evidence and human judgment with continuous improvement.

The current public developer preview provides the foundational monitoring and intelligence engine. Broader research, preservation and automation capabilities are being developed and evaluated separately.

> [!NOTE]
> **Where things stand.** This repository is a public developer preview of the foundational monitoring and intelligence engine on `main`. Newer research-preservation and automation work is being developed and evaluated privately and is not in this repository. Every capability described below is placed in one of four explicit [capability tiers](#capability-tiers).

## Why Lighthouse exists

Knowledge is growing faster than our ability to understand it.

Important discoveries become buried. Research becomes fragmented. Valuable connections go unnoticed. What we learn is often lost when our tools, systems and circumstances change.

Lighthouse is being built as a persistent, self-hosted research intelligence and preservation platform: to discover relevant information, preserve knowledge and its origins, identify meaningful connections and uncover opportunities for improvement, on infrastructure the individual controls.

**Your knowledge. Your infrastructure. Your direction.**

## Principles

| # | Principle | Meaning |
|---|---|---|
| 1 | **Knowledge should endure.** | What we learn should survive the tools we use. |
| 2 | **Evidence should remain accessible.** | Conclusions should never become disconnected from their sources. |
| 3 | **Intelligence should serve the individual.** | People should retain control of their knowledge, infrastructure and decisions. |
| 4 | **Discovery should lead to progress.** | Research should help us understand and improve the world around us. |

## Capability tiers

Lighthouse separates what exists in this public repository from private development, future directions and long-term hypotheses. Every topic in this document belongs to one of four tiers:

| Tier | Scope and current status |
|---|---|
| **Public-preview functionality** | **In this public repository today.** The foundational monitoring and intelligence engine on `main` (MIT licensed, no releases or tags): public signals collected into scored alerts, correlated in a local SQLite graph, with a command-line interface and read-only MCP query tools. |
| **Private demonstrated capabilities** | **Demonstrated in private local development, not in this repository.** Newer research preservation, watchers, limitation checks and supervised workers. |
| **Proposed features** | **Directions being explored. Not commitments, and no timelines.** Governed research automation, skill intelligence *(proposed long-term direction only — not implemented)*, technological sovereignty patterns, provider-neutral AI, research continuity across changing tools, selective knowledge exchange and additional research profiles. |
| **Theoretical future applications** | **Long-term vision and hypotheses, not proven outcomes.** Continuously improving personal intelligence and the [AI-abundant software hypothesis](#theoretical-future-applications). |

## The research cycle

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/diagrams/lighthouse-cycle-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/diagrams/lighthouse-cycle-light.png">
    <img alt="The research cycle: Discover, Preserve, Understand, Improve, then back to Discover." src="assets/diagrams/lighthouse-cycle-light.png" width="100%">
  </picture>
</p>

The cycle describes the intended direction of a persistent research system whose usefulness compounds as knowledge and experience accumulate:

- **Discover.** Find developments that matter to a personal research profile.
- **Preserve.** Keep evidence and its origins intact and accessible.
- **Understand.** Identify limitations and connect potential solutions to existing needs.
- **Improve.** Inform human decisions about what to build or change next.

The current public preview covers parts of *Discover* and *Preserve*. Not every stage is automated or publicly demonstrated today, and the cycle is not intended to run without people making the decisions.

## Long-term direction

*Tier: **Proposed features** — directions being explored, not commitments and without timelines.*

As Lighthouse evolves beyond its initial monitoring engine, four long-term themes guide the design:

- **Governed research automation.** Bounded, inspectable automation that gathers, filters and organizes research under explicit human-defined profiles and approval boundaries rather than open-ended autonomous action.
- **Skill intelligence** *(proposed long-term direction only — not implemented).* Preserving and refining repeatable research procedures and analytical methods as durable, inspectable artifacts alongside the evidence they produce. This is a proposed long-term direction only and is not implemented in either the public preview or private development.
- **Technological sovereignty.** Keeping personal research archives, profiles, integrity records and workflows on infrastructure the individual controls, in open and inspectable formats that outlast any single vendor or tool.
- **Provider-neutral AI.** Keeping the core deterministic and local-first while exploring optional model interfaces that avoid lock-in to any single AI provider and preserve human verification.

## Case studies and demonstrations

### Discovery Pilot — From research to measurable improvement

> [!NOTE]
> **Tier: Private demonstrated capabilities.** This demonstration took place in private local development. Its supporting evidence is privately retained and is not linked here. It is not independently reproducible from the current public developer preview, which does not include this code or evidence.

In the **Discovery Pilot**, a private, optional capability for observing a repository's declared dependencies was evaluated against real repositories. It silently omitted dependency lock files it did not recognize, yet still reported coverage as complete.

Targeted public research compared four responses and recommended a minimal, deterministic approach, off by default. The bounded improvement recognizes additional dependency file names without reading or parsing them, lists them as unsupported and unread, and reports coverage as incomplete when they are present.

An offline comparison with the prior behavior used three distinct sets of repository file paths, with criteria fixed before any run:

- **Coverage:** more honest. Previously omitted lock files and hidden manifest files were listed explicitly.
- **Accuracy:** every dependency fact extracted from supported declaration files was unchanged.
- **Provenance and privacy:** full provenance, reproducible results, unchanged default-off behavior, and no privacy findings in the dependency outputs.
- **Overhead:** negligible, under 1.5% runtime and under 0.1% database size on the largest repository tested.

**Remaining limitations:** formats that are recognized but not read stay out of scope by design, so questions that need their contents remain unanswered. Three path sets do not prove generalization across ecosystems or everyday use. The capability remains bounded, experimental, and off by default.

## Current public preview

*Tier: **Public-preview functionality** — `main` branch, MIT licensed, no releases or tags.*

This repository contains the foundational monitoring and intelligence engine: a local-first Python application (Python 3.11+) that collects public signals into scored alerts and correlates them in a local SQLite graph, with a command-line interface and read-only MCP query tools. In the current preview, supported public signal sources include SEC 8-K filings, ADSB/OpenSky military aviation transponder feeds, arXiv research publications and DoD/NASA/DoE government newsrooms.

- The core pipeline is deterministic and does not require a language model (an optional narrative-analysis edge exists in the preview source, with `anthropic>=0.30` listed in `pyproject.toml`).
- A SHA-256 integrity hash is stored with each correlation. Signed attestation is not produced.
- This repository contains application source only; no packaged release is published.
- It does not contain the newer private research-preservation capabilities listed above.

Running the `lighthouse` CLI commands below requires an editable install (`pip install -e ".[dev]"`) and `.env` setup as documented in [CONTRIBUTING.md](CONTRIBUTING.md). A few read-only commands, as documented in this repository:

```bash
python main.py --dry-run                       # no alert/correlation writes; skips IPFS and Nostr
lighthouse status                              # DB, schema, keys, recent activity
lighthouse alerts --min-score 0.75 --limit 20  # scored signals
```

Setup, configuration, limitations and the complete command reference are maintained in the existing developer documentation:

| Topic | Document |
|---|---|
| Current preview capabilities | [docs/CAPABILITIES.md](docs/CAPABILITIES.md) |
| Development setup and tests | [CONTRIBUTING.md](CONTRIBUTING.md) · [Developer Docs](docs/site/README.md) |
| Code structure | [docs/ARCHITECTURE_INDEX.md](docs/ARCHITECTURE_INDEX.md) |
| Security posture | [docs/SECURITY.md](docs/SECURITY.md) |
| Architecture decisions | [docs/adr/](docs/adr/README.md) |
| Change history | [CHANGELOG.md](CHANGELOG.md) |

## Theoretical future applications

*Tier: **Theoretical future applications** — hypothesis and vision, not a forecast or proven economic outcome.*

### The AI-abundant software hypothesis

As AI makes creating software less expensive, value may shift toward problem discovery, contextual knowledge, trustworthy evidence, verification and accumulated intelligence. If that holds, knowing what is worth building may become more important than knowing how to build it. In the furthest version of the idea, software could be generated around needs as they are discovered.

Lighthouse explores that possibility. It is a hypothesis, not a forecast or a demonstrated economic outcome. Lighthouse has not shown it, and the project's current work does not depend on it being true.

## Participating

Lighthouse is at an early, public-preview stage. The most useful contributions right now are careful reading and honest feedback:

- **Questions and corrections.** Open an issue if something in the documentation is unclear, inaccurate or overstated.
- **Bug reports.** Issues against the public preview are welcome. Include what you ran and what you expected.
- **Code.** Pull requests follow [CONTRIBUTING.md](CONTRIBUTING.md). Lint and unit tests must pass.

Newer capabilities will appear in this repository only after passing a public-readiness review.

## Working name

Lighthouse is a working name for an independent research initiative. It is not affiliated with other software or organisations that use the same name, and no trademark is claimed.

## License

Released under the [MIT License](LICENSE).

Third-party code and the terms it is used under are recorded in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). This includes a demonstration and test helper probably adapted from the BIP-340 reference implementation, used under the MIT License and not intended for production keys.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo/lighthouse-mark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo/lighthouse-mark-light.png">
    <img alt="Lighthouse mark" src="assets/logo/lighthouse-mark-light.png" width="72">
  </picture>
  <br>
  <sub>Discover what matters. Preserve what you learn. Improve what you build.</sub>
</p>
