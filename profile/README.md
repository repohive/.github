<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/repohive/.github/main/assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/repohive/.github/main/assets/banner-light.svg" />
    <img alt="RepoHive — Autonomous multi-bot GitHub repository maintenance" src="https://raw.githubusercontent.com/repohive/.github/main/assets/banner-light.svg" width="600" />
  </picture>

  <p><strong>Autonomous GitHub repository maintenance: triage, fix, review, rebase, and ship on autopilot. Use it as a hosted SaaS or self-host the MIT-licensed stack.</strong></p>

  <p>
    <a href="https://repohive.stashdev.com/?redirect=false"><img alt="repohive.stashdev.com" src="https://img.shields.io/badge/repohive.stashdev.com-C23E1B?style=flat-square&logo=googlechrome&logoColor=F7F5F0" /></a>
    <a href="https://github.com/apps/repohive"><img alt="RepoHive GitHub App" src="https://img.shields.io/badge/GitHub%20App-Install%20RepoHive-181816?style=flat-square&logo=github&logoColor=F7F5F0" /></a>
    <a href="https://github.com/repohive/.github/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-181816?style=flat-square&labelColor=181816" /></a>
  </p>

  <p>
    <a href="https://repohive.stashdev.com/?redirect=false">Website</a> &nbsp;•&nbsp;
    <a href="https://repohive.stashdev.com/pricing">Pricing</a> &nbsp;•&nbsp;
    <a href="https://platform.repohive.stashdev.com">Platform</a> &nbsp;•&nbsp;
    <a href="https://docs.repohive.stashdev.com">Docs</a> &nbsp;•&nbsp;
    <a href="https://github.com/apps/repohive">GitHub App</a>
  </p>
</div>

---

## What is RepoHive?

**RepoHive** runs seven specialized maintenance bots on your GitHub repositories: `triage`, `fix`, `review`, `rebase`, `bump_deps`, `plan`, and `build`. They triage issues, patch bugs, review pull requests, rebase stale branches, upgrade dependencies, and turn approved plans into pull requests. Each bot works inside an ephemeral, zero-credential sandbox.

- **Policy-first autonomy:** Each repository controls enabled bots, slash commands, allowed paths, diff budgets, verification commands, and approval gates in `.agents/policy.json` and `.agents/environment.json`.
- **Trusted Write Gate:** Bots return a typed report and a patch. The control plane, outside the sandbox, pins policy to the base commit, scans for secrets, enforces path and size limits, and only then writes to GitHub. `import-linter` checks in CI that agents, sandboxes, the LLM gateway, and policy code cannot import the GitHub client.
- **Durable orchestration:** A FastAPI control plane, Temporal workflows, and PostgreSQL keep multi-step runs resumable and record logs, approvals, and rollback receipts.
- **Bring your own LLM key:** Every plan, hosted or self-hosted, uses your own OpenAI, Anthropic, or OpenRouter key, stored encrypted.
- **Two ways to run it:** **RepoHive Cloud**, hosted by RepoHive, or **Self-Hosted**, the same MIT-licensed stack on your own Linux server with Docker Compose.

## Product

