# Task Management Toolbar (TaskFlow)

A full-stack workspace built around the **TaskFlow** application, pairing a modern React + Vite frontend with a dedicated backend folder.

## Tech Stack (Frontend Confirmed)

| Layer | Package / Tool | Version Spec |
| :--- | :--- | :--- |
| UI Library | React & React DOM | `^19.2.8` |
| Bundler & Dev Server | Vite | Configured via `npm run dev` / `npm run build` |
| Animations | Framer Motion | `^14.3.0` |
| Icons | Lucide React | `^1.59.0` |
| Linting | ESLint | Configured via `npm run lint` |

## Repository Structure

```text
Task-Management-Toolbar/
├── .github/                  # Issue/PR templates, Dependabot, CI workflows
├── docs/                     # Setup, architecture, and troubleshooting guides
├── TaskFlow/
│   ├── frontend/             # React + Vite UI (package.json, index.css, source files)
│   └── backend/              # Backend service workspace (package.json, API files)
├── .editorconfig
├── .prettierrc.json
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Getting Started (Frontend)

```bash
cd TaskFlow/frontend
npm install
npm run dev
```

### Available Frontend Scripts

| Command | Action |
| :--- | :--- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Generate production build |
| `npm run lint` | Run ESLint across frontend source files |
| `npm run preview` | Preview the production build locally |

## Documentation & Policies

- [Documentation Hub](docs/README.md)
- [Local Development Setup](docs/setup/local-development.md)
- [Troubleshooting Guide](docs/setup/troubleshooting.md)
- [Contributing Guidelines](CONTRIBUTING.md)
- [Security Policy](SECURITY.md)
- [Changelog](CHANGELOG.md)

## License

Released under the [MIT License](LICENSE).
