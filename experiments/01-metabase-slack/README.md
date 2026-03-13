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

## Results

| Feature | Works? | Notes |
|---------|--------|-------|
| Scheduled report to Slack | ✅ | Sends chart screenshots on a cron schedule |
| Threshold alert to Slack | ✅ | Fires when a metric crosses a set value |
| Dashboard pulse | ✅ | Multi-card summary sent as a Slack message |
| Custom bot formatting | ⚠️ | Limited — Metabase controls the message template |

## Learnings

_To be filled in as the experiment progresses._

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Metabase stuck on loading screen | Container still initializing | Wait ~2 min; watch logs with `docker logs -f metabase_app` |
| Slack token not accepted | Wrong scope or token type | Ensure you copied the **Bot** token, not the User token |
| Bot can't post to channel | Bot not invited | Run `/invite @your-bot-name` inside the channel |
| Charts not rendering in Slack | Chromium headless issue | Check Metabase logs; may need to increase Docker memory to ≥2 GB |
| Alerts never fire | Question result is 0 rows | Alerts only trigger on non-empty results by default |

## Limitations & Trade-offs

- **No custom message formatting** — Metabase owns the Slack message template; you can't inject custom text or thread replies without additional tooling.
- **Screenshot-only exports** — Scheduled reports send PNG screenshots, not raw data. Downstream consumers can't query the numbers.
- **Metabase OSS alert cadence** — Free tier only supports daily/weekly/monthly schedules. Real-time streaming alerts require Metabase Pro or a separate pipeline.
- **Single workspace only** — One Slack token per Metabase instance; cross-workspace routing isn't supported out of the box.
- **Local-only setup** — Docker Compose stack runs on localhost. Sharing with teammates requires a tunnel (e.g., ngrok) or cloud deployment.

## Possible Extensions

- **Experiment 02 bridge** — Feed Metabase query results into the AI SQL Assistant to auto-generate plain-English summaries alongside the chart.
- **Webhook-based alerts** — Replace Metabase's built-in alerts with a Python listener on Metabase's audit log to get more control over routing and formatting.
- **Cloud deployment** — Move the Docker Compose stack to a small VPS (e.g., DigitalOcean Droplet) so the reports run without a local machine being on.
- **Multi-channel routing** — Write a thin Slack bot layer that reads alert metadata and routes to different channels based on metric type (e.g., #revenue vs #ops).
- **Data freshness check** — Add a simple Python script that queries PostgreSQL and posts a daily "data is stale/fresh" message to Slack before the scheduled report fires.

## Resources

- [Metabase Slack Integration docs](https://www.metabase.com/docs/latest/configuring-metabase/slack)
- [Slack Bot Token setup](https://api.slack.com/authentication/token-types#bot)
- [Metabase Docker guide](https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker)
