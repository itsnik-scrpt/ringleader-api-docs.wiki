# Integration Examples

These examples are intentionally server-side. They require Node.js 18+ or another runtime with standards-compatible `fetch`.

## Minimal TypeScript client

```ts
type ApiEnvelope<T> = {
  data: T;
  requestId: string;
};

type ApiFailure = {
  error: string;
  details?: unknown;
  requestId: string;
};

export class RingleaderError extends Error {
  constructor(
    public readonly status: number,
    public readonly code: string,
    public readonly requestId: string | undefined,
    public readonly details?: unknown,
  ) {
    super(`Ringleader request failed: ${code}`);
  }
}

const baseUrl = process.env.RINGLEADER_BASE_URL;
const apiKey = process.env.RINGLEADER_API_KEY;

if (!baseUrl || !apiKey) {
  throw new Error("RINGLEADER_BASE_URL and RINGLEADER_API_KEY are required");
}

async function ringleader<T>(path: string, init: RequestInit = {}): Promise<ApiEnvelope<T>> {
  const controller = new AbortController();
  const timeout = setTimeout(() => controller.abort(), 10_000);

  try {
    const headers = new Headers(init.headers);
    headers.set("Authorization", `Bearer ${apiKey}`);
    if (init.body) headers.set("Content-Type", "application/json");

    const response = await fetch(new URL(path, baseUrl), {
      ...init,
      headers,
      signal: controller.signal,
    });
    const body = (await response.json()) as ApiEnvelope<T> | ApiFailure;

    if (!response.ok) {
      const failure = body as ApiFailure;
      throw new RingleaderError(
        response.status,
        failure.error ?? "unknown_error",
        failure.requestId ?? response.headers.get("x-request-id") ?? undefined,
        failure.details,
      );
    }

    return body as ApiEnvelope<T>;
  } finally {
    clearTimeout(timeout);
  }
}
```

## Read status

```ts
type Status = {
  botReady: boolean;
  guild: { id: string; name: string; memberCount: number };
  openTickets: number;
  activeGiveaways: number;
  rankedMembers: number;
  scheduledAnnouncements: number;
};

const { data, requestId } = await ringleader<Status>("/v1/status");
console.info({ botReady: data.botReady, requestId });
```

## Send an embed

```ts
const result = await ringleader<{
  messageId: string;
  channelId: string;
  url: string;
}>("/v1/embeds", {
  method: "POST",
  body: JSON.stringify({
    channelId: "123456789012345678",
    content: "A new update is available.",
    embed: {
      title: "Release complete",
      description: "Version 2 is now live.",
      color: "#5865F2",
      url: "https://example.com/changelog",
      timestamp: true,
    },
  }),
});

console.info(result.data.url);
```

## Create a giveaway

```ts
const result = await ringleader<{
  id: string;
  messageId: string;
  channelId: string;
  endsAt: string;
}>("/v1/giveaways", {
  method: "POST",
  body: JSON.stringify({
    channelId: "123456789012345678",
    prize: "Discord Nitro",
    duration: "7d",
    winners: 1,
    minAccountAgeDays: 30,
    minServerAgeDays: 7,
  }),
});
```

## Read open tickets

```ts
type Ticket = {
  id: string;
  channelId: string;
  ownerId: string;
  status: "open" | "closed" | "deleted";
  subject: string | null;
  priority: string;
  claimedById: string | null;
  createdAt: string;
  closedAt: string | null;
  deletedAt: string | null;
};

const result = await ringleader<Ticket[]>("/v1/tickets?status=open&limit=50");
```

## Recommended backend route

Your frontend should call your own authenticated endpoint. That endpoint checks the signed-in user, builds a fixed or validated Ringleader payload, and calls the client above. Never accept an arbitrary path or arbitrary bearer token from the browser and proxy it to Ringleader.

For failure behavior and retry guidance, see [[Errors and Limits]].
