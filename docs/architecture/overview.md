# Architecture Overview

Task-Management-Toolbar separates UI code and backend services inside TaskFlow:

- TaskFlow/frontend: React 19, Vite, Framer Motion, Lucide React, and index.css
- TaskFlow/backend: Server workspace isolated with its own package.json
- Root: Shared GitHub CI, formatting configs, policies, and documentation

