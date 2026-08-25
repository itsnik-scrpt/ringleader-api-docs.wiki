# Ringleader AI Agent

Ringleader combines permission-aware Discord memory, server analysis, public
web search, natural conversation, and administrator-confirmed Discord actions.

## Natural conversation

- Mention the bot, reply to one of its messages, or write `Ringleader, ...` to
  talk to it directly.
- After a direct question, follow-up messages from the same person continue the
  same conversation for a short active-session window without requiring another
  mention. Recent Discord messages include Ringleader's own replies, so it can
  refer naturally to what it just said.
- When Conversation presence is enabled, Ringleader may join an interesting
  discussion after a high-confidence relevance check.
- Third-person discussion of the Ringleader character, lore, art, story, or
  design is not treated as talking to the AI.
- `Ringleader, stop` mutes spontaneous participation in the current channel.
  `Ringleader, join in` resumes it. Direct questions still work while muted.
- Administrators configure personality, cooldown, hourly cap, memory, web
  search, and action access from the dashboard's **AI agent** tab.

## Memory and analysis

Use `?learn`, `/ai learn`, `?analyze`, or `?analize` as an administrator. The
restart-safe job reads every accessible channel plus active and archived
threads, retains searchable message and attachment metadata, summarizes text
and images, creates a server snapshot, and sends the final Markdown report by
DM. Retrieved memories are re-authorized against the requester's current
Discord channel permissions on every answer.

The history crawl and its summaries are durable. If Azure rate-limits a
summary request, the job keeps all crawl progress and retries automatically.

## Quotas and diagnostics

- Server administrators and the server owner are unlimited by Ringleader's
  application-level hourly, daily, and daily-token quotas.
- Ordinary member requests have their own isolated counters, so administrator
  usage does not consume member allowances.
- Azure still enforces deployment-level tokens-per-minute and
  requests-per-minute limits. These are external provider limits, not a bot
  quota, and reset automatically.
- Administrators can run `?log`, `?ailog`, or `?aierrors` to see recent AI
  failures and denials, the model route used, the affected channel, and the
  current learning-job state. Use `?log 15` to show up to 15 events.
- Diagnostic output never includes API keys, OAuth secrets, message contents,
  or database credentials.

## Discord actions

Use `?agent <instruction>`, `/ai agent`, or directly ask Ringleader as an
administrator. It can plan channel, role, permission, message/embed, member
role, timeout, kick, and ban operations. The exact plan expires after ten
minutes and changes nothing until the same administrator presses **Confirm
plan**. Permissions and both human and bot role hierarchies are rechecked at
execution time.

The bot has no public endpoint that exposes Discord history. API integration
remains guild-only and requires an administrator-issued scoped key.
