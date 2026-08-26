# Authentication and Scopes

All `/v1` endpoints use bearer-token authentication. `/health` is intentionally public.

```http
Authorization: Bearer rl_live_REPLACE_ME
```

## Key properties

- A key is bound to the Discord guild where it was created.
- A key begins with `rl_live_` and is generated from 32 cryptographically random bytes.
- The complete secret is displayed once.
- PostgreSQL stores only a SHA-256 hash, last four characters, creator, scopes, creation time, last-used time, and revocation time.
- Revocation takes effect on the next request.
- A missing, malformed, revoked, unknown, or under-scoped key returns the same `401 unauthorized` response.

## Scopes

| Scope | Grants |
| --- | --- |
| `status:read` | `GET /v1/status` |
| `tickets:read` | `GET /v1/tickets` |
| `embeds:write` | `POST /v1/embeds` |
| `giveaways:write` | `POST /v1/giveaways` |
| `commands:write` | Create/list/delete API commands, poll their interactions, and reply to them |

Use least privilege. A status widget does not need an embed or giveaway scope. Create separate keys for separate deployments so each integration can be revoked independently.

The **Custom guild commands** key preset grants `status:read` and `commands:write`. The **Full website access** preset grants every current scope. Existing keys do not gain newly introduced scopes automatically; create a replacement key when an integration needs custom-command access.

API-created commands and queued interactions are isolated by key ID. Two keys for the same guild cannot list, delete, poll, or reply to each other's command traffic.

## Guild binding

The API derives the guild from the key record. Requests do not accept a `guildId` field. Channel and role IDs still must belong to the key's guild; otherwise the operation is rejected.

## Browser and CORS behavior

The key is designed for a trusted backend. Requests without an `Origin` header, such as server-to-server requests, are accepted. Browser-origin requests are allowed only for explicitly configured origins and the production dashboard origin.

Even if an origin is allowlisted, do not expose a key in frontend code. A user can always inspect browser requests and recover it. Use this pattern:

```text
browser → your authenticated backend → Ringleader API → Discord
```

## Secret handling

- Put the key in the hosting provider's encrypted secret store.
- Read it at runtime; do not write it into a generated JavaScript bundle.
- Redact `Authorization` headers in application and proxy logs.
- Use separate development and production keys.
- Revoke a key immediately if it may have leaked.
- Do not send the key to an AI agent; provide a placeholder and set the real value yourself.
