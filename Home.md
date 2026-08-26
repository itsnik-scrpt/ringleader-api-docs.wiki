# Ringleader API

Ringleader exposes a small, authenticated HTTP API for trusted website backends and internal services. It can report live bot/server state, deliver Discord embeds, create persistent giveaways, return safe ticket metadata, and host guild-only slash commands backed by a persistent polling queue.

> **Production base URL:** `https://ringleader-bot-live.ambitioussand-5a537749.italynorth.azurecontainerapps.io`

## First successful request

1. In Discord, run `/api create-key` as a server administrator.
2. Choose the narrowest access preset your integration needs.
3. Copy the `rl_live_...` secret immediately. Ringleader displays it once.
4. Store it as `RINGLEADER_API_KEY` in your server-side secret manager.
5. Call the API from your backend, never directly from browser JavaScript.

```bash
curl "https://ringleader-bot-live.ambitioussand-5a537749.italynorth.azurecontainerapps.io/v1/status" \
  -H "Authorization: Bearer rl_live_REPLACE_ME"
```

## Endpoints

| Method | Path | Required scope | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Container readiness and uptime |
| `GET` | `/v1/status` | `status:read` | Bot, guild, and feature counts |
| `POST` | `/v1/embeds` | `embeds:write` | Deliver a validated Discord embed |
| `POST` | `/v1/giveaways` | `giveaways:write` | Create a persistent giveaway |
| `GET` | `/v1/tickets` | `tickets:read` | Read safe ticket metadata |
| `POST` / `GET` / `DELETE` | `/v1/commands[/{name}]` | `commands:write` | Create, list, and delete guild commands |
| `GET` | `/v1/interactions` | `commands:write` | Poll submitted command fields |
| `POST` | `/v1/interactions/{id}/reply` | `commands:write` | Complete a deferred Discord reply |

API keys are bound to the Discord server where they were created. Do not add `guildId` to API payloads; the authenticated key selects the server.

## Read next

- [[API Quickstart]] — create a key and make a request in under five minutes.
- [[Authentication and Scopes]] — key lifecycle, presets, CORS, and safe storage.
- [[API Reference]] — exact request and response contracts.
- [[Integration Examples]] — production-oriented TypeScript examples.
- [[Website Command Starter]] — the four admin-only starter commands and a local polling workflow.
- [[Errors and Limits]] — error envelope, validation, timeouts, and rate limits.
- [[Security Checklist]] — pre-production review.
- [[Agent Integration Prompt]] — paste a complete implementation brief into a coding agent.

## Support contract

This is currently a private API for the 88 World Ringleader deployment. Treat the documented `/v1` contract as the supported surface. Dashboard-only routes are private implementation details and must not be called by external integrations.
