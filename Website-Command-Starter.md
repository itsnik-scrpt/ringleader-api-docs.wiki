# Website Command Starter

This starter converts the supplied `/meet`, `/today`, `/task`, and `/mine` designs into Ringleader's supported API format. All four are administrator-only. Future public commands must explicitly set `"permission": "everyone"`.

## One-time command definitions

Send each object below separately to `POST /v1/commands`. Do not send the array as one request.

```json
[
  {
    "name": "meet",
    "description": "Book a meeting and collect confirmations",
    "permission": "admin",
    "fields": [
      { "name": "when", "description": "Tomorrow 3pm, Friday 10:30am, or 9pm", "type": "text", "required": true },
      { "name": "topic", "description": "What the meeting is about", "type": "text", "required": true },
      { "name": "who", "description": "First person to invite", "type": "user", "required": true },
      { "name": "also", "description": "Another person", "type": "user", "required": false },
      { "name": "and", "description": "One more person", "type": "user", "required": false },
      { "name": "agenda", "description": "Points to cover, separated by semicolons", "type": "text", "required": false },
      { "name": "minutes", "description": "Meeting length in minutes", "type": "number", "required": false, "min": 5, "max": 480 }
    ]
  },
  {
    "name": "today",
    "description": "Show what is due today and what is blocked",
    "permission": "admin",
    "fields": []
  },
  {
    "name": "task",
    "description": "Add a task to the tracker",
    "permission": "admin",
    "fields": [
      { "name": "title", "description": "What needs doing", "type": "text", "required": true },
      { "name": "who", "description": "Who owns it", "type": "user", "required": false },
      { "name": "due", "description": "YYYY-MM-DD or 8/29", "type": "text", "required": false },
      {
        "name": "priority",
        "description": "Task priority",
        "type": "choice",
        "required": false,
        "choices": [
          { "name": "Normal", "value": "normal" },
          { "name": "Urgent (P1)", "value": "urgent" }
        ]
      }
    ]
  },
  {
    "name": "mine",
    "description": "Show what is assigned to the caller",
    "permission": "admin",
    "fields": []
  }
]
```

Ringleader registers these directly in the API key's Discord guild. It never creates global commands. Administrator visibility is enforced by Discord and checked again by the bot when a command runs.

## Local website worker flow

1. Create a **Custom guild commands** API key with `/api create-key` and keep it only in the website backend or local worker.
2. Register the four definitions once. A repeated name returns `409 command_already_exists`; use `GET /v1/commands` to inspect what already exists.
3. Run one non-overlapping poll of `GET /v1/interactions` every 2–5 seconds.
4. Process only records whose `status` is `queued`. Treat every value and username as untrusted input.
5. Reply before `expiresAt` with `POST /v1/interactions/{id}/reply`.
6. Persist `pagination.nextSince`, `pagination.nextAfter`, and processed interaction IDs locally before fetching the next page.

Example poll URL:

```text
/v1/interactions?since=2026-08-25T12%3A00%3A00.000Z&after=123456789012345678&limit=100
```

Example private reply:

```json
{
  "content": "Meeting request received.",
  "embed": {
    "title": "Design review",
    "description": "Waiting for invitee confirmations.",
    "color": "#5865F2"
  },
  "ephemeral": true
}
```

Ringleader acknowledges every command privately before the three-second Discord deadline. The website worker can therefore do local work before editing that acknowledgement. Set `ephemeral` to `false` only when the finished result should be posted publicly in the command channel.

## Deliberate boundary

This integration can define commands, receive their submitted values, and complete their replies. It cannot execute uploaded code, read Discord messages or history, enumerate members, use AI, or operate outside the API key's guild.

See [[API Reference]] for exact validation and [[Integration Examples]] for a typed client.
