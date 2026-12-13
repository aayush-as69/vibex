<div align="center">

# VibeX Shield

### Pause before you click, pay, share, or run.

A defensive cyber-safety workspace for inspecting suspicious links, scam messages, and risky code — with explainable, deterministic risk analysis.

[![CI](https://github.com/aayush-as69/vibex/actions/workflows/ci.yml/badge.svg)](https://github.com/aayush-as69/vibex/actions/workflows/ci.yml)
[![Package](https://github.com/aayush-as69/vibex/actions/workflows/package.yml/badge.svg)](https://github.com/aayush-as69/vibex/actions/workflows/package.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-5FA04E?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Track](https://img.shields.io/badge/Track-3%20Cyber%20Safety-0b7b9e)](#acknowledgements)

[Overview](#overview) · [Features](#features) · [How it works](#how-it-works) · [Quick start](#quick-start) · [Documentation](#documentation)

</div>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Automatic Protection](#automatic-protection)
- [How It Works](#how-it-works)
- [Risk Model](#risk-model)
- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Commands](#commands)
- [API](#api)
- [Browser Link Guard](#browser-link-guard)
- [Testing & CI](#testing--ci)
- [Deployment](#deployment)
- [Repository Structure](#repository-structure)
- [Documentation](#documentation)
- [Security & Privacy](#security--privacy)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

## Overview

People regularly receive links, messages, payment requests, OTP prompts, and code snippets that can look legitimate at first glance.

VibeX Shield is designed around the few seconds between **receiving something suspicious** and **acting on it**. It gives users one place to inspect content, understand the signals behind the assessment, and choose a safer next step.

> **Inspect → Understand → Decide**

The project is intentionally defensive: it does not execute submitted code, does not fetch submitted URLs server-side, and does not depend on an external AI model for its core risk assessment.

The web app has two pages: a landing page at `/` and the **Shield workspace** at `/shield`, where the analysis happens.

## Features

### 🔗 Link Scanner

Inspect suspicious URLs and surface signals such as:

- Insecure HTTP usage
- Common URL shorteners
- Suspicious domains and TLD patterns
- URL obfuscation such as @ and punycode
- Local or private destinations
- Credential, payment, and lure language
- Other high-risk URL patterns

### 💬 Scam Message Check

Analyze SMS, chat, or email-style messages for:

- Urgency and pressure tactics
- OTP, PIN, CVV, and banking references
- Payment and financial-action requests
- Reward, lottery, and cashback lures
- Impersonation language
- Account-pressure and verification scams
- UPI collect/PIN-to-receive wording and related debit risk
- Embedded links

### 🛡️ Code Guard

Review pasted code defensively and identify:

- Hard-coded credentials and secrets
- Dangerous execution patterns
- Insecure HTTP requests
- Disabled TLS verification
- Risky browser credential access

### 📊 Explainable Risk

Every analysis produces:

- A **0–100 risk score**
- **Low / Medium / High** severity
- Individual findings behind the score
- Practical next-step recommendations
- Deterministic, repeatable results
- Bounded input validation (5,000 characters)

### 🧰 Workspace tools

- Safe demo examples for each mode
- Import of supported text files (`.txt`, `.md`, `.csv`, `.json`, `.js`, `.py`, `.eml` and similar), read locally in the browser and not uploaded as a file
- Copy the analysis summary, read it aloud, or download a text report that leaves out the submitted content
- In-session history that can restore earlier analyses, with a **Clear** button
- A factory sensor status panel that shows whether the local sensor agent is connected and lists recent alerts

## Automatic Protection

VibeX Shield also includes three deployable defensive components:

| Module | Purpose | Runtime |
|---|---|---|
| **Browser Link Guard** | Warns about suspicious links and interrupts high-risk clicks | Chrome / Edge extension |
| **Code Guard** | Scans source/config files for high-confidence hard-coded credentials | Local Node.js + GitHub Actions |
| **Factory Sensor Agent** | Checks authenticated sensor readings against configured limits and sudden-change rules | Local factory gateway / edge computer |

See the [Automatic Protection Guide](docs/AUTOMATIC_PROTECTION.md) for setup, commands, telemetry examples, and safety boundaries.

### Safety boundaries

- Browser Link Guard is heuristic and runs locally.
- The sensor agent reports anomalies; it does **not** stop machinery or operate a PLC.
- Voice-clone verification is not included; that requires a dedicated audio anti-spoof model and native call/audio integration.
- The message analyzer is advisory and should not be treated as a guarantee that a message is malicious or safe.

## How It Works

```mermaid
flowchart LR
    U[Browser] --> UI[Shield workspace<br/>/shield]
    UI --> API[POST /api/analyze]
    API --> V[Input validation]
    V --> E[Deterministic risk engine<br/>lib/risk-engine.js]
    E --> F[Findings + score + severity]
    F --> UI
    UI -. polls every 12 s .-> S[GET /api/sensors]
    S -. Bearer token .-> A[Local sensor agent<br/>127.0.0.1:4318]
```

The core pipeline is local-first:

1. The user submits a link, message, or code snippet.
2. The Next.js API route checks the body size and JSON shape.
3. The deterministic JavaScript risk engine validates the type and input, then evaluates known patterns.
4. Findings are generated from explicit rules.
5. Findings are converted into a risk score and severity.
6. The UI presents the evidence and recommended next steps.

### Why deterministic analysis?

The first safety layer is deliberately:

- **Fast** — no external model call is required.
- **Explainable** — every finding is tied to an explicit rule.
- **Predictable** — identical input produces the same assessment.
- **Safer by design** — submitted code is never executed and submitted URLs are not fetched server-side.

This architecture leaves room for future intelligence layers without making the core safety path dependent on an external model. See [Architecture](docs/ARCHITECTURE.md) for the full component map.

## Risk Model

| Severity | Score | Interpretation |
|---|---:|---|
| **Low** | 0–39 | No major high-confidence warning pattern detected. |
| **Medium** | 40–69 | One or more meaningful warning signals detected. |
| **High** | 70–100 | Multiple or high-impact risk signals detected. |

The score is an **advisory signal**, not proof that content is safe or malicious.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router) |
| UI | React 19, Lucide React icons, plain CSS (`app/globals.css`) |
| Language | JavaScript (ES modules) |
| Analysis | Deterministic JavaScript rules engine (`lib/risk-engine.js`) |
| API | Next.js Route Handlers (`app/api/*`) |
| Testing | Node.js built-in test runner (`node --test`) |
| Linting | ESLint 9 with `eslint-config-next` |
| Browser protection | Chrome / Edge Manifest V3 extension |
| Local protection | Node.js launcher (`bin/vibex.js`) + sensor agent (`sensor-agent/server.js`) |
| CI | GitHub Actions |

## Quick Start

### Requirements

- **Node.js 20+** (the version used in CI)
- npm
- Git

### 1. Clone and install

```bash
git clone https://github.com/aayush-as69/vibex.git
cd vibex
npm install
```

### 2. Optional: configure the Factory Sensor Agent

Copy the example environment file:

```bash
cp .env.example .env.local
```

Generate a private sensor token:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

Add the generated value to `.env.local` as `SENSOR_API_TOKEN`. Keep `.env.local` private and never commit secrets.

The dashboard and other protection modules work without the sensor token. Factory monitoring is optional.

### 3. Start the product

```bash
npm run shield -- up
```

Open **http://localhost:3000** for the landing page, or go straight to the workspace at **http://localhost:3000/shield**.

Press **Ctrl+C** to stop the services.

## Configuration

All variables are optional. The launcher (`npm run shield -- …`) reads `.env` and `.env.local`; variables already set in your shell take priority.

| Variable | Purpose | Default |
|---|---|---|
| `SENSOR_API_TOKEN` | Bearer token for the Factory Sensor Agent. Must be at least 24 characters; when it is shorter or empty, the launcher skips the agent and the dashboard shows the sensor as not configured. | empty |
| `SENSOR_HOST` | Address the sensor agent binds to | `127.0.0.1` |
| `SENSOR_PORT` | Port of the sensor agent (also used by `/api/sensors`) | `4318` |
| `NEXT_PUBLIC_SITE_URL` | Public site URL used as the metadata base (falls back to Vercel's URL variables, then `localhost:3000`) | — |

`.env.example` also lists `LLM_API_KEY` and `THREAT_INTEL_API_KEY` as commented placeholders for future releases; the current code does not read them.

## Commands

| Command | Purpose |
|---|---|
| `npm run shield -- up` | Start the dashboard and configured local sensor service |
| `npm run shield -- up --prod` | Start the production dashboard and configured sensor service |
| `npm run shield -- doctor` | Check the installed product |
| `npm run shield -- guard` | Run Code Guard |
| `npm run shield -- sensor` | Start only the Factory Sensor Agent |
| `npm run shield -- extension` | Show browser-extension installation steps |
| `npm run guard` | Run Code Guard directly |
| `npm run sensor:agent` | Start the sensor agent directly (does not read `.env.local`; set the variables in your shell) |
| `npm test` | Run the automated test suite |
| `npm run lint` | Run ESLint |
| `npm run build` | Create a production build |
| `npm run dev` | Start the Next.js development server only |
| `npm start` | Serve a production build only |

For the production dashboard, run `npm run build` before `npm run shield -- up --prod`.

## API

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/analyze` | Body `{ "type": "url" \| "message" \| "code", "input": "…" }`. Returns `{ ok: true, result }` with `score`, `level` (`LOW`, `MEDIUM` or `HIGH`), `findings`, `recommendations` and a `summary`. Input is limited to 5,000 characters; bodies over 30,000 bytes get `413`, invalid JSON or input gets `400`. |
| `GET` | `/api/health` | `{ ok: true, service: "vibex-shield", status: "operational" }` |
| `GET` | `/api/sensors` | Status and up to 8 recent alerts from the local sensor agent, or `online: false` with a reason (`not_configured` or `offline`) |

All API responses from `/api/analyze` and `/api/sensors` are sent with `Cache-Control: no-store`.

```bash
curl -s http://localhost:3000/api/analyze \
  -H 'Content-Type: application/json' \
  -d '{"type":"message","input":"Your account is blocked. Share the OTP now to avoid suspension."}'
```

The sensor agent's own endpoints (`/health`, `/telemetry`, `/alerts`) are documented in the [Automatic Protection Guide](docs/AUTOMATIC_PROTECTION.md#3-factory-sensor-agent).

## Browser Link Guard

Install the extension once:

```bash
npm run shield -- extension
```

Then:

1. Open `chrome://extensions/` or `edge://extensions/`.
2. Enable **Developer mode**.
3. Choose **Load unpacked**.
4. Select the repository's `browser-extension` directory.

The extension is included in the same repository and release package as the main dashboard.

## Testing & CI

Run the complete local checks before opening a pull request:

```bash
npm test          # tests/ for the risk engine, Code Guard and sensor rules
npm run guard     # scan the repository for hard-coded credentials
npm run lint
npm run build
```

GitHub Actions workflows (both on Node.js 20):

- **[CI](.github/workflows/ci.yml)** — on pushes and pull requests to `main`: `npm install`, `npm test`, `npm run guard`, `npm run lint`, `npm run build`.
- **[Package VibeX Shield](.github/workflows/package.yml)** — on pushes to `main`, `v*` tags and manual runs: runs the same checks plus `npm run shield -- doctor`, then uploads a source ZIP of the whole product as a build artifact. Version tags also publish a GitHub Release with the ZIP attached.

Security-sensitive behavior should be covered by tests, and documentation should be updated whenever product behavior or safety boundaries change.

## Deployment

- **Dashboard:** any Next.js host (`npm run build && npm start`). The [Product Guide](docs/PRODUCT_GUIDE.md#deploying-the-dashboard) describes Vercel; the repository has no `vercel.json`, so the host's default Next.js settings apply.
- **Sensor agent:** run it on a secured factory gateway or edge computer, not in serverless functions. A hosted dashboard shows the sensor as not configured or offline, because `/api/sensors` only talks to an agent on the same machine.
- **Browser extension:** load it unpacked in each managed browser.
- **Code Guard:** already part of the CI workflow.

## Repository Structure

```text
vibex/
├── app/
│   ├── api/
│   │   ├── analyze/         # Analysis API
│   │   ├── health/          # Health endpoint
│   │   └── sensors/         # Sensor-agent status and alert proxy
│   ├── shield/page.js       # Shield workspace (/shield)
│   ├── page.js              # Landing page (/)
│   ├── error.js             # Runtime error boundary
│   ├── globals.css          # Global application styling
│   └── layout.js            # Root layout and metadata
│
├── bin/
│   └── vibex.js             # Unified product launcher
├── browser-extension/       # Chrome / Edge Manifest V3 Link Guard
├── sensor-agent/
│   └── server.js            # Authenticated Factory Sensor Agent
│
├── lib/
│   ├── risk-engine.js       # Deterministic cyber-risk engine
│   └── sensor-guard.js      # Sensor limits and anomaly rules
├── scripts/
│   └── code-guard.js        # Credential/secret scanner
│
├── tests/
│   ├── code-guard.test.js
│   ├── risk-engine.test.js
│   └── sensor-guard.test.js
│
├── docs/
│   ├── ARCHITECTURE.md
│   ├── AUTOMATIC_PROTECTION.md
│   ├── BUILD_PLAN.md
│   ├── PRODUCT_GUIDE.md
│   └── SECURITY.md
│
├── .github/workflows/       # CI and package workflows
├── next.config.mjs          # Security headers
├── eslint.config.mjs
├── package.json
└── .env.example
```

## Documentation

| Topic | Documentation |
|---|---|
| Product setup and operation | [Product Guide](docs/PRODUCT_GUIDE.md) |
| System architecture | [Architecture](docs/ARCHITECTURE.md) |
| Browser + factory protection | [Automatic Protection](docs/AUTOMATIC_PROTECTION.md) |
| Security boundaries | [Security](docs/SECURITY.md) |
| Development and planning notes | [Build Plan](docs/BUILD_PLAN.md) |

The README provides the fast path. The `docs/` directory contains the deeper implementation and operational details.

## Security & Privacy

VibeX Shield is a defensive analysis tool. It is **not** a replacement for professional security tooling, malware analysis, threat intelligence, or incident response.

The current MVP intentionally:

- Does not execute submitted code.
- Does not make server-side requests to submitted URLs.
- Does not persist submitted analysis content.
- Applies bounded input validation.
- Uses explicit deterministic rules for its core analysis layer.
- Treats scores and recommendations as advisory.
- Keeps imported text-file processing in the browser.

### Current limitations

Before production use at larger scale, the project should consider:

- Rate limiting and abuse controls
- A Content Security Policy (basic security headers are already set in `next.config.mjs`)
- Stronger threat-intelligence integration
- Broader accessibility and end-to-end coverage
- Dependency monitoring
- Isolated URL reputation/fetching infrastructure if remote inspection is introduced
- Additional privacy-aware telemetry controls

## Contributing

1. Keep the project defensive and explainable.
2. Never execute user-submitted code as part of analysis.
3. Keep external integrations isolated from the core safety engine.
4. Add tests for security-sensitive behavior.
5. Update documentation when behavior changes.
6. Never commit API keys, credentials, tokens, or real user data.
7. Keep changes focused and easy to review.

## Acknowledgements

Built for **VibeX Codes — Track 3: Cyber Safety**.

VibeX Shield is designed as a practical, explainable safety layer for everyday users — helping them pause, inspect suspicious content, understand the warning signals, and make a safer decision.

---

<div align="center">

### VibeX Shield

**Inspect. Understand. Decide.**

</div>
