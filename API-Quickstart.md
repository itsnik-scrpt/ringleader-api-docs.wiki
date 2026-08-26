# API Quickstart

This guide takes a backend integration from zero to a verified authenticated request.

## 1. Create a scoped key

Run this slash command in the Discord server:

```text
/api create-key name:friend-website access:Read status and tickets
```

Available access presets:

| Preset | Scopes |
| --- | --- |
| Read status and tickets | `status:read`, `tickets:read` |
| Send embeds | `status:read`, `embeds:write` |
| Manage giveaways | `status:read`, `giveaways:write` |
| Custom guild commands | `status:read`, `commands:write` |
| Full website access | All current scopes |

The key is shown once. If it is lost, revoke it and create another one; the stored SHA-256 hash cannot be reversed to recover the secret.

## 2. Configure server-side environment variables

```dotenv
RINGLEADER_BASE_URL=https://ringleader-bot-live.ambitioussand-5a537749.italynorth.azurecontainerapps.io
RINGLEADER_API_KEY=rl_live_REPLACE_ME
```

Do not use a `NEXT_PUBLIC_`, `VITE_`, or other client-exposed environment variable. Keep the key in the backend runtime only.

## 3. Verify public readiness

```bash
curl "$RINGLEADER_BASE_URL/health"
```

Expected result:

```json
{
  "status": "ready",
  "uptimeSeconds": 120,
  "requestId": "e1af..."
}
```

`ready` returns HTTP `200`; `starting` returns HTTP `503`.

## 4. Verify authentication

```bash
curl "$RINGLEADER_BASE_URL/v1/status" \
  -H "Authorization: Bearer $RINGLEADER_API_KEY"
```

Every response includes a `requestId` in both the JSON body and `X-Request-Id` response header. Include it when debugging a failed request.

## Optional: verify the command queue

With a **Custom guild commands** key, create a temporary guild command:

```bash
curl -X POST "$RINGLEADER_BASE_URL/v1/commands" \
  -H "Authorization: Bearer $RINGLEADER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name":"hello-api","description":"Test the local integration","permission":"admin","fields":[{"name":"message","type":"text","required":true}]}'
```

Run `/hello-api` in Discord, then poll:

```bash
curl "$RINGLEADER_BASE_URL/v1/interactions?since=2026-08-25T00:00:00.000Z" \
  -H "Authorization: Bearer $RINGLEADER_API_KEY"
```

Reply using the returned interaction ID before its `expiresAt` value:

```bash
curl -X POST "$RINGLEADER_BASE_URL/v1/interactions/INTERACTION_ID/reply" \
  -H "Authorization: Bearer $RINGLEADER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"content":"The local integration received your command.","ephemeral":true}'
```

## 5. Rotate or revoke access

- List active keys with `/api list-keys`.
- Revoke a key immediately with `/api revoke-key id:<KEY_ID>`.
- Create a replacement before switching production traffic.
- Never post a key in Discord, source control, screenshots, browser logs, or support messages.

Next: [[Authentication and Scopes]] or the complete [[API Reference]].
