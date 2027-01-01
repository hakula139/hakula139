<div align="center">

# Hi, I'm Hakula Chen :wave:

[Blog] · [LinkedIn] · [Email]

[![wakatime][WakaTime badge]][WakaTime profile]

</div>

## About

- :briefcase: **Core Engineer @ [JQ Investments]** (2024–present) · Quantitative data infra, full-stack data and auth platforms, and AI engineering tooling
- :briefcase: **Former Game Server Engineer @ TiMi, Tencent** (2021–2024) · *[Assassin's Creed Jade]* (C++, Go infra / observability, Python E2E), *[DreamStar]* (Java), TiMi Best New Talent Award 2022
- :mortar_board: **BSc, Computer Science ([Honors]), Fudan University** (2018–2022)
- :trophy: **No. 2 High School of ECNU**, Basic Science Experimental Class (2015–2018) · **#34 CPhO** 1st Prize, tied #15 in Shanghai
- :memo: Writing on **[HAKULA†CHANNEL][Blog]** · More on my [about page]
- :speech_balloon: Reach me via **[Email]**, **[Telegram]**, or **[WeChat]** (`hakula_1234567`)

## Selected projects

Active projects live in **[Hakula Lab]**, and archived projects live in **[Hakula Attic]**.

### AI Agent Engineering

- **[oxide-code]** — Minimal, everything-as-a-plugin coding agent harness in Rust.

  - Built for fast-moving AI workflows where monolithic harnesses accumulate legacy weight: core tools, compaction, guardrails, memory, pluggable auth, and schedules all run across a language-agnostic, [out-of-process JSON-RPC 2.0 boundary][oxide-code protocol] so every layer can be swapped independently.
  - Consolidates 15+ fragmented features across Claude Code, Codex, and other harnesses (from `AGENTS.md`, skills, and workflows to modes, hooks, subagents, and agent teams) onto [6 orthogonal primitives][oxide-code principles].
  - Lightweight [~23 MiB native binary][oxide-code performance] with < 10 ms startup, zero telemetry, a [local session daemon][oxide-code daemon], [native ACP][oxide-code acp], [Nix flake][oxide-code nix] support, read-only XDG config, and [non-destructive SQLite session trees][oxide-code sessions].

### Declarative Nix & DevOps

- **[nixos-config]** — Unified flake managing NixOS servers, macOS and WSL workstations, and air-gapped Docker dev containers.

  - [Colmena and disko deployments][nixos-config architecture] with CI-to-deploy derivation checks, Tailscale remote builders, and a self-hosted OIDC binary cache.
  - Powering [10+ hardened self-hosted services][nixos-config services] with encrypted `sops-nix` secrets and automated recipient auditing.

- **[agents.nix]** — Declarative multi-harness orchestration layer for AI coding agents via Home Manager and `nix-darwin`.

  - Shares one configuration across Claude Code, Codex, Antigravity, OMP, and Oxide Code with profile / provider switching, capability-based model routing, and [role-based multi-agent orchestration][agent company].
  - Eval-time validated permission policies, Nushell hooks, runtime-only secret paths, and [shared skills][plugins].

- **[devkit]** & **[flake-catalog]** — DRY, org-wide engineering presets and package catalog shared across 20+ repos.

  - Reusable GitHub Actions workflows (CI, OIDC binary caching, releases, Renovate) paired with shared Nix devShells, typed Nushell tooling, pre-commit / linter presets, and a locked package catalog.

### Full-Stack & Web Engineering

- **[HAKULA†CHANNEL][Blog]** — Personal site built on a self-authored static and edge stack.

  - **[kiln]**: Rust static site generator built for CJK technical writing, featuring [Pandoc attributes and nestable, data-driven `:::` directives][kiln syntax], page-bundle CSS / Tailwind, content-hashed assets, and WebP LQIP placeholders.
  - **[IgnIt]**: Tailwind CSS v4 glassmorphism theme with semantic design tokens, content-gated asset loading, and CJK typography.
  - **[twikoo-api-worker]** & **[b2-worker]**: Cloudflare Workers edge services for D1 / R2 comments and zero-egress Backblaze B2 proxying.

## Technologies

- **Languages**: C++, Python, TypeScript, Rust, Nix, Nushell
- **AI Engineering**: CLI-first harness engineering, multi-agent orchestration, memory systems, agent evaluation
- **Data & Storage**: Apache Arrow, Parquet, DuckDB, PostgreSQL
- **Infra & DevOps**: Docker, Kubernetes, GitOps, Prometheus, Grafana, Nix / NixOS, Cloudflare Workers
- **Web**: Vue, Tailwind CSS

## Activity

<div align="center">

[![Hakula's coding activity over the last seven days][Wakapi weekly dark]][Wakapi link dark]
[![Hakula's coding activity over the last seven days][Wakapi weekly light]][Wakapi link light]
[![Hakula's all-time coding activity][Wakapi all-time dark]][Wakapi link dark]
[![Hakula's all-time coding activity][Wakapi all-time light]][Wakapi link light]

[![Hakula's GitHub activity][GitHub activity dark]][GitHub activity link dark]
[![Hakula's GitHub activity][GitHub activity light]][GitHub activity link light]

</div>

[Blog]: https://hakula.xyz
[LinkedIn]: https://www.linkedin.com/in/hakula
[Email]: mailto:i@hakula.xyz
[WakaTime badge]: https://wakapi.hakula.xyz/api/badge/Hakula/interval:any?label=wakatime
[WakaTime profile]: #activity

[JQ Investments]: https://www.jqinvestments.com
[Assassin's Creed Jade]: https://www.assassinscreedjade.com
[DreamStar]: https://ymzx.qq.com
[Honors]: https://cs.fudan.edu.cn/15/97/c24752a267671/page.htm
[about page]: https://hakula.xyz/about-me/
[Telegram]: https://t.me/hakulaTG
[WeChat]: https://hakula.xyz/assets/images/social/wechat.webp

[Hakula Lab]: https://github.com/hakulab
[Hakula Attic]: https://github.com/hakulattic
[oxide-code]: https://github.com/hakulab/oxide-code
[oxide-code protocol]: https://ox.hakula.xyz/reference/plugins/protocol/
[oxide-code principles]: https://ox.hakula.xyz/architecture/principles/
[oxide-code performance]: https://ox.hakula.xyz/reference/core/performance/
[oxide-code daemon]: https://ox.hakula.xyz/reference/core/daemon/
[oxide-code acp]: https://ox.hakula.xyz/reference/extensions/acp/
[oxide-code nix]: https://ox.hakula.xyz/guides/nix/
[oxide-code sessions]: https://ox.hakula.xyz/reference/core/sessions/
[nixos-config]: https://github.com/hakulab/nixos-config
[nixos-config architecture]: https://github.com/hakulab/nixos-config/blob/main/docs/reference/architecture.md
[nixos-config services]: https://github.com/hakulab/nixos-config/tree/main/modules/nixos
[agents.nix]: https://github.com/hakulab/agents.nix
[agent company]: https://github.com/hakulab/agents.nix/blob/main/docs/agent-company.md
[plugins]: https://github.com/hakulab/plugins
[devkit]: https://github.com/hakulab/devkit
[flake-catalog]: https://github.com/hakulab/flake-catalog
[kiln]: https://github.com/hakulab/kiln
[kiln syntax]: https://github.com/hakulab/kiln/blob/main/docs/syntax.md
[IgnIt]: https://github.com/hakulab/IgnIt
[twikoo-api-worker]: https://github.com/hakulab/twikoo-api-worker
[b2-worker]: https://github.com/hakulab/b2-worker

[Wakapi link dark]: https://wakapi.hakula.xyz#gh-dark-mode-only
[Wakapi link light]: https://wakapi.hakula.xyz#gh-light-mode-only
[Wakapi weekly dark]: https://github-stats.hakula.xyz/api/wakatime?username=Hakula&api_domain=wakapi.hakula.xyz&range=last_7_days&theme=github_dark&bg_color=00000000&hide_border=true&disable_animations=true&layout=compact&langs_count=12&hide=Unknown&card_width=420&custom_title=This%20week%20I%20spent%20my%20time%20on#gh-dark-mode-only
[Wakapi weekly light]: https://github-stats.hakula.xyz/api/wakatime?username=Hakula&api_domain=wakapi.hakula.xyz&range=last_7_days&theme=default&bg_color=00000000&hide_border=true&disable_animations=true&layout=compact&langs_count=12&hide=Unknown&card_width=420&custom_title=This%20week%20I%20spent%20my%20time%20on#gh-light-mode-only
[Wakapi all-time dark]: https://github-stats.hakula.xyz/api/wakatime?username=Hakula&api_domain=wakapi.hakula.xyz&range=all_time&theme=github_dark&bg_color=00000000&hide_border=true&disable_animations=true&layout=compact&langs_count=12&hide=CSV,Diff,Dotenv,Git,INI,JSON,JSONC,Markdown,Text,TOML,Unknown,XML,YAML&card_width=420&custom_title=All-time%20coding%20activity#gh-dark-mode-only
[Wakapi all-time light]: https://github-stats.hakula.xyz/api/wakatime?username=Hakula&api_domain=wakapi.hakula.xyz&range=all_time&theme=default&bg_color=00000000&hide_border=true&disable_animations=true&layout=compact&langs_count=12&hide=CSV,Diff,Dotenv,Git,INI,JSON,JSONC,Markdown,Text,TOML,Unknown,XML,YAML&card_width=420&custom_title=All-time%20coding%20activity#gh-light-mode-only

[GitHub activity link dark]: https://github.com/hakula139?tab=repositories#gh-dark-mode-only
[GitHub activity link light]: https://github.com/hakula139?tab=repositories#gh-light-mode-only
[GitHub activity dark]: https://github-stats.hakula.xyz/api?username=hakula139&repo_owners=hakulab,hakulattic&theme=github_dark&bg_color=00000000&hide_border=true&show_icons=true&disable_animations=true&count_private=true&card_width=420#gh-dark-mode-only
[GitHub activity light]: https://github-stats.hakula.xyz/api?username=hakula139&repo_owners=hakulab,hakulattic&theme=default&bg_color=00000000&hide_border=true&show_icons=true&disable_animations=true&count_private=true&card_width=420#gh-light-mode-only
