# Allysson Rodrigues

**Full-Stack Engineer (TypeScript, Node.js, React, PostgreSQL) | Governed Agentic Workflows, Linux & DevSecOps**

<p>
  <a href="https://allyssonrodrigues.dev" target="_blank">
    <img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-allyssonrodrigues.dev-0F172A?style=for-the-badge&logo=vercel&logoColor=white" />
  </a>
  <a href="https://g.dev/AllyssonRodrigues" target="_blank">
    <img alt="Google Dev" src="https://img.shields.io/badge/g.dev-AllyssonRodrigues-4285F4?style=for-the-badge&logo=google&logoColor=white" />
  </a>
  <a href="mailto:contato@allyssonrodrigues.dev">
    <img alt="Email" src="https://img.shields.io/badge/Email-contato%40allyssonrodrigues.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
  <a href="https://x.com/AllyssonRodriig" target="_blank">
    <img alt="X" src="https://img.shields.io/badge/X-@AllyssonRodriig-111827?style=for-the-badge&logo=x&logoColor=white" />
  </a>
</p>

I build full-stack web systems, developer tooling, and governed AI engineering workflows with a strong bias toward explicit contracts, automated verification, and supply-chain security. Based in São José dos Pinhais, PR, Brazil — studying Systems Development at SENAI PR and running a daily Linux (Fedora Workstation) engineering stack.

---

## Engineering Principles

- **Explicit contracts over implicit behavior:** clear boundaries, ADRs, and deterministic gates beat tribal knowledge.
- **Verification is part of the loop:** static analysis, automated tests, secret scanning, and signed commits run before merge — never as cleanup.
- **Scoped, safe automation:** AI agents accelerate exploration, refactoring, and review inside kernel sandboxes with explicit human-in-the-loop gates for high-impact changes.
- **Security by default:** SSH-signed commits, SHA-pinned GitHub Actions, read-only workflow tokens, and minimal blast radius.

---

## Selected Work

| Project | Focus | Highlights |
| :--- | :--- | :--- |
| [**Petshop Small Breeds Premium**](https://github.com/Allysson-Rodrigues/petshop-small-breeds-premium) | Full-Stack Production Platform | React, TypeScript, Express, Prisma, PostgreSQL, JWT + RBAC admin dashboard, E2E tests · [Live App](https://app.allyssonrodrigues.tech) |
| [**Voice Note AI**](https://github.com/Allysson-Rodrigues/voice-note-ai) | Desktop AI Dictation App | Electron, TypeScript, Azure Speech-to-Text, safe text injection, adaptive suggestions, privacy controls |
| [**Clean Express API**](https://github.com/Allysson-Rodrigues/clean-express-api) | Backend Architecture Baseline | Node.js ESM, TypeScript, Clean Architecture, TDD, structured validation & error contracts |
| [**Backend TS Foundations**](https://github.com/Allysson-Rodrigues/backend-ts-foundations) | Production API Boilerplate | TypeScript & Express foundation with strict typing, linting, and CI discipline |
| [**TradingView Indicator**](https://github.com/Allysson-Rodrigues/tradingview-indicator) | Quantitative / Pine Script | Structured technical analysis indicator suite (ICT FVG + RSI) for TradingView |
| [**Dotfiles (Fedora Linux)**](https://github.com/Allysson-Rodrigues/dotfiles) | Linux Workstation & Ops | Zsh + Starship, Ghostty, fnm, rootless Podman, Restic/Rclone systemd backups, Git Delta & SSH commit signing |

---

## Governed Agentic Workflow Architecture

I treat AI coding agents as composable components inside a repository-governed control plane rather than ad-hoc chat sessions:

```text
workspace/
├── AGENTS.md                 # Slim multi-runtime startup & execution contract
├── governance/               # Precedence ladder, decision protocol, ADRs, eval suites
├── .agents/
│   ├── agents/               # Versioned specialist subagents (review, debug, db, ops, ui)
│   ├── hooks/                # Unit-tested pre/post safety & task-guard hooks
│   ├── plugins/              # Scoped MCP workspace plugins
│   └── skills/               # Curated, hash-locked operational skills
├── scripts/governance/       # Deterministic health, policy, secret-scan & CI gates
├── 00-inbox/                 # Transient triage surface
├── 01-projects/              # Isolated Git repositories (independent boundaries)
├── 02-areas/                 # Ongoing operational domains
├── 03-resources/             # Reference & compiled knowledge layer
└── 04-archives/              # Completed & superseded records
```

### Multi-Agent & MCP Surface

| Layer | Tools & Surfaces |
| :--- | :--- |
| **Agent Runtimes** | Antigravity CLI (`agy`), Claude Code, Codex CLI, Gemini CLI, OpenCode |
| **Local Memory & Knowledge** | `ai-memory` (local SQLite + on-device embeddings + OKF v0.2 wiki), Obsidian Vault MCP |
| **Engineering MCP Bridges** | GitHub, Linear, Sentry, Playwright, Shadcn, TestSprite, Stitch, Workspace Explorer |

---

## Technical Stack

| Category | Technologies |
| :--- | :--- |
| **Languages & Runtime** | TypeScript, JavaScript (ES6+), Node.js, PowerShell, Bash, Python, SQL |
| **Frontend** | React, Next.js, Vite, Tailwind CSS, shadcn/ui, Playwright |
| **Backend & Data** | Express.js, REST APIs, Clean Architecture, PostgreSQL, SQLite, Prisma |
| **Linux, Infra & Security** | Fedora Workstation, Rootless Podman, Docker, systemd, Restic/Rclone, GitHub Actions (SHA-pinned), SSH Commit Signing |
