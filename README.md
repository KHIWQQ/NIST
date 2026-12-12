# CDOD — Cyber Defense Operations Dashboard

> An open-source, non-commercial web tool for **defensive cybersecurity** teams to map training challenges and security activities to the **NIST Cybersecurity Framework (CSF) 2.0**, review coverage and export reports.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![React](https://img.shields.io/badge/React-19-61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6)
![Vite](https://img.shields.io/badge/Vite-8-646cff)

---

## Overview

**CDOD** helps blue teams, SOC trainers and cyber range / CTF organizers answer one question: *which parts of the NIST CSF 2.0 do our exercises actually cover?*

You tag each defensive challenge (log analysis, threat hunting, incident response, and so on) with NIST CSF 2.0 subcategories (for example `DE.CM-01` or `RS.AN-07`). The app shows the coverage as a MITRE ATT&CK-style matrix and builds shareable reports from it.

This is a **community open-source project**. It is **not a commercial product**: it is free to use, study, modify and share under the [MIT License](LICENSE).

## Features

- **NIST CSF 2.0 Operational Matrix**: all six functions (GOVERN, IDENTIFY, PROTECT, DETECT, RESPOND, RECOVER) with their categories and subcategories in an interactive, color-coded grid. Each cell shows how many challenges are mapped to it.
- **Challenge tagging**: tag or untag challenges with NIST CSF subcategories in a tag editor. Tags are saved to the backend (`PUT /nist-data/challenge/:id/link`).
- **MITRE-style Tag Report**: pick a challenge and click subcategory cells to tag it, with a per-function view of coverage.
- **Challenge Library**: browse challenges by type, with icons, scores and a coverage counter. Selected challenges are plotted on the matrix.
- **DOCX export**: generate a Word document of the selected subcategories, or a tag report that lists every tagged challenge grouped by NIST function.
- **JSON / CSV layer import and export**: save and reload matrix selections and mappings.
- **Pentest Report Builder**: a form-based security assessment report (findings, severity, team, evidence and references). It is auto-saved as a local draft, can be saved to the server, and exports to PDF with Thai font (Sarabun) support.
- **Authentication**: JWT login against a Strapi backend (`/api/auth/local`).
- **Neon "cyber" theme** with the Rajdhani and Share Tech Mono fonts.

## Tech stack

| Layer    | Technology |
|----------|------------|
| Frontend | React 19, TypeScript, Vite |
| Export   | [`docx`](https://github.com/dolanmiu/docx), [`@react-pdf/renderer`](https://react-pdf.org/), `file-saver` |
| Backend (optional) | [Strapi 5](https://strapi.io/) with the modules in [`api-stage/`](api-stage/) |

## Getting started

### Prerequisites

- **Node.js** 20 or later (tested with Node 22)
- **Yarn** 1.22 (declared in `packageManager`) or npm
- A **Strapi 5** backend for login, challenges and saving tags. See [Backend setup](#backend-setup).

### Install

```bash
git clone https://github.com/KHIWQQ/NIST.git
cd NIST
yarn install        # or: npm install
```

### Configure

Create a `.env.local` file in the project root and point it at your Strapi server:

```bash
# .env.local
VITE_API_BASE_URL=http://localhost:1337
```

The Vite dev server proxies every `/api/*` request to this URL (see [`vite.config.ts`](vite.config.ts)).

### Run (development)

```bash
yarn dev            # http://localhost:5173
```

### Build and preview (production)

```bash
yarn build          # type-check + bundle into dist/
yarn preview        # serve the production build locally
```

### Lint

```bash
yarn lint
```

## Usage

1. **Sign in** with a Strapi user account.
2. **NIST CSF Matrix**: click a subcategory to see or manage the challenges mapped to it.
3. **Tag Report**: select a challenge, then click subcategory cells to add or remove NIST tags. Changes are saved to the backend.
4. **Challenge Library**: browse challenges and select some to highlight them on the matrix.
5. **Export DOCX**: download a Word report of the current selection or tag coverage.
6. **Pentest Report**: fill in the form, save it to the server, or export it as a PDF.

## Backend setup

The [`api-stage/`](api-stage/) folder holds ready-to-copy **Strapi 5** API modules:

| Module | Purpose |
|--------|---------|
| `api-stage/nist-data/` | NIST CSF 2.0 content type, the `/nist-data/matrix` endpoint and the link/unlink endpoints |
| `api-stage/seed/nist.csf2.json` | Seed data for NIST CSF 2.0 functions, categories and subcategories |
| `api-stage/patches/` | Patch notes for adding the challenge relation and seeding to an existing Strapi project |
| `api-stage/pentest-report/` | Collection for storing pentest reports |

See [`api-stage/README.md`](api-stage/README.md) and [`api-stage/pentest-report/README.md`](api-stage/pentest-report/README.md) for install steps. Remember to enable the route permissions under **Settings → Users & Permissions → Roles** in the Strapi admin.

## Project structure

```
.
├── api-stage/                 # Strapi 5 backend modules (copy into your Strapi project)
│   ├── seed/                  #   NIST CSF 2.0 seed JSON
│   ├── nist-data/             #   NIST matrix + tag link/unlink API
│   ├── patches/               #   patch notes for existing Strapi files
│   └── pentest-report/        #   pentest report storage API
├── public/
│   └── fonts/                 # Sarabun (Thai) fonts for PDF export
├── scripts/
│   └── render-pdf-sample.mjs  # renders a sample pentest PDF using mock data
├── src/
│   ├── components/
│   │   ├── NISTMatrix/        # matrix, tag editor, tag report, library, DOCX export
│   │   ├── PentestReport/     # report form + PDF renderer
│   │   └── LoginScreen.tsx
│   ├── services/              # auth, NIST challenge and pentest report API clients
│   ├── App.tsx
│   └── main.tsx
├── vite.config.ts
└── package.json
```

## Contributing

Contributions are welcome, including bug reports, feature ideas, docs and code.

1. **Fork** the repository and create a branch: `git checkout -b feat/my-feature`.
2. Make your changes and keep them focused.
3. Run `yarn lint` and `yarn build`; both must pass.
4. Use [Conventional Commits](https://www.conventionalcommits.org/) for messages (e.g. `feat(nist): …`, `fix(report): …`).
5. Open a **Pull Request** that describes what changed and why. Add screenshots for UI changes.

Guidelines:

- **Never commit secrets** (API keys, tokens, `.env` files) or **real assessment data** (customer names, IPs, findings). Use mock or example data only.
- Keep NIST CSF identifiers in line with the official [NIST CSF 2.0](https://www.nist.gov/cyberframework) naming.
- Report security issues privately to the maintainer instead of opening a public issue.

## Disclaimer

This tool is meant for **defensive security, education and authorized assessments only**. Every sample data set in this repository is fictional. The authors are not responsible for misuse.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Nattaphat Nonthawong.

NIST CSF is a framework published by the U.S. National Institute of Standards and Technology. This project is not affiliated with or endorsed by NIST or MITRE.
