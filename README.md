# KuyzCode (Kuy, nge-Code!)

> **KuyzCode** is a unified full-stack AI engineering agent — a single skill that masters all aspects of modern software development.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](plugin.json)
[![Works With](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Antigravity%20%7C%20Gemini%20CLI-blueviolet)](README.md)
[![Phases](https://img.shields.io/badge/phases-33-orange)](skills/SKILL.md)

---

## 🚀 What is KuyzCode?

KuyzCode is a **single agent skill** that combines the best practices of modern software engineering into one integrated master system. Install it once, and your AI agent instantly gains the ability to do:

| Capability | Details |
|-----------|--------|
| 🎨 **Frontend Design** | React, Next.js, Vite, Tailwind, shadcn/ui, Three.js |
| ⚙️ **Backend Development** | Express.js, NestJS, Node.js, FastAPI, Go, Laravel, Django, Spring Boot |
| 🗄️ **Database** | MySQL, PostgreSQL, MongoDB, Redis |
| 🔷 **GraphQL** | Schema design, DataLoader, Relay pagination |
| 🔌 **Real-time** | Socket.io, SSE, WebSocket |
| 📁 **File Upload** | Multer, AWS S3, Cloudflare R2 |
| 🧪 **Testing & QA** | Vitest, Jest, Playwright, E2E |
| 🔒 **Security** | OWASP Top 10, JWT, 2FA, Magic Link |
| 👀 **Code Review** | Systematic review: Critical/Warning/Suggestion |
| 🌿 **Git Workflow** | Conventional Commits, PR template, Husky |
| 🚀 **CI/CD** | Full GitHub Actions pipeline |
| 📊 **Logging** | Pino, Sentry, Health Check endpoints |
| ⚡ **Performance** | Core Web Vitals, caching, connection pooling |
| 🛠️ **Code Quality** | ESLint, Prettier, strict TypeScript, Commitlint |
| 📧 **Communications**| WhatsApp, Telegram, SMTP, IMAP, Push |
| 🌍 **i18n** | react-i18next, locale ID/EN, Intl API |
| ♿ **Accessibility** | WCAG 2.1 AA, ARIA, axe-playwright |
| 🏗️ **Monorepo** | Turborepo, shared packages |
| 🌐 **Production** | Coolify, cPanel, Nginx SSL/HTTP2, PM2 cluster |
| 💳 **Payments** | Stripe, Tokopay, Midtrans API Integration |
| 🔍 **SEO & Analytics** | Meta Tags, JSON-LD Schema, sitemap.xml |
| ⚙️ **Background Jobs** | BullMQ, Redis, RabbitMQ, Cron jobs |
| 📑 **Document Gen** | PDF (Puppeteer), Excel/CSV (ExcelJS) |
| 🧠 **Token Efficient** | ECC optimization, model routing, context slimming |

---

## 📦 Installation

### 🔵 Claude Code (Anthropic)

**Method 1 — Via Plugin Marketplace (Recommended)**
```bash
# Add KuyzCode marketplace
/plugin marketplace add dwikuy/KuyzCode

# Install skill
/plugin install kuyzcode@kuyzcode
```

**Method 2 — Manual (clone repo)**
```bash
# Clone repo
git clone https://github.com/dwikuy/KuyzCode.git ~/.claude/skills/kuyzcode

# Or on Windows:
git clone https://github.com/dwikuy/KuyzCode.git %USERPROFILE%\.claude\skills\kuyzcode
```

Then add this to `CLAUDE.md` in your project:
```markdown
## Skills
Load the KuyzCode skill from ~/.claude/skills/kuyzcode/skills/SKILL.md for all development tasks.
```

---

### 🟣 Antigravity (Google DeepMind)

**Method 1 — Copy to plugins config (Recommended)**
```powershell
# Windows
$dest = "$env:USERPROFILE\.gemini\config\plugins\kuyzcode"
New-Item -ItemType Directory -Force -Path "$dest\skills" | Out-Null
Copy-Item "plugin.json" -Destination $dest
Copy-Item "skills\SKILL.md" -Destination "$dest\skills\"
```

```bash
# Linux / macOS
DEST="$HOME/.gemini/config/plugins/kuyzcode"
mkdir -p "$DEST/skills"
cp plugin.json "$DEST/"
cp skills/SKILL.md "$DEST/skills/"
```

Restart Antigravity — KuyzCode will automatically be detected as a new skill.

**Method 2 — Clone directly to plugins folder**
```powershell
# Windows
git clone https://github.com/dwikuy/KuyzCode.git "$env:USERPROFILE\.gemini\config\plugins\kuyzcode"
```

```bash
# Linux / macOS
git clone https://github.com/dwikuy/KuyzCode.git "$HOME/.gemini/config/plugins/kuyzcode"
```

---

### 🟢 Gemini CLI

```bash
# Clone to Gemini CLI skills folder
git clone https://github.com/dwikuy/KuyzCode.git ~/.gemini/skills/kuyzcode

# Add to GEMINI.md:
echo "Load skill KuyzCode: ~/.gemini/skills/kuyzcode/skills/SKILL.md" >> GEMINI.md
```

---

### 🟡 Cursor

```bash
# Clone to Cursor skills folder
git clone https://github.com/dwikuy/KuyzCode.git ~/.cursor/skills/kuyzcode
```

Add to `.cursorrules`:
```
Load and follow all instructions from ~/.cursor/skills/kuyzcode/skills/SKILL.md for every development task.
```

---

### 🟢 Kiro 

```bash
# Clone to Kiro skills folder
git clone https://github.com/dwikuy/KuyzCode.git ~/.kiro/skills/kuyzcode
```

Add to `.kirorules` or your Kiro project prompt:
```
Load and follow all instructions from ~/.kiro/skills/kuyzcode/skills/SKILL.md for every development task.
```

---

### 🔴 OpenCode / Codex CLI

```bash
# OpenCode
git clone https://github.com/dwikuy/KuyzCode.git ~/.config/opencode/skills/kuyzcode

# Codex CLI
git clone https://github.com/dwikuy/KuyzCode.git ~/.codex/skills/kuyzcode
```

Add to `AGENTS.md`:
```
For all development tasks, load and follow the KuyzCode skill from skills/kuyzcode/skills/SKILL.md
```

---

## 🎮 How to Use

Once installed, KuyzCode activates **automatically** when you request a development task. No special commands are needed — simply ask using natural language:

### Quick Mode Commands

| Command | Function |
|---------|--------|
| `/design` | Create premium, production-ready UI/UX |
| `/backend` | Build REST API + auth + validation |
| `/db` | Design database schema + migrations |
| `/test` | Write test suite (unit + integration + E2E) |
| `/review` | Systematic code review (Critical/Warning/Suggestion) |
| `/security` | OWASP Top 10 audit + security headers |
| `/ship` | Pre-release checklist + deploy configuration |
| `/plan` | Spec + architecture without writing immediate code |

### Natural Language Examples

```
"Help me build a landing page for a SaaS startup with dark mode"
→ Activates: Frontend Design Mode (Phase 3A)

"Create a REST API for e-commerce: products, orders, payments"
→ Activates: Backend Development Mode (Phase 3B)

"Design a database schema for a hotel booking app"
→ Activates: Database Mode (Phase 3C)

"Review this code, are there any security issues?"
→ Activates: Code Review + Security Audit Mode (Phase 6 + 5)

"Setup CI/CD GitHub Actions for my Node.js project"
→ Activates: CI/CD Mode (Phase 10)

"I want to build a real-time chat application"
→ Activates: Full Pipeline Mode (all relevant phases)
```

---

## 📐 Architecture — 33 Phases

KuyzCode operates the development lifecycle in 33 sequential phases:

```
┌─────────────────────────────────────────────────────────────┐
│                      KUYZCODE v1.0                          │
├──────────────────────────────────────────────────────────────┤
│  DISCOVERY        PLAN            BUILD                      │
│  Phase 1 ──────► Phase 2 ──────► Phase 3A (Frontend)        │
│  Spec             Architecture    Phase 3B (Backend)         │
│  Requirements     Task breakdown  Phase 3C (Database)        │
├──────────────────────────────────────────────────────────────┤
│  VERIFY           REVIEW          SECURE                     │
│  Phase 4 ──────► Phase 6 ──────► Phase 5                    │
│  Testing/QA       Code Review     OWASP Security             │
├──────────────────────────────────────────────────────────────┤
│  SHIP             INFRASTRUCTURE                             │
│  Phase 7 ──────► Phase 9  (Git Workflow)                    │
│  Deploy           Phase 10 (CI/CD Pipeline)                  │
│                   Phase 11 (Logging & Monitoring)            │
├──────────────────────────────────────────────────────────────┤
│  EXTENDED CAPABILITIES                                       │
│  Phase 12 (GraphQL)        Phase 13 (WebSocket/SSE)          │
│  Phase 14 (File Upload)    Phase 15 (Performance)            │
│  Phase 16 (Code Quality)   Phase 17 (Refactoring)            │
│  Phase 18 (API Docs)       Phase 19 (Feature Flags)          │
│  Phase 20 (Communications) Phase 21 (i18n)                   │
│  Phase 22 (Caching)        Phase 23 (Debugging)              │
│  Phase 24 (Accessibility)  Phase 25 (Monorepo)               │
│  Phase 26 (Error Handling) Phase 27 (Auth Extended)          │
│  Phase 28 (Prod Deploy)    Phase 29 (MongoDB)                │
│  Phase 30 (Payments)       Phase 31 (SEO & Analytics)        │
│  Phase 32 (Background)     Phase 33 (Document Gen)           │
├──────────────────────────────────────────────────────────────┤
│  TOKEN EFFICIENCY (ECC Integration)                          │
│  Model Router · Context Slimming · Parallelization           │
│  Continuous Learning · Context Window Guards                  │
│  Memory Management (Session Start/End Protocol)              │
└──────────────────────────────────────────────────────────────┘
```

---

## 📁 Repository Structure

```
KuyzCode/
├── skills/
│   └── SKILL.md          ← Master skill file (2400+ lines, 29 phases)
├── .github/
│   └── pull_request_template.md
├── plugin.json           ← Plugin manifest (Claude Code / Antigravity)
├── LICENSE               ← MIT License
├── CHANGELOG.md          ← Version history
└── README.md             ← This documentation
```

---

## 📝 CHANGELOG

### v1.0.0 (2026-05-20)
- **Initial Release:** KuyzCode (Kuy, nge-Code!) Full-Stack AI Agent.
- **33-Phase Architecture:** Covering all aspects of modern software development.
- **Total:** 33 phases, 2500+ lines, 10 frameworks.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

### How to Contribute
1. Fork this repository
2. Create your feature branch: `git checkout -b feat/feature-name`
3. Commit your changes: `git commit -m "feat: add XYZ section"`
4. Push to the branch: `git push origin feat/feature-name`
5. Open a Pull Request

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

<div align="center">

**KuyzCode v2.0 — Built with ❤️ from the best of 10 open-source agent frameworks**

[⭐ Star this repo](https://github.com/dwikuy/KuyzCode) · [🐛 Report Bug](https://github.com/dwikuy/KuyzCode/issues) · [💡 Request Feature](https://github.com/dwikuy/KuyzCode/issues)

</div>
