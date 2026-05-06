# BotStore Architecture

This document describes the high-level architecture for a Telegram bot ecosystem
where multiple small bots share one central identity, authorization, and billing
provider.

## Product idea

BotStore is a central Telegram bot and backend that works like an account system
for a group of independent Telegram bots.

Each child bot keeps its own product logic, database, and local user profile.
BotStore provides shared platform capabilities:

- identity
- app authorization
- subscription and entitlement checks
- payment entry points
- app discovery
- redirect flows between BotStore and child bots

## Core principle

BotStore is not a shared database for all bots. BotStore is an identity,
authorization, and billing provider.

Child bots own their product data.

## System overview

```mermaid
flowchart LR
    User[Telegram User]

    StoreBot[BotStore Telegram Bot]
    StoreAPI[BotStore API]
    StoreDB[(BotStore DB)]

    ChildBotA[Child Bot A]
    ChildBackendA[Child Bot A Backend]
    ChildDBA[(Child Bot A DB)]

    ChildBotB[Child Bot B]
    ChildBackendB[Child Bot B Backend]
    ChildDBB[(Child Bot B DB)]

    User --> StoreBot
    User --> ChildBotA
    User --> ChildBotB

    StoreBot --> StoreAPI
    StoreAPI --> StoreDB

    ChildBotA --> ChildBackendA
    ChildBackendA --> ChildDBA
    ChildBackendA --> StoreAPI

    ChildBotB --> ChildBackendB
    ChildBackendB --> ChildDBB
    ChildBackendB --> StoreAPI
```

## Responsibilities

| Area | BotStore | Child bot |
| --- | --- | --- |
| Global identity | Owns global user identity | Stores a link to the global subject |
| Telegram interaction | Handles BotStore commands and payment flows | Handles product-specific commands |
| Local user profile | Does not own product-specific profiles | Owns local profile and preferences |
| Product data | Does not store child bot domain data | Owns all domain data |
| Authorization | Creates and completes app authorization flows | Requests authorization and exchanges auth codes |
| Billing | Owns subscriptions, payments, and entitlements | Checks access before premium actions |
| Discovery | Lists available bots and apps | May provide metadata to BotStore |
| Analytics | Tracks platform events | Tracks product-specific events |

## Mental model

BotStore is similar to an account provider:

```text
BotStore        -> Google Account
Child bots      -> YouTube, Drive, Gmail
Auth flow       -> OAuth-like login
Global user id  -> OpenID Connect subject
Entitlements    -> Product access rights
```

## Main entities

BotStore owns platform entities:

- global users
- apps
- app credentials
- app authorizations
- auth requests
- plans
- products
- entitlements
- payments
- platform events

Each child bot owns local entities:

- local users
- conversation states
- product settings
- domain entities
- usage logs
- scheduled jobs

## Integration style

Child bots communicate with BotStore through server-to-server API calls.

Minimum required integration:

1. Create an auth request.
2. Redirect the user to BotStore through a Telegram deep link.
3. Receive the user back through a child bot deep link.
4. Exchange an auth code for global identity claims.
5. Store the BotStore subject in the child bot local user record.
6. Check entitlements before premium actions.

## Documentation index

- [Auth flow](./auth-flow.md)
- [Data and API schema](./data-and-api.md)
- [MVP scope](./mvp-scope.md)
