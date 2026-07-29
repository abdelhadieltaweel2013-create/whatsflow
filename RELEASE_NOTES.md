# RELEASE NOTES — WhatsFlow AI v1.0.0

**Release Date:** 2025
**Type:** Initial Public Release
**Compatibility:** Python 3.11+, Node.js 18+, PostgreSQL 15+, Docker 24+

---

## Overview

WhatsFlow AI v1.0.0 is the inaugural public release of the platform. This release delivers a complete, production-ready SaaS solution for deploying AI-powered WhatsApp automation. Everything from the multi-tenant account system and credit-based billing to the OpenAI-backed conversation engine has been built, tested, and documented for commercial deployment.

---

## What's New in v1.0.0

### 🔒 Authentication System
A secure, stateless JWT authentication system with RS256-signed access tokens and httpOnly refresh tokens. Token rotation ensures that stolen refresh tokens are invalidated immediately on the next legitimate use. bcrypt password hashing with a configurable work factor is used throughout.

### 🤖 AI WhatsApp Agent
The core of the platform: an OpenAI-powered conversational agent connected to the WhatsApp Business Cloud API. The agent maintains full conversation context, follows a configurable system prompt and persona, draws on an uploaded knowledge base, and automatically escalates to a human when its confidence score falls below a configured threshold.

### 📊 Analytics Dashboard
A React-based dashboard displaying real-time metrics: active conversations, messages processed today, AI response rate, credits consumed, and revenue generated. All metrics are computed live from the PostgreSQL database via efficient indexed queries.

### 💬 Conversation Inbox
A full-featured conversation inbox with search, read/unread state, AI vs. human response labeling, and a paginated conversation list. The chat detail view shows the full message thread with timestamps and delivery status.

### 📇 Contact CRM
Contacts are automatically created and enriched from WhatsApp interactions. The CRM view provides a paginated contact list with tags, notes, conversation history linking, and CSV export.

### 💳 Credit & Billing System
A usage-based credit system that meters every AI API call and deducts the appropriate amount from the account balance. Stripe Checkout and the Stripe Customer Portal handle all payment flows. Webhooks cover the full Stripe event lifecycle.

### 👥 Multi-Tenant & Role-Based Access
Each registered account is fully isolated. Within an account, three roles are supported: Admin (full access), Manager (conversations and contacts), and Agent (conversations only). Team invitations are handled via email with time-limited invite tokens.

### 🐳 Docker Deployment
A production-grade Docker Compose configuration brings up the entire stack — PostgreSQL, FastAPI backend, React frontend served by Nginx, and an Nginx reverse proxy — with a single command.

---

## Improvements Over Pre-Release

- Async I/O implemented throughout the backend for significantly higher throughput under load.
- Alembic migration history started from a clean baseline; all schema changes are version-controlled.
- Vite frontend build produces code-split bundles with tree-shaking enabled.
- All sensitive configuration values moved to environment variables with a fully documented `.env.example`.

---

## Known Issues

| # | Issue | Workaround | Target Fix |
|---|---|---|---|
| 1 | WhatsApp message status webhooks may arrive out of order under high load | No user impact; statuses are idempotent | v1.0.1 |
| 2 | CSV export for contacts exceeding 10,000 rows may time out on low-memory servers | Use the API endpoint with pagination for large exports | v1.0.1 |
| 3 | Stripe Customer Portal locale does not auto-detect from browser | Set the locale in `.env` (`STRIPE_PORTAL_LOCALE`) | v1.0.1 |

---

## Security Notes

- All database queries use SQLAlchemy's parameterized ORM — no raw SQL string interpolation.
- CORS is configured to whitelist only the configured frontend origin.
- The Meta webhook signature is verified on every incoming request using HMAC-SHA256.
- All secrets are loaded from environment variables at runtime; none are hardcoded or committed.

---

## Upgrade Notes

This is the initial release. No upgrade path is required.

For future upgrades from v1.0.0, refer to `Documentation/updating.html` in your package.

---

## Future Plans

The following features are planned for upcoming releases:

**v1.1.0**
- WhatsApp template message (HSM) builder for broadcast campaigns
- AI-powered lead scoring and qualification flow
- Webhook outbound builder (Zapier / Make.com compatible)

**v1.2.0**
- Native CRM integrations: HubSpot, Pipedrive, Salesforce
- Voice message transcription via Whisper API
- Multi-language AI persona support

**v2.0.0**
- Multi-channel support (Instagram DM, Telegram)
- Mobile companion app
- Advanced AI training interface with fine-tuning support

---

## Credits & Acknowledgements

WhatsFlow AI is built on exceptional open-source foundations:

- [FastAPI](https://fastapi.tiangolo.com/) — Sebastián Ramírez and contributors
- [React](https://react.dev/) — Meta and the React community
- [Vite](https://vitejs.dev/) — Evan You and contributors
- [SQLAlchemy](https://www.sqlalchemy.org/) — Mike Bayer and contributors
- [Alembic](https://alembic.sqlalchemy.org/) — Mike Bayer and contributors
- [Stripe Python SDK](https://github.com/stripe/stripe-python) — Stripe
- [OpenAI Python SDK](https://github.com/openai/openai-python) — OpenAI

---

*Thank you for purchasing WhatsFlow AI. We are committed to building the best WhatsApp AI automation platform on the market.*
