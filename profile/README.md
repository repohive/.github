<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/repohive/.github/main/assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/repohive/.github/main/assets/banner-light.svg" />
    <img alt="RepoHive — Autonomous multi-bot GitHub repository maintenance" src="https://raw.githubusercontent.com/repohive/.github/main/assets/banner-light.svg" width="600" />
  </picture>

  <p><strong>Autonomous GitHub repository maintenance platform — triage, fix, review, rebase, and ship on autopilot.</strong></p>

  <p>
    <a href="https://repohive.stashdev.com"><img alt="repohive.stashdev.com" src="https://img.shields.io/badge/repohive.stashdev.com-C23E1B?style=flat-square&logo=googlechrome&logoColor=F7F5F0" /></a>
    <a href="https://github.com/apps/repohive"><img alt="RepoHive GitHub App" src="https://img.shields.io/badge/GitHub%20App-Install%20RepoHive-181816?style=flat-square&logo=github&logoColor=F7F5F0" /></a>
    <a href="https://github.com/repohive/.github/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-181816?style=flat-square&labelColor=181816" /></a>
  </p>

  <p>
    <a href="https://repohive.stashdev.com">Website</a> &nbsp;•&nbsp;
    <a href="https://platform.repohive.stashdev.com">Platform</a> &nbsp;•&nbsp;
    <a href="https://docs.repohive.stashdev.com">Docs</a> &nbsp;•&nbsp;
    <a href="https://github.com/apps/repohive">GitHub App</a>
  </p>
</div>

---

## What is RepoHive?

**RepoHive** orchestrates a coordinated swarm of seven specialized autonomous bots — `triage`, `fix`, `review`, `rebase`, `bump_deps`, `plan`, and `build` — that continuously maintain GitHub repositories inside isolated sandboxes. It handles issue triage, root-cause bug fixes, dependency upgrades, PR reviews, conflict rebases, and safe rollbacks under explicit `.agents/` repository policies.

- **Policy-first autonomy:** Every repository controls allowed paths, branch rules, approval gates, and kill switches via `.agents/` policies. Every GitHub write passes through a deterministic, policy-gated Trusted Write Gate.
- **Isolated execution:** Untrusted repository code runs inside ephemeral sandboxes; GitHub App credentials stay strictly inside the control plane.
- **Durable orchestration:** Backed by Temporal workflows and PostgreSQL for resumable multi-step runs, full audit trails, and instant rollbacks.
- **Self-hostable & open:** Run the entire stack on a single Linux host behind Caddy HTTPS with Docker Compose, or scale workers independently.

## Product

| | Link | What you'll find |
| :--- | :--- | :--- |
| 🌐 | [repohive.stashdev.com](https://repohive.stashdev.com) | Product website, features, and pricing |
| 🛠️ | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) | Control plane: connect repositories, watch live Hive runs, approve and roll back changes |
| 📚 | [docs.repohive.stashdev.com](https://docs.repohive.stashdev.com) | Architecture, agents, `.agents/` policies, GitHub App setup, API reference, and self-hosting |
| 🤖 | [github.com/apps/repohive](https://github.com/apps/repohive) | Install the RepoHive GitHub App on your repositories |

## Repositories

| Repository | Purpose | Live URL |
| :--- | :--- | :--- |
| [`repohive/core`](https://github.com/repohive/core) | Autonomous maintenance engine, FastAPI control-plane API, Temporal worker, policy runtime, and Docker Compose stack | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/site`](https://github.com/repohive/site) | Public marketing website with interactive Live Hive Codebase visualization and full SEO | [repohive.stashdev.com](https://repohive.stashdev.com) |
| [`repohive/platform`](https://github.com/repohive/platform) | Logged-in control-plane web app for repo onboarding, live agent runs, approvals, rollbacks, and billing | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/docs`](https://github.com/repohive/docs) | Searchable documentation covering architecture, agents, `.agents/` policies, GitHub App setup, and self-hosting | [docs.repohive.stashdev.com](https://docs.repohive.stashdev.com) |
| [`repohive/mobile`](https://github.com/repohive/mobile) | Expo + React Native mobile shell for the control plane with zero-flash WebView, persistent auth, and deep linking | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/.github`](https://github.com/repohive/.github) | Organization profile and community defaults (this repository) | [repohive.stashdev.com](https://repohive.stashdev.com) |

## Self-Hosting Quickstart

```bash
mkdir -p /opt/repohive && cd /opt/repohive
git clone https://github.com/repohive/core.git
git clone https://github.com/repohive/site.git
git clone https://github.com/repohive/platform.git
git clone https://github.com/repohive/docs.git

cd core
cp .env.example .env
# Edit .env with strong random passwords and keys
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml exec -T api alembic upgrade head
```

Read the full setup guide at [docs.repohive.stashdev.com](https://docs.repohive.stashdev.com).

## Brand

The RepoHive mark is a 7-facet architectural hexagon: six outer wedge facets around a vermilion core, one facet for each bot in the Hive plus the core that coordinates them.

| Token | Hex | Usage |
| :--- | :--- | :--- |
| Alabaster | `#F7F5F0` | Backgrounds, gaps between facets, dark-mode facets |
| Obsidian | `#181816` | Outer facets on light backgrounds, primary text |
| Vermilion | `#C23E1B` | Central core, accents |

Brand assets (logo marks, square logo, light/dark README banners, social preview, icons) live in [`assets/`](https://github.com/repohive/.github/tree/main/assets).

## License

All RepoHive repositories are released under the [MIT License](https://github.com/repohive/.github/blob/main/LICENSE).