| | Link | What you'll find |
| :--- | :--- | :--- |
| 🌐 | [repohive.stashdev.com](https://repohive.stashdev.com/?redirect=false) | Product website, features, and [pricing](https://repohive.stashdev.com/pricing) |
| 🛠️ | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) | Cloud console: setup wizard, repositories, runs, live logs, approvals, rollbacks, alerts, schedules, team members, and billing |
| 📚 | [docs.repohive.stashdev.com](https://docs.repohive.stashdev.com) | [Cloud quickstart](https://docs.repohive.stashdev.com/cloud), [self-hosting](https://docs.repohive.stashdev.com/self-hosting), bots, policies, GitHub App setup, and [plans](https://docs.repohive.stashdev.com/billing-and-entitlements) |
| 🤖 | [github.com/apps/repohive](https://github.com/apps/repohive) | The hosted RepoHive GitHub App |

## Quickstart: RepoHive Cloud (hosted SaaS)

1. **Create a workspace.** Open [platform.repohive.stashdev.com/signup](https://platform.repohive.stashdev.com/signup) and continue with GitHub or sign up with email. New workspaces start in the Guided Setup Wizard at `/dashboard/setup`.
2. **Install the GitHub App.** In step 1 of the wizard, install the hosted [RepoHive GitHub App](https://github.com/apps/repohive) on your account or organization and choose the repositories it may access.
3. **Add your LLM key.** In step 2, paste your own OpenAI, Anthropic, or OpenRouter API key and pick a default model. Use **Test** to check the key.
4. **Enable repositories and deploy the bots.** In step 3, select repositories within your plan's repository allowance, choose the bots and a stack preset, then preview the generated `.agents/` files and open the setup pull request. Review and merge it into the default branch.
5. **Trigger a bot.** Open an issue to start triage, or post a slash command as a new comment on an issue or pull request. The whole comment must be the command:

   | Command | Bot | Where |
   | :--- | :--- | :--- |
   | `/triage` or `/repohive triage` | `triage` | Issue |
   | `/fix` or `/repohive fix` | `fix` | Issue |
   | `/review` or `/repohive review` | `review` | Pull request |
   | `/rebase` or `/repohive rebase` | `rebase` | Pull request |
   | `/bump-deps` or `/repohive bump-deps` | `bump_deps` | Issue or pull request |
   | `/plan` or `/repohive plan` | `plan` | Issue |
   | `/build` or `/repohive build` | `build` | Issue or pull request |

   The setup wizard writes short commands such as `/fix` and also accepts the `/repohive fix` form. A repository whose `.agents/policy.json` lists only `/repohive …` commands accepts only that form. Only people with write, maintain, or admin access to the repository can trigger bots, and which bots run depends on your plan and the repository policy.
6. **Follow up in the console.** Watch runs and logs under `/dashboard/runs` and `/dashboard/logs`, approve held writes under `/dashboard/approvals`, and undo bot writes under `/dashboard/rollbacks` (close an unmerged PR and delete its branch, open a revert PR for a merged change, or restore the previous policy snapshot). Manage teammates under `/dashboard/team`, Slack or Discord alerts under `/dashboard/alerts`, and cron schedules under `/dashboard/schedules`.

## Self-Hosting (open source)

**Requirements:** a Linux server (amd64 or arm64) with Docker Engine and the Docker Compose plugin, Git, and a domain with public HTTPS, because GitHub must deliver webhooks over HTTPS. The worker starts sandboxes through the host Docker socket.

```bash
# 1. Clone core and the console side by side (site and docs are optional)
sudo mkdir -p /opt/repohive && sudo chown "$USER" /opt/repohive && cd /opt/repohive
git clone https://github.com/repohive/core.git
git clone https://github.com/repohive/platform.git
# Optional: git clone https://github.com/repohive/site.git
# Optional: git clone https://github.com/repohive/docs.git

# 2. Configure core/.env
cd core
cp .env.example .env
```

Edit `core/.env`. Keep `SELF_HOSTED=true`, set `REPOHIVE_ENV=production` and `DEV_AUTH=false`, and set strong values for `POSTGRES_PASSWORD` and `REPOHIVE_SECRET_KEY`. Point `DASHBOARD_URL`, `API_PUBLIC_URL`, and `CORS_ORIGINS` at your console domain, for example `https://hive.example.com`. GitHub App credentials and LLM keys are entered later in the console, not in `.env`. Optionally set `REPOHIVE_ADMIN_LOGINS` or `REPOHIVE_ADMIN_EMAILS` to grant access to the super-admin console, which is served at the root of the `admin.` host.

```bash
# 3. Build the sandbox image, start the stack, and apply migrations (run from core/)
export DOCKER_GID=$(stat -c %g /var/run/docker.sock)
docker build -f infra/docker/Dockerfile.sandbox -t repohive/sandbox:latest .
docker compose -f docker-compose.prod.yml up -d --build
docker compose -f docker-compose.prod.yml run --rm --no-deps api alembic -c packages/db/alembic.ini upgrade head

# 4. Check the API
curl -fsS http://127.0.0.1:8000/api/v1/health
```

Run Compose from `core/`, because `docker-compose.prod.yml` builds `platform`, `site`, and `docs` from sibling directories. If you did not clone `site` or `docs`, remove those services from the file first. The API listens on `127.0.0.1:8000` and the console on `127.0.0.1:3101`.

5. **Add HTTPS.** Proxy your console domain to the console, which forwards `/api/*` to the API, and route `/webhooks/github` to the API on `127.0.0.1:8000`. With Caddy:

   ```caddyfile
   hive.example.com {
       reverse_proxy /webhooks/github 127.0.0.1:8000
       reverse_proxy 127.0.0.1:3101
   }
   ```

6. **Finish setup in the console.** Open your console, create the first workspace, and use the Guided Setup Wizard. Register your own GitHub App through GitHub's App Manifest flow or enter an existing App ID, private key, and webhook secret. Add your LLM key, connect repositories, merge the setup pull request, and trigger bots with the same slash commands as Cloud.

Scale workers with `docker compose -f docker-compose.prod.yml up -d --scale worker=3`. The full guide is at [docs.repohive.stashdev.com/self-hosting](https://docs.repohive.stashdev.com/self-hosting).

## Plans

Limits below come from the plan definitions in [`repohive/core`](https://github.com/repohive/core/blob/main/packages/billing/src/repohive_billing/entitlements.py). Prices are the ones shown on the [pricing page](https://repohive.stashdev.com/pricing).

| | Self-Hosted | Cloud Free | Cloud Pro | Cloud Team | Cloud Enterprise |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Price | Free (MIT) | $0 | $29 / workspace / month | $99 / workspace / month | Custom |
| Active repositories | Unlimited | 2, public only | 10, public and private | 9,999 | 99,999 |
| Concurrent runs | Your server's capacity | 1 | 3 | 10 | 50 |
| Sandbox minutes / month | Unlimited | 60 | 600 | 3,000 | 20,000 |
| Bots | All 7 | triage, fix, review | + rebase, bump_deps | All 7, including plan and build | All 7 |
| Log retention | Depends on workspace plan | 7 days | 30 days | 90 days | 365 days |
| LLM | Your own key | Your own key | Your own key | Your own key | Your own key |

On Self-Hosted, `SELF_HOSTED=true` turns off Stripe and the Cloud repository, concurrency, sandbox-minute, and bot limits. Console features on Self-Hosted are unlocked for every generally available feature, including approval gates, so held runs can always be approved or rejected. Beta features stay opt-in unless `REPOHIVE_LICENSE_TIER=enterprise`.

## Repositories

| Repository | Purpose | Live URL |
| :--- | :--- | :--- |
| [`repohive/core`](https://github.com/repohive/core) | FastAPI control-plane API, Temporal worker, seven bots, policy runtime, billing and entitlements, and the Docker Compose stack | [platform.repohive.stashdev.com/api/v1/health](https://platform.repohive.stashdev.com/api/v1/health) |
| [`repohive/platform`](https://github.com/repohive/platform) | Next.js console for workspace setup, repositories, runs, approvals, rollbacks, alerts, schedules, team members, settings (custom sandbox runner, SAML SSO & SCIM), and billing, plus the operator console served at root paths on the `admin.` host | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/site`](https://github.com/repohive/site) | Public marketing website with the interactive Live Hive Codebase hero, pricing, and contact | [repohive.stashdev.com](https://repohive.stashdev.com/?redirect=false) |
| [`repohive/docs`](https://github.com/repohive/docs) | Searchable documentation: quickstart, self-hosting, bots, policies, GitHub App, API reference, and plans | [docs.repohive.stashdev.com](https://docs.repohive.stashdev.com) |
| [`repohive/mobile`](https://github.com/repohive/mobile) | Expo and React Native shell for the console with persistent sign-in, deep links, and a typed native bridge | [platform.repohive.stashdev.com](https://platform.repohive.stashdev.com) |
| [`repohive/libs`](https://github.com/repohive/libs) | Private authoring workspace for the shared design tokens, styles, UI components, and release tooling | Private |
| [`repohive/.github`](https://github.com/repohive/.github) | Organization profile and brand assets (this repository) | [github.com/repohive](https://github.com/repohive) |

## Shared npm packages

The web apps and mobile app use three MIT-licensed packages published from `repohive/libs`:

| Package | Current version | Contents |
| :--- | :--- | :--- |
| [`@repohive/tokens`](https://www.npmjs.com/package/@repohive/tokens) | 0.1.1 | Design tokens (`tokens.css`, `tailwind.css`, `native`) |
| [`@repohive/styles`](https://www.npmjs.com/package/@repohive/styles) | 0.1.1 | Shared `rh-*` pattern classes (`patterns.css`) |
| [`@repohive/ui-components`](https://www.npmjs.com/package/@repohive/ui-components) | 0.2.1 | React 19 components, including Button, OptionsSelect, ThemeToggle, StatusPill, and floating toasts |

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
