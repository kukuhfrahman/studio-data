# Experiment 01 — Metabase + Slack Integration

## Problem Statement

Can I set up a self-hosted BI tool that automatically pushes reports and alerts to Slack — without writing custom code?

## Stack

- **Metabase** — self-hosted BI (dashboards, questions, alerts)
- **PostgreSQL 16** — persistent data store (also used as Metabase's application DB)
- **Docker Compose** — runs the whole stack locally
- **Slack** — destination for scheduled reports and threshold alerts

## Setup

### 1. Start the stack

```bash
docker compose up -d
```

First startup takes ~2 minutes while Metabase initializes. Check progress:

```bash
docker logs -f metabase_app
```

Metabase is ready when you see `Metabase Initialization COMPLETE`.

### 2. Open Metabase

Go to http://localhost:3000 and complete the setup wizard.

When asked to connect a database, point it to:
- **Host**: `postgres`
- **Port**: `5432`
- **Database**: `metabase_data`
- **User**: `metabase`
- **Password**: `metabase`

### 3. Connect Slack

1. Go to https://api.slack.com/apps → **Create New App** → From scratch
2. Add OAuth scopes under **Bot Token Scopes**: `chat:write`, `files:write`, `channels:read`
3. Install the app to your workspace → copy the **Bot User OAuth Token**
4. In Metabase → **Admin → Integrations → Slack** → paste the token
5. Invite the bot to the target channel: `/invite @your-bot-name`

### 4. Load sample data

In the Metabase setup wizard, when asked about data, you can skip connecting an external DB and use the **built-in Sample Dataset** instead. It includes pre-built tables (Orders, People, Products, Reviews) that are good enough to explore dashboards, questions, and Slack alerts.

## Usage

**Scheduled report** → Open any Question or Dashboard → click the clock icon → set schedule + Slack channel.

**Alert** → Open a Question → click the bell icon → set threshold condition + Slack channel.

## Stop / Teardown

```bash
# Stop containers (data is preserved)
docker compose down

# Stop and delete all data
docker compose down -v
```

## Learnings

_To be filled in as the experiment progresses._
