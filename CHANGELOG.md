# CHANGELOG

All notable changes to **WhatsFlow AI** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] — Initial Release

### Added

#### Authentication
- JWT-based authentication with RS256-signed access tokens (15-minute expiry)
- Long-lived refresh tokens stored in httpOnly cookies
- Automatic token rotation on every refresh
- bcrypt password hashing with configurable salt rounds
- Login, registration, forgot-password, and reset-password endpoints
- Rate limiting on all authentication endpoints (per IP and per user)

#### Dashboard
- Overview dashboard with real-time statistics: active conversations, messages today, credits remaining, revenue
- Filterable conversation inbox with read/unread status and AI vs. human response labels
- Chat detail panel with full thread view, delivery status, and message timestamps
- Contact CRM with paginated list, tags, notes, conversation history, and CSV export
- Credits management: usage history, balance top-up, and auto-recharge configuration
- Billing page with Stripe subscription plan comparison and invoice history
- Settings panel: WhatsApp Business number, OpenAI keys, AI persona, webhooks, notifications
- Team management: invite members, assign roles (Admin / Manager / Agent), activity log
- Audit log with action timestamps and IP address tracking

#### AI Agent
- OpenAI GPT integration supporting GPT-3.5 Turbo, GPT-4 Turbo, and GPT-4o
- Custom AI persona: configurable name, personality, tone, and system instructions
- Knowledge base: upload documents and FAQs as AI context
- Smart human escalation when AI confidence falls below threshold
- Full conversation memory across the entire thread
- Token usage tracking metered to credit balance
- System prompt editor accessible from the dashboard

#### Messaging
- WhatsApp Business Cloud API (Meta) integration
- Incoming message webhook handler with signature verification
- Outgoing message sender with delivery status tracking
- Support for text, image, document, and audio message types
- Typing indicator and read receipt handling

#### Stripe Billing
- Subscription plan management with monthly/annual billing cycles
- Stripe Checkout for PCI-compliant payment collection
- Stripe Customer Portal for self-service billing management
- Webhook handler for: `payment_intent.succeeded`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_failed`
- Credit top-up via one-time Stripe payments
- Automatic invoice email delivery via Stripe

#### Security
- Per-IP and per-user rate limiting on all API endpoints
- CORS configuration with strict origin whitelisting
- Parameterized queries throughout (SQLAlchemy ORM)
- HTTPS enforcement via Nginx redirect rules
- Environment-variable-based secret management (no hardcoded values)
- OWASP Top 10 mitigations applied

#### Performance
- FastAPI with full async/await throughout the backend
- SQLAlchemy async engine with connection pooling
- Async OpenAI client with streaming response support
- React + Vite with code splitting and lazy-loaded routes
- In-memory response caching for frequently accessed data

#### Infrastructure
- Docker image for backend (multi-stage build, non-root user)
- Docker image for frontend (Nginx-served static build)
- Docker Compose configuration with PostgreSQL, backend, frontend, and Nginx services
- Alembic database migrations with full up/down support
- Management CLI for creating superusers and running maintenance tasks
- GitHub Actions CI workflow (lint, test, build)
- Health check endpoint at `GET /health`

#### Documentation
- Full HTML documentation site (installation, configuration, API reference, FAQ)
- `.env.example` with descriptions of every environment variable
- Postman collection for all REST API endpoints
- README with quick-start instructions

### Fixed
- N/A (initial release)

### Security
- N/A (initial release)

---

*Future versions will be listed above this line.*

---

## Versioning Policy

| Version Component | Meaning |
|---|---|
| **Major** (X.0.0) | Breaking changes or major feature rewrites |
| **Minor** (1.X.0) | New features, backward compatible |
| **Patch** (1.0.X) | Bug fixes and security patches |

Patch releases are provided free of charge to all license holders.
Minor and major updates are available through CodeCanyon item updates.
