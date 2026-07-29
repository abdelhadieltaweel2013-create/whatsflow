# WhatsFlow AI Installation Guide

## Introduction

Thank you for purchasing **WhatsFlow AI**.

This guide explains how to install and configure the application for
development or production.

------------------------------------------------------------------------

# System Requirements

## Backend

-   Python 3.11+
-   PostgreSQL 15+
-   Redis 7+
-   Docker (Optional)

## Frontend

-   Node.js 20+
-   npm or pnpm

------------------------------------------------------------------------

# Project Structure

``` text
backend/
frontend/
Documentation/
demo/
branding/
docker/
```

------------------------------------------------------------------------

# Step 1 --- Extract the Package

Extract the ZIP package into your preferred directory.

------------------------------------------------------------------------

# Step 2 --- Configure Environment Variables

Copy the example environment file.

``` bash
cp .env.example .env
```

Update:

-   DATABASE_URL
-   SECRET_KEY
-   OPENAI_API_KEY
-   STRIPE_SECRET_KEY
-   REDIS_URL

------------------------------------------------------------------------

# Step 3 --- Backend Installation

``` bash
cd backend

python -m venv .venv
```

Activate the virtual environment.

Windows:

``` bash
.venv\Scripts\activate
```

Linux/macOS:

``` bash
source .venv/bin/activate
```

Install dependencies:

``` bash
pip install -r requirements.txt
```

Run database migrations:

``` bash
alembic upgrade head
```

Start the API:

``` bash
uvicorn main:app --reload
```

------------------------------------------------------------------------

# Step 4 --- Frontend Installation

``` bash
cd frontend

npm install
```

Run the development server:

``` bash
npm run dev
```

------------------------------------------------------------------------

# Step 5 --- Docker Installation

``` bash
docker compose up --build -d
```

------------------------------------------------------------------------

# Stripe Configuration

Configure:

-   STRIPE_SECRET_KEY
-   STRIPE_WEBHOOK_SECRET

------------------------------------------------------------------------

# OpenAI Configuration

Set:

``` text
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
```

------------------------------------------------------------------------

# Production Deployment

Recommended stack:

-   Nginx
-   Docker
-   PostgreSQL
-   Redis
-   HTTPS (SSL)

------------------------------------------------------------------------

# Troubleshooting

## Database Connection

Verify DATABASE_URL.

## Frontend Cannot Reach API

Verify VITE_API_URL and CORS settings.

## Redis Error

Ensure Redis service is running.

------------------------------------------------------------------------

# Support

Refer to:

``` text
Documentation/support.html
```

or contact the author through the marketplace support system.
