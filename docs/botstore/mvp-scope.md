# BotStore MVP Scope

This document defines the first implementation slice for BotStore. It is a
planning document only; it does not require implementation yet.

## Goal

Validate the ecosystem model with one central BotStore and at least one child
bot.

The MVP should answer these questions:

- Can a user move from a child bot to BotStore and back without confusion?
- Can a child bot link its local user profile to a BotStore subject?
- Can BotStore act as the source of truth for authorization and access rights?
- Is the redirect flow acceptable before adding real payments?

## MVP architecture

```mermaid
flowchart TD
    User[Telegram User]

    StoreBot[BotStore Bot]
    StoreAPI[BotStore API]
    StoreDB[(BotStore DB)]

    ChildBot[First Child Bot]
    ChildBackend[Child Bot Backend]
    ChildDB[(Child Bot DB)]

    User --> ChildBot
    User --> StoreBot

    ChildBot --> ChildBackend
    ChildBackend --> ChildDB
    ChildBackend --> StoreAPI

    StoreBot --> StoreAPI
    StoreAPI --> StoreDB
```

## Included in MVP

### BotStore

- Global user registry.
- App registry for known child bots.
- App credentials for server-to-server calls.
- Auth request creation.
- Telegram deep-link auth completion.
- Return link generation.
- Auth code exchange.
- App authorization records.
- Entitlement check endpoint.
- Manual entitlement management.
- Basic BotStore bot commands:
  - `/start`
  - auth request handling
  - return button after authorization
  - upgrade placeholder

### First child bot

- Own local user table.
- Own product-specific onboarding.
- Local link to `botstore_subject_id`.
- Auth request creation through BotStore API.
- Auth code exchange through BotStore API.
- Entitlement check before a gated action.
- Clear redirect explanation for the user.

## Excluded from MVP

- Real payments.
- Full admin panel.
- External third-party bots.
- Public marketplace submissions.
- Machine-learning recommendations.
- Complex scopes and consent screens.
- Webhook delivery to child bots.
- Cross-bot data sharing.
- Shared domain database for all bots.

## Suggested first child bot behavior

The first child bot should be simple enough to focus on the platform flow.

Recommended behavior:

1. User starts the child bot.
2. The bot explains what it does.
3. The bot asks the user to continue with BotStore.
4. The user completes BotStore authorization.
5. The user returns to the child bot.
6. The child bot creates a local profile linked to `botstore_subject_id`.
7. The child bot allows one gated action if entitlement check passes.

## Access model for MVP

Use manual entitlements instead of real subscriptions.

Example:

```text
subject = usr_123
app_id = weather_bot
entitlement = weather.alerts.unlimited
status = active
```

This keeps payment complexity out of the first validation step while preserving
the future billing boundary.

## UX requirements

Child bots should not send users away without context.

Recommended message:

```text
Use one BotStore account for all tools. This takes a few seconds.
```

The return step should always send the user back to the exact child bot state
that started the auth flow.

Example states:

```text
onboarding_city
premium_feature
usage_limit_reached
payment_success
```

## Open decisions

- Whether BotStore should support anonymous previews before authorization.
- Whether BotStore should ask for explicit app consent in the first version.
- How long auth requests and exchange codes should live.
- Which payment provider should be used after manual entitlements.
- Whether child bots should cache entitlement checks and for how long.

## Success criteria

The MVP is successful if:

- One user can start from a child bot, authorize through BotStore, and return.
- The child bot can persist a local profile linked to BotStore.
- The child bot can deny and allow access based on BotStore entitlements.
- The same BotStore subject can later be reused by another child bot.
