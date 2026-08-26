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

---

## `POST /v1/commands`

Required scope: `commands:write`

Creates and immediately registers a guild-only slash command. The API key owns the command and receives only that command's queued interactions. Built-in Ringleader command names are reserved.

### Request body

```json
{
  "name": "meet",
  "description": "Book a meeting with the team",
  "permission": "admin",
  "fields": [
    {
      "name": "when",
      "description": "When should the meeting start?",
      "type": "text",
      "required": true
    },
    {
      "name": "who",
      "description": "Person to invite",
      "type": "user",
      "required": true
    },
    {
      "name": "minutes",
      "description": "Meeting duration",
      "type": "number",
      "min": 5,
      "max": 480
    },
    {
      "name": "priority",
      "description": "Meeting priority",
      "type": "choice",
      "choices": [
        "normal",
        { "name": "Urgent", "value": "urgent" }
      ]
    }
  ]
}
```

### Validation

| Field | Rules / default |
| --- | --- |
| `name` | 1–32 lowercase letters, numbers, `_`, or `-`; must start with a letter or number |
| `description` | 1–100 trimmed characters |
| `permission` | `admin` or `everyone`; defaults to the safer `admin` value. Public commands must explicitly use `everyone` |
| `fields` | Optional array, maximum 25; field names must be unique |
| `fields[].name` | Same format as the command name |
| `fields[].description` | Optional 1–100 characters; a readable description is generated when omitted |
| `fields[].type` | `text`, `user`, `number`, or `choice` |
| `fields[].required` | Optional boolean; default `false` |
| `fields[].choices` | Required only for `choice`; 1–25 strings or `{name,value}` objects, each 1–100 characters |
| `fields[].min` / `max` | Optional finite numbers, accepted only for `number`; `min` cannot exceed `max` |

`admin` commands are hidden from members without Administrator and are checked again when invoked. Every created command is server-only; the API never creates global or DM commands.

### Response — `201`

```json
{
  "data": {
    "id": "cm...",
    "name": "meet",
    "description": "Book a meeting with the team",
    "permission": "admin",
    "fields": [],
    "discordCommandId": "123456789012345678",
    "createdAt": "2026-08-25T12:00:00.000Z"
  },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Endpoint errors include `409 reserved_command_name`, `409 command_already_exists`, and `404 guild_not_available`.

This endpoint is not idempotent. On a client timeout, list commands before attempting another create.

---

## `GET /v1/commands`

Required scope: `commands:write`

Lists the active key's API-created commands. A key cannot view or delete commands owned by another key.

### Response — `200`

```json
{
  "data": [
    {
      "id": "cm...",
      "name": "meet",
      "description": "Book a meeting with the team",
      "permission": "admin",
      "fields": [],
      "discordCommandId": "123456789012345678",
      "enabled": true,
      "createdAt": "2026-08-25T12:00:00.000Z",
      "updatedAt": "2026-08-25T12:00:00.000Z"
    }
  ],
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

---

## `DELETE /v1/commands/{name}`

Required scope: `commands:write`

Deletes one command owned by the active key from Discord and Ringleader.

### Response — `200`

```json
{
  "data": { "name": "meet", "deleted": true },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Possible endpoint error: `404 command_not_found`.

---

## `GET /v1/interactions`

Required scope: `commands:write`

Polls the persistent queue for commands owned by the active key. Ringleader privately defers each Discord interaction immediately, so the calling service can process it after Discord's three-second acknowledgement window.

### Query parameters

| Parameter | Behavior |
| --- | --- |
| `since` | Optional ISO 8601 timestamp or Unix epoch milliseconds; default is 15 minutes ago |
| `after` | Optional interaction ID returned as `pagination.nextAfter`; use it with `since` to advance safely when multiple events share one timestamp |
| `limit` | Optional integer 1–100; default 50 |

```bash
curl "$RINGLEADER_BASE_URL/v1/interactions?since=2026-08-25T12:00:00.000Z&after=123456789012345678&limit=50" \
  -H "Authorization: Bearer $RINGLEADER_API_KEY"
```

### Response — `200`

```json
{
  "data": [
    {
      "id": "123456789012345678",
      "interactionId": "123456789012345678",
      "commandName": "meet",
      "values": {
        "when": "tomorrow 3pm",
        "who": "234567890123456789",
        "minutes": 30
      },
      "user": {
        "id": "345678901234567890",
        "username": "example_user"
      },
      "channelId": "456789012345678901",
      "status": "queued",
      "createdAt": "2026-08-25T12:00:01.000Z",
      "expiresAt": "2026-08-25T12:14:01.000Z",
      "repliedAt": null
    }
  ],
  "pagination": {
    "nextSince": "2026-08-25T12:00:01.000Z",
    "nextAfter": "123456789012345678",
    "hasMore": false
  },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

`since` is inclusive to prevent missed events. De-duplicate by interaction `id`, store processed IDs locally, and send both `pagination.nextSince` and `pagination.nextAfter` on the next poll. The ID tie-breaker prevents a full page of events with one timestamp from repeating forever. Poll every 2–5 seconds and reply before `expiresAt`. Queued interactions become `expired` after 14 minutes; replied and expired records are retained for seven days.

Possible endpoint errors include `400 invalid_since`, `400 invalid_after`, and `400 invalid_limit`.

---

## `POST /v1/interactions/{id}/reply`

Required scope: `commands:write`

Completes a queued command with plain text, one embed, or both. Only the key that owns the interaction can reply, and an interaction can be completed successfully once.

### Request body

```json
{
  "content": "Meeting booked.",
  "embed": {
    "title": "Design review",
    "description": "Tomorrow at 15:00 for 30 minutes",
    "color": "#5865F2",
    "fields": [
      { "name": "Status", "value": "Confirmed", "inline": true }
    ],
    "timestamp": true
  },
  "ephemeral": true
}
```

`content` is limited to 2,000 characters. The embed uses the same limits as `POST /v1/embeds`. At least one of `content` or `embed` is required. `ephemeral` defaults to `true`. Ringleader disables allowed-mention parsing for all API replies.

An ephemeral response edits the private deferred message. A public response removes that private acknowledgement and posts the completed reply in the command's channel.

### Response — `200`

```json
{
  "data": {
    "id": "123456789012345678",
    "status": "replied",
    "ephemeral": true,
    "messageId": "567890123456789012"
  },
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

Endpoint errors include `404 interaction_not_found`, `409 interaction_replied`, `409 interaction_already_claimed`, `410 interaction_expired`, and `502 discord_reply_failed`.

## API boundary

The custom-command API does not execute supplied code, expose messages or channel history, scrape guild members, use AI, or register global commands. `user` fields return only the Discord ID selected by the caller.
