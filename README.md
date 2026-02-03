# Jira Sprint Bugs → Slack Digest

n8n workflow that sends a digest of Bug tickets from the current Jira sprint to Slack.

## What it does

1. **Gets the active sprint** from your Jira board (Agile API).
2. **Searches for Bug issues** in that sprint under a given parent (e.g. Epic/Story).
3. **Formats a short report** (key, summary, status, links).
4. **Sends it to Slack** either via webhook or the Slack node.

Run it manually whenever you want an up-to-date bug summary in a channel.

## Requirements

- **Jira Cloud** (REST API v3 + Agile API).
- **Slack** (incoming webhook and/or Slack app for posting).
- **n8n** (self-hosted or cloud, 1.x).

## Setup after import

1. **Config node** – Set:
   - `jiraBaseUrl` – e.g. `https://your-domain.atlassian.net`
   - `boardId` – Jira board ID
   - `projectKey` – Project key (e.g. `PROJ`)
   - `parentKey` – Parent issue key for bugs (e.g. Epic key)
   - `slackMode` – `"webhook"` or `"node"`
   - `slackWebhookUrl` – if webhook (can be empty if using node)
   - `slackChannel` – e.g. `#support`
   - `maxResults` – max bugs in the digest (default 200)

2. **Jira** – Add **HTTP Basic Auth** credentials (email + API token) to:
   - *Jira Active Sprint*
   - *Jira Search Bugs*

3. **Slack** – Either:
   - set `slackWebhookUrl` in Config and use *Slack Webhook*, or  
   - use the *Slack* node and configure Slack API credentials.

## Files

- `Jira Sprint Bugs to Slack Digest.public.json` – template safe to share (no secrets).
- `Jira Sprint Bugs to Slack Digest.json` – your local copy with your config (do not commit if it contains real URLs/values).
