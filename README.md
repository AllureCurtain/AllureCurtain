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

- `2026-12-10` · [xcomptek/awesome-saas-boilerplates](https://github.com/xcomptek/awesome-saas-boilerplates/pull/282) — Add Sextant to React / Other
- `2026-12-10` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/269) — feat: add Creem MoR payment provider, Stripe promo/invoice flags, and CLI support
- `2026-12-10` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/271) — feat: add DESIGN.md spec, self-hosted fonts, and dual-theme design system for content app
- `2026-12-10` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/270) — feat: add Latin multi-locale i18n (en/es/fr), LocaleSwitcher, and localized blog overrides
- `2026-12-10` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/268) — feat: add shared email layout, verification template, and Better Auth magic link
- `2026-12-10` · [AllureCurtain/sextant](https://github.com/AllureCurtain/sextant/pull/267) — chore: add workspace doctor, schema parity check, monitor cadence, and agent discovery audit
- `2026-12-06` · [AllureCurtain/oxsum](https://github.com/AllureCurtain/oxsum/pull/1324) — feat(web): Request Logs slide-over drawer and complete zh-CN localization audit
- `2026-12-06` · [AllureCurtain/oxsum](https://github.com/AllureCurtain/oxsum/pull/1323) — feat(web): multi-rail merchant setup, batch redemptions, crypto ops, and unified topup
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
