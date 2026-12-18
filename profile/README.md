<div align="center">
  <h1>RepoHive</h1>
  <p><strong>Autonomous GitHub repository maintenance platform — triage, fix, review, rebase, and ship on autopilot.</strong></p>
  <p>
    <a href="https://repohive.stashdev.com">Website</a> •
    <a href="https://platform.repohive.stashdev.com">Control Plane</a> •
    <a href="https://docs.repohive.stashdev.com">Documentation</a>
  </p>
</div>

---

## What is RepoHive?

**RepoHive** orchestrates a coordinated swarm of specialized autonomous bots that continuously maintain GitHub repositories inside isolated sandboxes—handling issue triage, root-cause bug fixes, dependency upgrades, PR reviews, conflict rebases, and safe rollbacks under explicit `.agents/` repository policies.

- **Policy-first autonomy:** Every repository controls allowed paths, branch rules, approval gates, and kill switches via `.agents/` policies.
- **Isolated execution:** Untrusted repository code runs inside ephemeral sandboxes; GitHub App credentials stay strictly inside the control plane.
- **Durable orchestration:** Backed by Temporal workflows and PostgreSQL for resumable multi-step runs, full audit trails, and instant rollbacks.
- **Self-hostable & open:** Run the entire stack on a single Linux host behind Caddy HTTPS with Docker Compose, or scale workers independently.

## Repositories

| Repository | Purpose | Live URL |
| :--- | :--- | :--- |
| [`repohive/core`](https://github.com/repohive/core) | Autonomous maintenance engine, FastAPI control-plane API, Temporal worker, policy runtime, and Docker Compose stack | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/site`](https://github.com/repohive/site) | Public marketing website with interactive Live Hive Codebase visualization and full SEO | [repohive.stashdev.com](https://repohive.stashdev.com) |
| [`repohive/platform`](https://github.com/repohive/platform) | Logged-in control-plane web app for repo onboarding, live agent runs, approvals, rollbacks, and billing | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/docs`](https://github.com/repohive/docs) | Searchable documentation covering architecture, agents, `.agents/` policies, GitHub App setup, and self-hosting | [docs.repohive.stashdev.com](https://docs.repohive.stashdev.com) |
| [`repohive/mobile`](https://github.com/repohive/mobile) | Expo + React Native mobile shell for the control plane with zero-flash WebView, persistent auth, and deep linking | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |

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

## License

All RepoHive repositories are released under the [MIT License](https://github.com/repohive/.github/blob/main/LICENSE).
