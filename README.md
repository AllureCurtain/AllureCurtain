<h1 align="center">Yao</h1>

<p align="center">
  <strong>Local-first AI agent & developer tools in Rust · Open-source contributor</strong>
</p>

<!-- BEGIN:AUTO:BADGES -->
<p align="center">
  <a href="https://github.com/sandbaseai/sandbase-harness/pulls?q=is%3Apr+author%3AAllureCurtain+is%3Amerged">
    <img alt="Merged PRs in sandbase-harness" src="https://img.shields.io/badge/sandbase--harness-431%20merged%20PRs-2563eb">
  </a>
  <a href="https://github.com/gitmono-dev/mega/pulls?q=is%3Apr+author%3AAllureCurtain+is%3Amerged">
    <img alt="Merged PRs in mega" src="https://img.shields.io/badge/mega-44%20merged%20PRs-2563eb">
  </a>
  <img alt="Rust" src="https://img.shields.io/badge/Rust-b7410e?logo=rust&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri-24c8db?logo=tauri&logoColor=white">
</p>
<!-- END:AUTO:BADGES -->

---

## Open source contributions

**[sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness)** · local-first, self-hosted AI agent runtime · **<!--pr:sandbaseai/sandbase-harness-->431<!--/pr--> merged PRs**

Worked across the sandbox and session layers since mid-September 2026. Main threads:

- **Sandbox work leases** — claim, renewal, and reclaim semantics for sandboxed work; recovery of expired leases, and stopping queued work when a sandbox is released
- **Session lifecycle** — carrying a session's stop into work that arrives later, and keeping a claim scoped to one session and one environment
- **Session resources** — materializing file and repository resources for a session, and resolving the canonical in-sandbox roots on the local backend
- **Credentials** — keyed credential envelopes, excluded positions, and the boundary that keeps another server's credential undecryptable
- **Webhooks** — verifying the delivered signature off the wire, and a configurable auto-disable window
- **API conformance** — pinning wire codes, beta-header resource-family contracts, and pagination rules in tests

**[gitmono-dev/mega](https://github.com/gitmono-dev/mega)** · monorepo platform for Git · **<!--pr:gitmono-dev/mega-->44<!--/pr--> merged PRs**

Worked across the backend over roughly seven months. Main threads:

- **Code blame engine** — implemented the blame API, then refactored it onto block aggregation; fixed refs resolution and path-handling bugs
- **CL merge queue** — built the queue system, later reworked its architecture and position handling
- **Reviewer assignment** — Cedar policy-based assignment, including the secure-path implementation
- **Build triggers** — storage layer, trigger service, and task ID propagation into the build runner
- **Group permissions** — storage models, group/resource service, and the update-group API

**[libra-tools/git-internal](https://github.com/libra-tools/git-internal)** · **<!--pr:libra-tools/git-internal-->3<!--/pr--> merged PRs**

Git note object parsing and generation, plus abstracting the HTTP and SSH protocol layers out of mega into a reusable crate.

## Recent activity

<!-- BEGIN:AUTO:RECENT -->
_Most recently merged pull requests across the projects I work in._

- `2026-12-26` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/316) — refactor: enforce type-aware ESLint, erasable TS, unified package typechecks, and native TS admin-cli
- `2026-12-26` · [AllureCurtain/ferkit](https://github.com/AllureCurtain/ferkit/pull/47) — refactor!: adopt the FerKit Rust style guide and make core enums extensible
- `2026-12-26` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/313) — chore: trim unused vendored Paykeel tarballs and depend directly on consumed @paykeel sub-packages
- `2026-12-26` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/315) — docs: align in-app SaaS /docs and /docs/billing pages with current capabilities
- `2026-12-26` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/314) — ci: parallelize workflow jobs, make product CI database-aware, and exclude template archives from exports
- `2026-12-25` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/308) — feat: reposition Sextant as an Agent-Native Cloudflare SaaS Starter across README, homepage, Agent Ops…
- `2026-12-25` · [AllureCurtain/ferkit](https://github.com/AllureCurtain/ferkit/pull/46) — docs: fix SKILL.md overrides schema and reposition docs for AI agent workflows
- `2026-12-25` · [AllureCurtain/ferkit](https://github.com/AllureCurtain/ferkit/pull/45) — feat(mcp): add zero-leak Airlock tools and Recipe v2 gate evaluation
<!-- END:AUTO:RECENT -->

## Projects

| Project | What it is | Stack |
|---|---|---|
| **[rove](https://github.com/AllureCurtain/rove)** | A local-first coding agent you can inspect, interrupt, resume, and trust. One durable runtime behind Desktop, Web, CLI, and API. | Rust · Tauri · Next.js |
| **[oxsum](https://github.com/AllureCurtain/oxsum)** | Self-hosted, verifiable billing for AI APIs: reserve-then-settle credits, double-entry ledger, Merkle transparency log, and OpenAI-compatible gateway. | Rust · PostgreSQL · React |
| **[sextant](https://github.com/AllureCurtain/sextant)** | Open-source (MIT) Cloudflare-native SaaS starter (`create-sextant` on npm) pairing TanStack Start + Hono with an independent Astro SEO/GEO site. | TypeScript · Cloudflare · Astro |
| **[klip](https://github.com/AllureCurtain/klip)** | Windows clipboard manager — text, images, and files with full-text search, offline OCR, and privacy controls. | Rust · Tauri |
| **[aipop](https://github.com/AllureCurtain/aipop)** | Chrome MV3 extension for selection-based AI: translate, explain, and stream page summaries. Least-privilege, injected on demand. | TypeScript |
| **[narro](https://github.com/AllureCurtain/narro)** | Tech news reader organised into category leaderboards, with read tracking, noise filtering, and AI daily briefings. | TypeScript |

## Stats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/0-profile-details.svg">
    <img alt="Profile details" src="./profile-summary-card-output/default/0-profile-details.svg">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/3-stats.svg">
    <img alt="Stats" height="200" src="./profile-summary-card-output/default/3-stats.svg">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-summary-card-output/github_dark/2-most-commit-language.svg">
    <img alt="Most used languages" height="200" src="./profile-summary-card-output/default/2-most-commit-language.svg">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/streak-dark.svg">
    <img alt="Contribution streak" src="./assets/streak-light.svg">
  </picture>
</p>

<p align="center">
  <sub>
    Cards generated daily by
    <a href="https://github.com/vn7n24fzkq/github-profile-summary-cards">github-profile-summary-cards</a>,
    and the counts, recent activity and streak card by
    <a href="./scripts/update_profile.py">scripts/update_profile.py</a> —
    all committed to this repository, so they render without depending on a third-party service.
  </sub>
</p>
