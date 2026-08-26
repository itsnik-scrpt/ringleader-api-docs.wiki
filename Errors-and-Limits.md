# Errors and Limits

## Error envelope

Errors are JSON and always carry a request ID.

```json
{
  "error": "validation_failed",
  "details": [],
  "requestId": "70d4bb86-777f-4f0b-8c36-4b731e3d3430"
}
```

`details` is present for schema validation failures and follows Zod issue objects. Do not build user-facing copy by directly displaying the entire object; map it to field-level messages and log the request ID.

## Status codes

| HTTP | Error | Meaning |
| --- | --- | --- |
| `400` | `invalid_json` | The request body is not valid JSON |
| `400` | `validation_failed` | One or more body fields fail the endpoint schema |
| `400` | `giveaway_channel_required` | No request or configured default channel exists |
| `400` | `invalid_duration` | Giveaway duration is outside the supported range |
| `400` | `invalid_since` / `invalid_after` / `invalid_limit` | Interaction polling query is invalid |
| `401` | `unauthorized` | Missing, invalid, revoked, or under-scoped bearer key |
| `403` | `origin_not_allowed` | Browser Origin is not on the server allowlist |
| `404` | `not_found` | Route does not exist |
| `404` | `guild_not_available` | Bot cannot access the key's guild |
| `404` | `channel_not_available` | Channel is invalid, inaccessible, or lacks bot permissions |
| `404` | `command_not_found` / `interaction_not_found` | Resource is absent or belongs to another API key |
| `409` | `reserved_command_name` / `command_already_exists` | Command name cannot be created |
| `409` | `interaction_replied` / `interaction_already_claimed` | Interaction cannot accept another concurrent reply |
| `410` | `interaction_expired` | Discord's reply token is no longer usable |
| `413` | `payload_too_large` | Request body exceeds 64 KiB |
| `429` | `rate_limited` | Per-IP request budget is exhausted |
| `500` | `internal_error` | Unexpected server failure |
| `502` | `discord_reply_failed` | Discord rejected or failed the proxied interaction reply |
| `503` | — | `/health` reports `starting` |

## Rate limiting

- Limit: **120 requests per minute per source IP**.
- The limit applies to all routes, including `/health`.
- A `429` response includes `Retry-After: 60`.
- Back off with jitter. Do not make parallel retry storms.
- If many customers share one outbound IP, add caching and request coalescing in your backend.

## Request constraints

- Maximum JSON body: **64 KiB**.
- Server request timeout: **15 seconds**.
- Header timeout: **10 seconds**.
- Keep-alive timeout: **5 seconds**.
- Responses are `no-store` and should not be cached by shared intermediaries unless your backend explicitly derives and caches safe data.

## Retry policy

Safe default:

- Retry `GET` requests on network errors, `429`, and transient `5xx`, with exponential backoff and jitter.
- Respect `Retry-After` on `429`.
- Do not automatically retry create/send endpoints; the first request may have succeeded even if the response was lost. List commands after an uncertain `POST /v1/commands` result.
- A failed interaction reply is reset to `queued` when its token is still valid. Retry it with the same interaction ID using bounded backoff; a successful reply is final.
- Use a short client timeout, surface a stable error to the caller, and log `requestId` when available.

## Debug checklist

1. Record HTTP method, path, status, and `requestId`—never the bearer token.
2. Check `/health` separately from the authenticated endpoint.
3. Confirm the key is active with `/api list-keys`.
4. Confirm the key preset contains the endpoint's required scope.
5. Confirm the channel or role belongs to the same guild as the key.
6. Confirm Ringleader's Discord role and channel permissions.
