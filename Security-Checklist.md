# Security Checklist

Complete this review before connecting a production website.

## Key management

- [ ] The API key exists only in a server-side secret manager.
- [ ] No key appears in frontend bundles, mobile apps, source control, CI output, screenshots, or analytics.
- [ ] Authorization headers are redacted from application, reverse-proxy, and error-tracking logs.
- [ ] Development and production use separate keys.
- [ ] Each integration has its own key and the narrowest possible scopes.
- [ ] The team knows how to run `/api list-keys` and `/api revoke-key`.

## Application boundary

- [ ] Browsers call an authenticated route on your backend, not Ringleader directly.
- [ ] Your backend checks its own user/session authorization before invoking Ringleader.
- [ ] User-supplied channel or role IDs are allowlisted or validated against your application's authorization model.
- [ ] Request bodies are validated before sending.
- [ ] Discord message text is treated as untrusted content in your own UI.
- [ ] API-created command definitions are restricted to trusted administrators.
- [ ] Queued command values and usernames are validated as untrusted input before local processing.
- [ ] The polling worker stores its cursor and processed interaction IDs, and only one poll loop runs at a time.
- [ ] Interaction replies are sent before `expiresAt`; expired work fails closed instead of posting elsewhere.

## Reliability

- [ ] Client timeout is shorter than 15 seconds.
- [ ] `GET` retries use exponential backoff and jitter.
- [ ] `POST` requests are not retried blindly.
- [ ] `429 Retry-After` is honored.
- [ ] `requestId` is captured for diagnostics.
- [ ] The integration has a health/degraded state instead of hiding failures.

## Incident response

If a key may have leaked:

1. Run `/api list-keys` and identify it by name or last four characters.
2. Run `/api revoke-key id:<KEY_ID>` immediately.
3. Remove the exposed value from the source or service.
4. Rotate any logs, caches, or build artifacts that contain it.
5. Create a replacement with least privilege.
6. Review server logs for unexpected API-created embeds, giveaways, or custom commands.
