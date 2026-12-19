<div id="top" align="center">

# Task Management Toolbar (TaskFlow)

**A clean, modular TaskFlow workspace powered by React 19, Vite, Framer Motion, and Lucide React.**

<p>
  <a href="https://github.com/ARPAN111-111/Task-Management-Toolbar/actions/workflows/frontend-ci.yml">
    <img src="https://github.com/ARPAN111-111/Task-Management-Toolbar/actions/workflows/frontend-ci.yml/badge.svg" alt="Frontend CI" />
  </a>
  <a href="https://github.com/ARPAN111-111/Task-Management-Toolbar/actions/workflows/validate-json.yml">
    <img src="https://github.com/ARPAN111-111/Task-Management-Toolbar/actions/workflows/validate-json.yml/badge.svg" alt="Validate JSON" />
  </a>
  <img src="https://img.shields.io/github/last-commit/ARPAN111-111/Task-Management-Toolbar?style=flat-square" alt="Last Commit" />
  <img src="https://img.shields.io/github/commit-activity/m/ARPAN111-111/Task-Management-Toolbar?style=flat-square" alt="Commit Activity" />
  <img src="https://img.shields.io/github/repo-size/ARPAN111-111/Task-Management-Toolbar?style=flat-square" alt="Repo Size" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT License" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Framer_Motion-14.3-0055FF?style=for-the-badge&logo=framer&logoColor=white" alt="Framer Motion" />
  <img src="https://img.shields.io/badge/Lucide_React-1.59-F56565?style=for-the-badge" alt="Lucide React" />
  <img src="https://img.shields.io/badge/ESLint-Configured-4B32C3?style=for-the-badge&logo=eslint&logoColor=white" alt="ESLint" />
</p>

<p>
  <a href="#overview">Overview</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#interactive-explorer">Interactive Docs</a> •
  <a href="#roadmap">Roadmap</a> •
  <a href="#contributing">Contributing</a>
</p>

</div>

---

## Overview

**Task-Management-Toolbar** organizes the **TaskFlow** application into clean frontend and backend workspaces, paired with automated GitHub Actions checks, repository templates, and structured engineering documentation.

| Layer | Workspace | Key Details |
| :--- | :--- | :--- |
| **Frontend UI** | `TaskFlow/frontend` | React `^19.2.8`, React DOM `^19.2.8`, Framer Motion `^14.3.0`, Lucide React `^1.59.0`, Vite, ESLint |
| **Backend Service** | `TaskFlow/backend` | Dedicated backend workspace with its own `package.json` |
| **Automation** | `.github/workflows` | Automated Frontend CI (`lint` + `build`) and JSON manifest validation |
| **Documentation** | `docs/` | Setup guides, ADRs, frontend/backend references, QA plans, and checklists |

---

## Architecture

```mermaid
flowchart LR
    U[User / Browser] --> F[TaskFlow/frontend<br/>React 19 + Vite + Framer Motion]
    F -->|HTTP / JSON| B[TaskFlow/backend<br/>Server Workspace]
    R[GitHub Push / PR] --> CI1[Frontend CI<br/>ESLint & Vite Build]
    R --> CI2[Validate JSON<br/>package.json Checks]
```

<details>
<summary><b>📂 Click to expand: Repository Structure</b></summary>
<br />

```text
Task-Management-Toolbar/
├── .github/
│   ├── ISSUE_TEMPLATE/        # Bug, feature, and docs issue forms
│   ├── workflows/             # frontend-ci.yml & validate-json.yml
│   ├── CODEOWNERS
│   ├── dependabot.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── docs/
│   ├── setup/                 # Local setup, env vars, editor, troubleshooting
│   ├── architecture/          # System overview, data flow, state, logging
│   ├── frontend/              # Stack, toolbar spec, styling, motion, a11y
│   ├── backend/               # API conventions, status codes, requests template
│   ├── testing/               # QA strategy, smoke tests, browser matrix
│   ├── guides/                # Git workflow, Conventional Commits, PR reviews
│   ├── security/              # Hygiene checklist, secrets handling, audits
│   ├── deployment/            # Build verification, CI overview, rollback plan
│   ├── adr/                   # Architecture Decision Records (0001–0003)
│   └── roadmap/               # Planned milestones and backlog ideas
├── TaskFlow/
│   ├── frontend/              # React + Vite client app
│   └── backend/               # Backend workspace
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
└── README.md
```

</details>

---

## Quick Start

> Ensure **Node.js** (matching `.nvmrc` or current LTS) and **npm** are installed.

