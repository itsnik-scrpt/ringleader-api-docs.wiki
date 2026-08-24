# Agent Integration Prompt

Paste the prompt below into a coding agent at the root of the website or service that should integrate with Ringleader. Replace only the bracketed project details. Do **not** paste the real API key into the agent chat; set it yourself in the deployment secret store.

```text
You are integrating an existing application with the private Ringleader Discord Bot HTTP API.

Project context
- Application: [DESCRIBE THE WEBSITE OR SERVICE]
- Stack/runtime: [FOR EXAMPLE: NEXT.JS 16 + TYPESCRIPT, EXPRESS, LARAVEL]
- Desired features: [STATUS / SEND EMBEDS / CREATE GIVEAWAYS / READ TICKETS]
- Production API base URL: https://ringleader-bot-live.ambitioussand-5a537749.italynorth.azurecontainerapps.io
- API documentation: https://github.com/itsnik-scrpt/ringleader-api-docs/wiki

First inspect this codebase, its existing conventions, authentication boundary, environment handling, validation library, HTTP client, logging, and tests. Then implement the integration end to end. Do not replace unrelated architecture or styling.

Security requirements
1. Call Ringleader only from trusted server-side code. Never expose the API key to browser JavaScript, client bundles, mobile clients, HTML, analytics, or logs.
2. Read RINGLEADER_BASE_URL and RINGLEADER_API_KEY from server-only environment variables. Add placeholders to the example env file, never a real secret.
3. Redact Authorization headers and keys from errors and logs.
4. The key is already bound to one Discord guild. Do not send guildId in public API request bodies.
5. Enforce this application's own user/session authorization before allowing a user to trigger any Ringleader write.
6. Validate and constrain all user-controlled channel IDs, role IDs, strings, URLs, durations, counts, and filters before calling the API.

Supported API
- GET /health — public readiness; 200 ready or 503 starting.
- GET /v1/status — scope status:read.
- POST /v1/embeds — scope embeds:write. Body:
  {
    channelId: string (17-20 digits),
    content?: string (max 2000),
    embed: {
      title?: string (1-256),
      description?: string (1-4096),
      color?: integer 0..0xFFFFFF or RRGGBB/#RRGGBB,
      url?: HTTP(S) URL,
      imageUrl?: HTTP(S) URL,
      thumbnailUrl?: HTTP(S) URL,
      footer?: string (1-2048),
      fields?: up to 25 { name: 1-256, value: 1-1024, inline?: boolean },
      timestamp?: boolean
    }
  }
  The embed cannot be empty.
- POST /v1/giveaways — scope giveaways:write. Body:
  {
    channelId?: string (17-20 digits),
    prize: string (1-200),
    description?: string (max 1000),
    duration?: 1-999999 plus s/m/h/d/w, effective range 1 minute to 30 days,
    winners?: integer 1-20,
    requiredRoleId?: string (17-20 digits) or null,
    minAccountAgeDays?: integer 0-3650,
    minServerAgeDays?: integer 0-3650
  }
- GET /v1/tickets?status=open|closed|deleted&limit=1..100 — scope tickets:read.

HTTP contract
- Send Authorization: Bearer <RINGLEADER_API_KEY> on every /v1 request.
- JSON responses include requestId and the X-Request-Id header.
- Error shape: { error: string, details?: unknown, requestId: string }.
- Body limit is 64 KiB. Rate limit is 120 requests/minute/IP. A 429 includes Retry-After: 60.
- Use a client timeout of about 10 seconds.
- Retry only idempotent GETs on network errors, 429, and transient 5xx using bounded exponential backoff plus jitter. Respect Retry-After.
- Do not blindly retry POST /v1/embeds or POST /v1/giveaways because the first request may have succeeded; the API does not currently accept idempotency keys.

Implementation requirements
1. Build one typed, server-only Ringleader client instead of scattering fetch calls.
2. Give it typed methods only for the requested features.
3. Normalize failures into an application-specific error containing status, API error code, and requestId, without the secret.
4. Add input schemas at the application's boundary and friendly user-visible error states.
5. Preserve the requestId in structured server logs and support output.
6. Add unit tests with mocked HTTP responses for success, 401, 400 validation_failed, 429, 500, timeout, and malformed JSON.
7. If UI is required, wire it to authenticated backend routes and provide loading, success, empty, and failure states. No dead buttons or placeholder data.
8. Update the project's env example and integration documentation.
9. Run the project's formatter, lint, type-check, tests, and production build. Fix failures caused by the integration.

Before editing, briefly state the files and architecture you found. After implementation, report changed files, tests run, any deployment environment variables I must set, and a short manual verification procedure. Ask me only if a missing product decision materially changes the implementation; otherwise use the repository's established patterns.
```

## Values to set after the agent finishes

```dotenv
RINGLEADER_BASE_URL=https://ringleader-bot-live.ambitioussand-5a537749.italynorth.azurecontainerapps.io
RINGLEADER_API_KEY=rl_live_SET_THIS_YOURSELF
```

Create the real secret with `/api create-key` and set it directly in the host's secret manager.
