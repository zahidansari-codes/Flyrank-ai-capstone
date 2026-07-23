# FlyRank AI Capstone

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Internship repository for designing, building, and documenting AI-powered product work at FlyRank.

## Table of Contents

- [About](#about)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Documentation](#documentation)
- [License](#license)

## About

This repository contains capstone deliverables for the **FlyRank AI internship**. Work here focuses on applying modern AI tooling to real product problems—experimentation, integration, evaluation, and handoff documentation suitable for review and deployment.

> **Status:** Initial project scaffolding. Application code and runtime tooling will be added as milestones are defined.

## Tech Stack

| Area | Technologies |
| ---- | ------------ |
| Language & runtime | TypeScript, Node.js |
| AI & agents | LLM APIs, prompt workflows, assistant tooling (e.g. Claude, Cursor) |
| Frontend | React or team-selected framework (as applicable) |
| Backend | REST or RPC APIs, environment-based configuration (as applicable) |
| Tooling | Git, [Conventional Commits](https://www.conventionalcommits.org/), lint/format (when configured) |
| Configuration | Environment variables via `.env` (not committed; see `.gitignore`) |

Update this table when frameworks, data stores, or deployment targets are added.

## Getting Started

### Prerequisites

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) (LTS recommended, when the project adds a Node manifest)
- API keys and endpoints required by FlyRank AI features (stored in `.env`)

### Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/<owner>/Flyrank-ai-capstone.git
   cd Flyrank-ai-capstone
   ```

2. **Install dependencies** (after `package.json` or other manifests are added)

   ```bash
   npm install
   ```

3. **Configure environment**

   - Copy `.env.example` to `.env` when that file is available.
   - Set required variables for local development.

4. **Run the application** (after scripts are defined in the project manifest)

   ```bash
   npm run dev
   ```

5. **Review project conventions** in [`CLAUDE.md`](CLAUDE.md) before large changes or pull requests.

## Project Structure

```
Flyrank-ai-capstone/
├── README.md           # Project overview and setup
├── LICENSE             # MIT License
├── CLAUDE.md           # Conventions and AI assistant context
├── .gitignore          # Ignored paths and secrets
├── docs/               # Design notes, ADRs, internship deliverables (planned)
├── src/                # Application source code (planned)
├── tests/              # Automated tests (planned)
└── scripts/            # One-off or CI helper scripts (planned)
```

Keep this section aligned with the repository as folders are added or renamed.

## Documentation

- [`CLAUDE.md`](CLAUDE.md) — Coding standards, Git conventions, and guidance for AI-assisted development.
- `docs/` — Architecture notes and internship write-ups (when added).

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.