```bash
# 1. Clone the repository
git clone [https://github.com/ARPAN111-111/Task-Management-Toolbar.git](https://github.com/ARPAN111-111/Task-Management-Toolbar.git)
cd Task-Management-Toolbar

# 2. Install frontend dependencies & start dev server
cd TaskFlow/frontend
npm install
npm run dev
```

<details>
<summary><b>📜 Click to expand: Available Frontend Scripts & PowerShell Commands</b></summary>
<br />

| Command | Purpose |
| :--- | :--- |
| `npm run dev` | Start Vite development server with HMR |
| `npm run build` | Generate optimized production bundle |
| `npm run lint` | Run ESLint across `TaskFlow/frontend` |
| `npm run preview` | Preview the production build locally |

For backend setup, check `TaskFlow/backend/package.json` for its scripts and keep any real secrets inside an untracked local `.env` file.

**Windows PowerShell shortcut:**
```powershell
Set-Location TaskFlow\frontend; npm install; npm run dev
```

</details>

---

<h2 id="interactive-explorer">Interactive Docs Explorer</h2>

Click any section below to jump directly to the guide you need:

<details>
<summary><b>🚀 Setup & Environment Guides</b></summary>

- [Documentation Hub](docs/README.md)
- [Local Development Setup](docs/setup/local-development.md)
- [Environment Variables Reference](docs/setup/environment-variables.md)
- [VS Code Editor Setup](docs/setup/editor-setup.md)
- [Troubleshooting Guide](docs/setup/troubleshooting.md)

</details>

<details>
<summary><b>🏗️ Architecture & Engineering Decisions</b></summary>

- [Architecture Overview](docs/architecture/overview.md)
- [Task Data Flow](docs/architecture/data-flow.md)
- [State Management Guidelines](docs/architecture/state-management.md)
- [Error Handling Strategy](docs/architecture/error-handling.md)
- [ADR Index (0001–0003)](docs/adr/README.md)

</details>

<details>
<summary><b>🎨 Frontend & Backend References</b></summary>

- [Frontend Stack Overview](docs/frontend/stack-overview.md)
- [Toolbar Feature Specification](docs/frontend/toolbar-spec.md)
- [Animation Guidelines (Framer Motion)](docs/frontend/animations-guide.md)
- [Accessibility Checklist](docs/frontend/accessibility.md)
- [Backend Workspace Guide](docs/backend/overview.md)
- [REST Client Template (`requests-template.http`)](docs/backend/requests-template.http)

</details>

<details>
<summary><b>🧪 Testing, Security & Workflows</b></summary>

- [Testing Strategy](docs/testing/strategy.md)
- [Smoke Test Checklist](docs/testing/smoke-test-checklist.md)
- [Security Hygiene Checklist](docs/security/checklist.md)
- [Conventional Commits Sheet](docs/guides/conventional-commits.md)
- [CI Workflows Overview](docs/deployment/ci-overview.md)

</details>

<details>
<summary><b>❓ Quick Troubleshooting & FAQ</b></summary>

- **Vite port conflict?** Run `npm run dev -- --port 5174`.
- **Broken dependencies after pull?** Delete only `node_modules` inside the affected workspace and run `npm install`.
- **Need more answers?** Check [docs/faq.md](docs/faq.md) and [docs/glossary.md](docs/glossary.md).

</details>

---

## Roadmap

- [x] Separate `TaskFlow/frontend` and `TaskFlow/backend` workspaces
- [x] Repository formatting, `.gitignore`, license, and community policies
- [x] GitHub Actions CI workflows (`frontend-ci.yml`, `validate-json.yml`)
- [x] Structured engineering documentation hub under `docs/`
- [ ] Add live UI screenshots / GIF preview of the toolbar
- [ ] Expand automated unit and integration tests
- [ ] Finalize keyboard shortcuts helper and saved filter presets

Explore full details in [docs/roadmap/README.md](docs/roadmap/README.md).

---

## Contributing

Contributions, bug reports, and docs improvements are welcome!

- Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
- Report bugs or suggest features via [GitHub Issues](https://github.com/ARPAN111-111/Task-Management-Toolbar/issues/new/choose).
- Follow [SECURITY.md](SECURITY.md) for sensitive security issues.
- Review recent updates in [CHANGELOG.md](CHANGELOG.md).

---

<div align="center">

Made with focus by **[@ARPAN111-111](https://github.com/ARPAN111-111)** • Licensed under [MIT](LICENSE)

<a href="#top">⬆️ Back to Top</a>

</div>
