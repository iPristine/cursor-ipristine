# BotStore Data and API Schema

This document sketches the first shared data model and API contracts for the
BotStore platform.

## Data ownership

BotStore owns platform data. Child bots own product data.

```mermaid
erDiagram
    GLOBAL_USERS ||--o{ APP_AUTHORIZATIONS : authorizes
    APPS ||--o{ APP_AUTHORIZATIONS : receives
    GLOBAL_USERS ||--o{ ENTITLEMENTS : has
    APPS ||--o{ ENTITLEMENTS : defines
    GLOBAL_USERS ||--o{ PAYMENTS : makes
    APPS ||--o{ AUTH_REQUESTS : starts

    GLOBAL_USERS {
        string id
        bigint telegram_user_id
        string username
        string first_name
        string language_code
        datetime created_at
        datetime last_seen_at
    }

    APPS {
        string id
        string slug
        string name
        string telegram_bot_username
        string status
        datetime created_at
    }

    APP_AUTHORIZATIONS {
        string id
        string global_user_id
        string app_id
        string status
        string scopes
        datetime authorized_at
        datetime revoked_at
    }

    AUTH_REQUESTS {
        string id
        string app_id
        string token
        bigint telegram_user_id
        string status
        string return_state
        datetime expires_at
        datetime completed_at
    }

    ENTITLEMENTS {
        string id
        string global_user_id
        string app_id
        string key
        string status
        datetime expires_at
    }

    PAYMENTS {
        string id
        string global_user_id
        string provider
        string status
        string external_payment_id
        datetime created_at
    }
```

## BotStore database

### `global_users`

The global identity record.

```text
id
telegram_user_id
username
first_name
language_code
created_at
updated_at
last_seen_at
```

### `apps`

Registered child bots and internal modules.

```text
id
slug
name
telegram_bot_username
description
status
created_at
updated_at
```

### `app_credentials`

Server-to-server credentials for child bot backends.

```text
id
app_id
secret_hash
status
created_at
rotated_at
```

### `app_authorizations`

Records that a global user has authorized a specific app.

```text
id
global_user_id
app_id
status
scopes
authorized_at
revoked_at
created_at
updated_at
```

### `auth_requests`

Short-lived redirect intents used by Telegram deep links.

```text
id
token
app_id
telegram_user_id
return_state
status
created_at
expires_at
completed_at
```

### `plans`

Commercial plans exposed by BotStore.

```text
id
key
name
status
price_amount
price_currency
billing_period
created_at
updated_at
```

### `entitlements`

Concrete access rights granted to a user.

```text
id
global_user_id
app_id
key
status
source
created_at
expires_at
revoked_at
```

Example entitlement keys:

```text
weather.alerts.unlimited
ai_image.generate.high_quality
habit.analytics
platform.premium
```

### `payments`

Payment records owned by BotStore.

```text
id
global_user_id
provider
status
amount
currency
external_payment_id
metadata
created_at
updated_at
```

### `platform_events`

Minimal platform analytics and audit events.

```text
id
global_user_id
app_id
type
metadata
created_at
```

## Child bot database

Each child bot may use its own database and storage technology.

Example `weather_bot` data:

```text
local_users
- id
- botstore_subject_id
- telegram_user_id
- city
- units
- notification_time
- created_at
- updated_at

weather_alerts
- id
- local_user_id
- alert_type
- threshold
- status
- created_at
```

Example `habit_bot` data:

```text
local_users
- id
- botstore_subject_id
- telegram_user_id
- timezone
- onboarding_completed
- motivation_style
- created_at
- updated_at

habits
- id
- local_user_id
- title
- schedule
- status
- created_at
```

Child bots should not store BotStore payment records or global authorization
state as source-of-truth data.

## Identifiers

### `telegram_user_id`

Telegram platform identifier. Each bot sees it after the user starts that bot.

### `botstore_subject_id`

Stable platform subject identifier returned by BotStore.

Child bots should use it to link their local profile to the global identity:

```text
local_user.botstore_subject_id = global_user.id
```

## Minimal API

### Create auth request

```http
POST /v1/auth/requests
Authorization: Bearer app_secret
Content-Type: application/json
```

```json
{
  "app_id": "weather_bot",
  "telegram_user_id": 123456789,
  "return_state": "onboarding_city"
}
```

Response:

```json
{
  "auth_url": "https://t.me/BotStoreBot?start=auth_abcd1234",
  "token": "abcd1234",
  "expires_at": "2026-05-06T21:00:00Z"
}
```

### Exchange auth code

```http
POST /v1/auth/exchange
Authorization: Bearer app_secret
Content-Type: application/json
```

```json
{
  "app_id": "weather_bot",
  "code": "abcd1234"
}
```

Response:

```json
{
  "subject": "usr_123",
  "telegram_user_id": 123456789,
  "scopes": ["identity:basic", "entitlements:read"],
  "entitlements": [
    {
      "key": "weather.alerts.unlimited",
      "status": "active",
      "expires_at": "2026-06-06T21:00:00Z"
    }
  ]
}
```

### Check entitlement

```http
POST /v1/entitlements/check
Authorization: Bearer app_secret
Content-Type: application/json
```

```json
{
  "app_id": "weather_bot",
  "subject": "usr_123",
  "entitlement": "weather.alerts.unlimited"
}
```

Allowed response:

```json
{
  "allowed": true,
  "expires_at": "2026-06-06T21:00:00Z"
}
```

Denied response:

```json
{
  "allowed": false,
  "reason": "subscription_required",
  "upgrade_url": "https://t.me/BotStoreBot?start=upgrade_abcd1234"
}
```

### Get app return URL

```http
POST /v1/navigation/return-url
Authorization: Bearer app_secret
Content-Type: application/json
```

```json
{
  "app_id": "weather_bot",
  "subject": "usr_123",
  "state": "premium_success"
}
```

Response:

```json
{
  "url": "https://t.me/WeatherBot?start=return_xyz987"
}
```

## Future webhook contract

Child bots can later subscribe to platform events.

```http
POST https://weather.example.com/botstore/events
Content-Type: application/json
X-BotStore-Signature: sha256=...
```

```json
{
  "id": "evt_123",
  "type": "entitlement.revoked",
  "app_id": "weather_bot",
  "subject": "usr_123",
  "entitlement": "weather.alerts.unlimited",
  "occurred_at": "2026-05-06T21:00:00Z"
}
```

## Security baseline

- All server-to-server calls use HTTPS.
- Each app has its own secret.
- Secrets are stored hashed in BotStore.
- Auth request tokens are short-lived and single-use.
- Child bots never trust user-provided deep-link payloads without calling
  BotStore.
- Payment and entitlement source-of-truth data remains in BotStore.

## Caching

For MVP, child bots can check entitlements on critical actions.

Short caching is acceptable:

```text
cache_ttl = 5 minutes
```

This reduces BotStore latency dependency while keeping access changes reasonably
fresh.
