# BotStore Telegram Auth Flow

This document describes the OAuth-like authorization flow between a child bot
and BotStore. Telegram does not provide cross-bot silent login, so the flow uses
deep links and short-lived server-side tokens.

## Telegram constraints

- A bot can see a Telegram user only after the user interacts with that bot.
- One bot cannot silently authorize a user inside another bot.
- `/start` payloads are limited in size, so deep links should carry opaque
  tokens instead of full state.
- The same Telegram user id is visible to each bot after the user starts it.

Because of these constraints, BotStore auth is a redirect-style flow:

```text
Child Bot -> BotStore Bot -> Child Bot
```

## High-level flow

```mermaid
sequenceDiagram
    actor User
    participant ChildBot as Child Bot
    participant ChildBackend as Child Backend
    participant BotStoreBot as BotStore Bot
    participant BotStoreAPI as BotStore API

    User->>ChildBot: /start
    ChildBot->>ChildBackend: Check local BotStore link
    ChildBackend->>BotStoreAPI: POST /auth/requests
    BotStoreAPI-->>ChildBackend: auth_url
    ChildBot-->>User: Open BotStore button

    User->>BotStoreBot: /start auth_<token>
    BotStoreBot->>BotStoreAPI: Complete auth request
    BotStoreAPI-->>BotStoreBot: return_url
    BotStoreBot-->>User: Return to Child Bot button

    User->>ChildBot: /start return_<code>
    ChildBot->>ChildBackend: Exchange code
    ChildBackend->>BotStoreAPI: POST /auth/exchange
    BotStoreAPI-->>ChildBackend: subject and claims
    ChildBackend-->>ChildBot: Local user linked
    ChildBot-->>User: Continue onboarding
```

## Step 1: user starts a child bot

The child bot receives `/start` and asks its own backend whether the Telegram
user is already linked to a BotStore subject.

If there is no local link, the child backend creates an auth request:

```http
POST /auth/requests
Authorization: Bearer <app_secret>
Content-Type: application/json
```

```json
{
  "app_id": "weather_bot",
  "telegram_user_id": 123456789,
  "return_state": "onboarding_city",
  "scopes": ["identity:basic", "entitlements:read"]
}
```

BotStore returns a deep link:

```json
{
  "auth_url": "https://t.me/BotStoreBot?start=auth_abcd1234",
  "expires_at": "2026-05-06T21:00:00Z"
}
```

The child bot sends a short explanation and an inline button:

```text
Continue with BotStore
```

## Step 2: user starts BotStore

BotStore receives:

```text
/start auth_abcd1234
```

BotStore should:

1. Load the auth request by token.
2. Verify that the request has not expired.
3. Create or update the global user from Telegram profile data.
4. Record app authorization for the requested app and scopes.
5. Mark the auth request as completed.
6. Generate a return code.
7. Send the user back to the child bot.

Return link example:

```text
https://t.me/WeatherBot?start=return_wxyz7890
```

## Step 3: user returns to the child bot

The child bot receives:

```text
/start return_wxyz7890
```

The child backend exchanges the return code:

```http
POST /auth/exchange
Authorization: Bearer <app_secret>
Content-Type: application/json
```

```json
{
  "app_id": "weather_bot",
  "code": "wxyz7890"
}
```

BotStore returns identity and access claims:

```json
{
  "subject": "usr_123",
  "telegram_user_id": 123456789,
  "scopes": ["identity:basic", "entitlements:read"],
  "entitlements": [
    {
      "key": "weather_bot.basic",
      "status": "active",
      "expires_at": null
    }
  ]
}
```

The child backend then creates or updates its local user:

```text
local_user.botstore_subject_id = "usr_123"
local_user.telegram_user_id = 123456789
```

## Auth request states

Recommended states:

```text
pending
completed
exchanged
expired
cancelled
```

State transitions:

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> completed: BotStore confirms user
    completed --> exchanged: Child backend exchanges code
    pending --> expired: TTL reached
    completed --> expired: Exchange TTL reached
    pending --> cancelled: User cancels
    exchanged --> [*]
    expired --> [*]
    cancelled --> [*]
```

## Security notes

- Auth tokens and exchange codes must be random, opaque, and short-lived.
- The child backend must authenticate server-to-server calls with `app_secret`.
- The exchange code should be single-use.
- BotStore should verify that the Telegram user returning to the child bot is
  the same user who completed the BotStore step.
- Deep-link payloads must not contain user profile data, payment data, or
  long-lived credentials.
- All BotStore API calls should use HTTPS in production.

## UX guidance

The redirect step creates friction, so the child bot should explain why it is
needed in one short message:

```text
Use one BotStore account for all tools. This takes a few seconds.
```

Where possible, child bots may allow a small preview before requiring BotStore
authorization. For paid or persistent features, the child bot should require
BotStore authorization first.
