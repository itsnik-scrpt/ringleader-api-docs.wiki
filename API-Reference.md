# API Reference

Base URL:

```text
https://ringleader-bot-live.ambitioussand-5a537749.italynorth.azurecontainerapps.io
```

Authenticated requests require `Authorization: Bearer <key>`. All JSON responses set `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, and `X-Request-Id`.

## `GET /health`

Public container and Discord Gateway readiness.

### Response — `200` or `503`

```json
{
  "status": "ready",
  "uptimeSeconds": 86400,
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

`status` is `ready` with HTTP `200` when the Discord client is ready. It is `starting` with HTTP `503` otherwise.

---

## `GET /v1/status`

Required scope: `status:read`

Returns live bot state and guild-scoped feature counts.

### Response — `200`

```json
{
  "data": {
    "botReady": true,
    "guild": {
      "id": "123456789012345678",
      "name": "88 World",
      "memberCount": 97
    },
    "openTickets": 2,
    "activeGiveaways": 1,
    "rankedMembers": 54,
    "scheduledAnnouncements": 0
  },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Possible endpoint error: `404 guild_not_available` when the bot no longer has access to the key's guild.

---

## `POST /v1/embeds`

Required scope: `embeds:write`

Sends one validated Discord embed. Ringleader disables all allowed-mention parsing, so supplied content cannot ping users, roles, or everyone.

### Request body

```json
{
  "channelId": "123456789012345678",
  "content": "Optional plain-text context",
  "embed": {
    "title": "Community update",
    "description": "The website deployment is complete.",
    "color": "#5865F2",
    "url": "https://example.com/updates/42",
    "thumbnailUrl": "https://example.com/icon.png",
    "imageUrl": "https://example.com/banner.png",
    "footer": "Published by the website",
    "fields": [
      {
        "name": "Status",
        "value": "Online",
        "inline": true
      }
    ],
    "timestamp": true
  }
}
```

### Validation

| Field | Rules |
| --- | --- |
| `channelId` | Required Discord snowflake, 17–20 digits |
| `content` | Optional, maximum 2,000 characters |
| `embed.title` | Optional, 1–256 trimmed characters |
| `embed.description` | Optional, 1–4,096 trimmed characters |
| `embed.color` | Optional integer `0..16777215`, `RRGGBB`, or `#RRGGBB` |
| `embed.url` | Optional HTTP or HTTPS URL |
| `embed.imageUrl` | Optional HTTP or HTTPS URL |
| `embed.thumbnailUrl` | Optional HTTP or HTTPS URL |
| `embed.footer` | Optional, 1–2,048 trimmed characters |
| `embed.fields` | Optional, maximum 25 items |
| `fields[].name` | 1–256 trimmed characters |
| `fields[].value` | 1–1,024 trimmed characters |
| `fields[].inline` | Optional boolean |
| `embed.timestamp` | Optional boolean; `true` uses send time |

The embed must contain at least one title, description, field, image, or thumbnail.

### Response — `201`

```json
{
  "data": {
    "messageId": "123456789012345678",
    "channelId": "123456789012345678",
    "url": "https://discord.com/channels/.../.../..."
  },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Possible endpoint error: `404 channel_not_available` when the channel is outside the key's guild, is not a text channel, does not exist, or Ringleader lacks View Channel, Send Messages, or Embed Links.

---

## `POST /v1/giveaways`

Required scope: `giveaways:write`

Creates a database-backed giveaway and posts its Discord message. Active giveaways survive restarts.

### Request body

```json
{
  "channelId": "123456789012345678",
  "prize": "Discord Nitro",
  "description": "Monthly community giveaway",
  "duration": "7d",
  "winners": 2,
  "requiredRoleId": "123456789012345678",
  "minAccountAgeDays": 30,
  "minServerAgeDays": 7
}
```

### Validation and defaults

| Field | Rules / default |
| --- | --- |
| `channelId` | Optional 17–20 digit snowflake; dashboard default is used when omitted |
| `prize` | Required, 1–200 trimmed characters |
| `description` | Optional, maximum 1,000 trimmed characters |
| `duration` | Optional `1..999999` plus `s`, `m`, `h`, `d`, or `w`; effective duration must be 1 minute–30 days |
| `winners` | Optional integer 1–20; dashboard default when omitted |
| `requiredRoleId` | Optional 17–20 digit snowflake or `null`; dashboard default when omitted |
| `minAccountAgeDays` | Optional integer 0–3,650; dashboard default when omitted |
| `minServerAgeDays` | Optional integer 0–3,650; dashboard default when omitted |

### Response — `201`

```json
{
  "data": {
    "id": "clx...",
    "messageId": "123456789012345678",
    "channelId": "123456789012345678",
    "endsAt": "2026-09-01T12:00:00.000Z"
  },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Endpoint errors include `400 giveaway_channel_required`, `400 invalid_duration`, and `404 channel_not_available`.

This endpoint is not idempotent. Do not retry automatically after a timeout unless your integration first verifies whether the giveaway was created.

---

## `GET /v1/tickets`

Required scope: `tickets:read`

Returns safe ticket metadata only. Message contents and transcripts are not exposed.

### Query parameters

| Parameter | Behavior |
| --- | --- |
| `status` | Optional: `open`, `closed`, or `deleted`; any other value currently behaves as no status filter |
| `limit` | Optional number, clamped to 1–100; default 25 |

Example:

```bash
curl "$RINGLEADER_BASE_URL/v1/tickets?status=open&limit=50" \
  -H "Authorization: Bearer $RINGLEADER_API_KEY"
```

### Response — `200`

```json
{
  "data": [
    {
      "id": "clx...",
      "channelId": "123456789012345678",
      "ownerId": "123456789012345678",
      "status": "open",
      "subject": "Partnership request",
      "priority": "normal",
      "claimedById": null,
      "createdAt": "2026-08-25T12:00:00.000Z",
      "closedAt": null,
      "deletedAt": null
    }
  ],
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Possible endpoint error: `404 guild_not_available`.
