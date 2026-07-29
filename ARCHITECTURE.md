# Architecture

## Overview

WhatsApp AI Agent is a full-stack SaaS platform that enables businesses to deploy AI-powered WhatsApp assistants.

The project consists of:

- React + TypeScript frontend
- FastAPI backend
- PostgreSQL database
- OpenAI integration
- Stripe payment support
- Progressive Web App (PWA)

---

# High-Level Architecture

```
                ┌────────────────────┐
                │    Browser / PWA   │
                └─────────┬──────────┘
                          │
                          ▼
                 React + Vite Frontend
                          │
                REST API / JSON
                          │
                          ▼
                 FastAPI Backend
          ┌───────────┼────────────┐
          │           │            │
          ▼           ▼            ▼
     PostgreSQL     OpenAI      Stripe
       Database       API        Payments
```

---

# Project Structure

```
WhatsApp-AI-Agent/

app/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── main.py
│   ├── routers/
│   ├── services/
│   ├── models/
│   ├── database/
│   └── requirements.txt

docs/

public/

README.md
INSTALL.md
LICENSE
```

---

# Frontend Stack

- React
- TypeScript
- Vite
- Tailwind CSS
- React Router
- PWA Manifest

---

# Backend Stack

- FastAPI
- SQLAlchemy
- PostgreSQL
- JWT Authentication
- OpenAI SDK
- Stripe SDK

---

# Database

Main tables include:

- users
- agents
- conversations
- messages
- credits
- credit_transactions

---

# API

RESTful API

Examples:

POST /api/chat/respond

GET /api/credits

POST /api/auth/login

POST /api/auth/register

---

# Authentication

JWT Bearer Authentication

Secure password hashing

Role-based access

---

# AI Integration

The backend communicates with the OpenAI API to:

- generate replies
- summarize conversations
- answer FAQs
- use company-specific instructions

---

# Payments

Stripe integration supports:

- subscriptions
- credit purchases
- webhook processing

---

# Deployment

Supported platforms:

- Docker

- Railway

- Render

- VPS

- AWS

---

# PWA

The frontend includes:

- manifest.webmanifest

- favicon

- offline install support

- mobile icon support

---

# Documentation

Additional documentation is available inside:

docs/

- api.md

- deployment.md

- faq.md

- changelog.md

---

# License

MIT License

---

Last Updated

July 2026