# API Reference

## Base URL

All API requests are made to:
```
GET|POST /api.php?action={action_name}
```

## Authentication

Two methods are supported:

### Session-Based (Web Login)
Login via `/login.php`. The session cookie is automatically sent with subsequent requests.

### HTTP Basic Auth
```
Authorization: Basic base64(username:password)
```
Configure via `AUTH_BASIC_USER` and `AUTH_BASIC_PASSWORD_HASH` in `config.php`.

### CSRF Token
Write operations require a CSRF token. Obtain it from any authenticated page:
```html
<meta name="csrf-token" content="...">
```
Send it as:
- Header: `X-CSRF-Token: {token}`
- Form field: `csrf_token={token}`

Can be disabled: `API_REQUIRE_CSRF = false`

## Rate Limiting

| Type | Default Limit | Window | Config Constants |
|------|------|--------|------|
| Read (GET) | 120 requests | 60 seconds | `API_READ_RATE_LIMIT`, `API_READ_RATE_WINDOW_SECONDS` |
| Write (POST/PUT/DELETE) | 30 requests | 60 seconds | `API_WRITE_RATE_LIMIT`, `API_WRITE_RATE_WINDOW_SECONDS` |

Rate limit exceeded returns HTTP 429:
```json
{"status": "error", "message": "Too many requests"}
```

## Endpoints

### GET /api.php (No Action)
Returns available endpoints list.

**Response:**
```json
{
  "status": "ok",
  "app": "Cybokron",
  "version": "1.4.0",
  "endpoints": {
    "GET /api.php?action=rates": "Latest exchange rates",
    "GET /api.php?action=rates&compact=1": "Compact rates payload for polling clients",
    "GET /api.php?action=rates&bank=dunya-katilim": "Rates for specific bank",
    "GET /api.php?action=rates&currency=USD": "Rates for specific currency",
    "GET /api.php?action=history&currency=USD&days=30&limit=500": "Rate history with pagination support",
    "GET /api.php?action=portfolio": "Portfolio summary",
    "POST /api.php?action=portfolio_add": "Add to portfolio",
    "POST|PUT|PATCH /api.php?action=portfolio_update": "Update portfolio entry",
    "POST|DELETE /api.php?action=portfolio_delete&id=1": "Delete from portfolio",
    "GET /api.php?action=banks": "List banks",
    "GET /api.php?action=currencies": "List currencies",
    "GET /api.php?action=version": "App version",
    "GET /api.php?action=ai_model": "OpenRouter model status"
  }
}
```

### GET /api.php?action=rates

Get latest exchange rates.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bank` | string | No | Filter by bank slug (e.g., `dunya-katilim`) |
| `currency` | string | No | Filter by currency code (e.g., `USD`) |
| `compact` | string | No | Return minimal payload (`1`, `true`, `yes`, `on`) |
| `version` | string | No | Client-side version for caching; returns `unchanged: true` if match |

**Response:**
```json
{
  "status": "ok",
  "locale": "en",
  "version": "2024-02-14 10:30:00",
  "unchanged": false,
  "compact": false,
  "data": [
    {
      "buy_rate": 32.5000,
      "sell_rate": 32.7500,
      "change_percent": 0.50,
      "scraped_at": "2024-02-14 10:30:00",
      "currency_code": "USD",
      "currency_name_tr": "Amerikan Dolari",
      "currency_name_en": "US Dollar",
      "currency_name": "US Dollar",
      "symbol": "$",
      "currency_type": "fiat",
      "bank_name": "Merkez Bankasi",
      "bank_slug": "merkez-bankasi"
    }
  ],
  "count": 1
}
```

**Compact response** omits `currency_name_tr`, `currency_name_en`, `currency_name`, `symbol`, `currency_type`, `bank_name`.

**curl example:**
```bash
# Get all rates
curl -s "https://your-domain.com/api.php?action=rates" | jq

# Get rates for a specific bank
curl -s "https://your-domain.com/api.php?action=rates&bank=tcmb"

# Compact polling
curl -s "https://your-domain.com/api.php?action=rates&compact=1&version=2024-02-14+10:30:00"
```

### GET /api.php?action=history

Get historical rate data with cursor-based pagination.

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `currency` | string | **Yes** | Currency code (e.g., `USD`) |
| `days` | integer | No | Number of days (default: 30, range: 1-3650) |
| `limit` | integer | No | Records per page (default: 1000, range: 1-5000) |
| `bank` | string | No | Filter by bank slug |
| `before` | string | No | Pagination cursor (`YYYY-MM-DD HH:mm:ss`) |

**Response:**
```json
{
  "status": "ok",
  "locale": "en",
  "data": ["..."],
  "count": 1000,
  "limit": 1000,
  "next_before": "2024-02-13 10:00:00"
}
```

**curl example:**
```bash
curl -s "https://your-domain.com/api.php?action=history&currency=USD&days=7"
```

### GET /api.php?action=banks

List all banks with scrape metadata.

**Response:**
```json
{
  "status": "ok",
  "locale": "en",
  "data": [
    {
      "name": "TCMB",
      "slug": "tcmb",
      "last_scraped_at": "2024-02-14 10:30:00",
      "is_active": 1
    }
  ]
}
```

### GET /api.php?action=currencies

List all active currencies.

**Response:**
```json
{
  "status": "ok",
  "locale": "en",
  "data": [
    {
      "code": "USD",
      "name_tr": "Amerikan Dolari",
      "name_en": "US Dollar",
      "name": "US Dollar",
      "symbol": "$",
      "type": "fiat"
    }
  ]
}
```

### GET /api.php?action=version

Returns application version.

```json
{"status": "ok", "version": "1.4.0"}
```

### GET /api.php?action=ai_model

Returns OpenRouter AI model status.

```json
{
  "status": "ok",
  "active_model": "z-ai/glm-5",
  "default_model": "z-ai/glm-5",
  "openrouter_enabled": true
}
```

### GET /api.php?action=portfolio

Get portfolio summary. **Auth required** (if `AUTH_REQUIRE_PORTFOLIO=true`).

**Response:**
```json
{
  "status": "ok",
  "locale": "en",
  "data": {
    "total_cost": 100000.00,
    "total_value": 105000.00,
    "profit_loss": 5000.00,
    "profit_percent": 5.00,
    "items": [
      {
        "id": 1,
        "currency_code": "USD",
        "currency_name_tr": "Amerikan Doları",
        "currency_name_en": "US Dollar",
        "amount": 1000.00,
        "buy_rate": 30.00,
        "buy_date": "2024-01-01",
        "current_rate": 32.50,
        "cost_try": 30000.00,
        "value_try": 32500.00,
        "profit_percent": 8.33,
        "notes": "Initial purchase"
      }
    ],
    "item_count": 1
  }
}
```

**curl example:**
```bash
curl -s -u admin:your-password "https://your-domain.com/api.php?action=portfolio"
```

### POST /api.php?action=portfolio_add

Add a new portfolio item. **Auth + CSRF required.**

**Request body (JSON):**
```json
{
  "currency_code": "USD",
  "amount": 1000.00,
  "buy_rate": 30.00,
  "buy_date": "2024-01-01",
  "notes": "Optional note",
  "bank_slug": "tcmb"
}
```

**Response:**
```json
{"status": "ok", "id": 5, "message": "Added to portfolio"}
```

**curl example:**
```bash
curl -X POST "https://your-domain.com/api.php?action=portfolio_add" \
  -u admin:your-password \
  -H "Content-Type: application/json" \
  -H "X-CSRF-Token: YOUR_TOKEN" \
  -d '{"currency_code":"USD","amount":1000,"buy_rate":30,"buy_date":"2024-01-01"}'
```

### POST|PUT|PATCH /api.php?action=portfolio_update

Update an existing portfolio item. **Auth + CSRF required.**

**Parameters:** `id` (required, integer) -- via query string or request body.

**Response:**
```json
{"status": "ok", "message": "Updated"}
```

### POST|DELETE /api.php?action=portfolio_delete&id={id}

Delete a portfolio item. **Auth + CSRF required.**

**Response:**
```json
{"status": "ok", "message": "Deleted"}
```

### GET /api.php?action=goal_progress

Get progress for a savings goal. **Auth required.**

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `goal_id` | integer | **Yes** | Goal ID |
| `period` | string | No | `7d`, `14d`, `1m`, `3m`, `6m`, `9m`, `1y` |
| `start` | string | No | Custom start date (`YYYY-MM-DD`) |
| `end` | string | No | Custom end date (`YYYY-MM-DD`) |

**Response:**
```json
{
  "status": "ok",
  "goal_id": 1,
  "progress": {
    "current": 50000.00,
    "target": 100000.00,
    "percent": 50,
    "item_count": 5,
    "unit": "TL"
  }
}
```

### GET /api.php?action=alerts

List alerts. **Auth required** (admin sees all, users see their own).

**Response:**
```json
{
  "status": "ok",
  "locale": "en",
  "data": [
    {
      "id": 1,
      "currency_code": "USD",
      "condition_type": "above",
      "threshold": 33.00,
      "channel": "email",
      "is_active": 1,
      "last_triggered_at": "2024-02-14 10:00:00",
      "created_at": "2024-02-01 15:30:00"
    }
  ]
}
```

### POST /api.php?action=alerts_add

Create a new price alert. **Auth + CSRF required.**

**Request body:**
```json
{
  "currency_code": "USD",
  "condition_type": "above",
  "threshold": 33.00,
  "channel": "email",
  "channel_config": null
}
```

**Condition types:** `above`, `below`, `change_pct`
**Channels:** `email`, `telegram`, `webhook`

**Response:**
```json
{"status": "ok", "id": 5, "message": "Alert created"}
```

### POST|DELETE /api.php?action=alerts_delete&id={id}

Delete a price alert. **Auth + CSRF required.** Users can only delete their own alerts; admins can delete any.

**Response:**
```json
{"status": "ok", "message": "Deleted"}
```

## Server-Sent Events (SSE)

### GET /api_repair_stream.php

Watch the self-healing repair pipeline in real-time. **Admin auth + CSRF required.**

**Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `bank_id` | integer | **Yes** | Bank to repair |
| `csrf_token` | string | **Yes** | CSRF token (EventSource only supports GET) |

**Rate limit:** 5 repair attempts per minute per session.

**SSE events:**
```
event: step
data: {"step":"fetch_html","status":"in_progress","message":"Fetching bank page","duration_ms":1500,"meta":null}

event: step
data: {"step":"generate_config","status":"success","message":"Config generated","duration_ms":3200,"meta":null}

event: complete
data: {"status":"success","rates_count":15,"message":"Repair completed: 15 rates found"}
```

**Pipeline steps:** `fetch_html` -> `check_enabled` -> `cooldown_check` -> `generate_config` -> `validate_config` -> `save_config` -> `github_commit`

## Error Codes

| HTTP Status | Scenario |
|-------------|----------|
| 200 | Success |
| 400 | Invalid parameters |
| 401 | Authentication required |
| 403 | Access denied / CORS rejected |
| 405 | Wrong HTTP method |
| 413 | Request body too large (max 32 KB) |
| 419 | Invalid CSRF token |
| 429 | Rate limited |
| 500 | Server error |

## CORS

Disabled by default. Enable via:
```php
define('API_ALLOW_CORS', true);
define('API_ALLOWED_ORIGINS', ['https://your-frontend.com']);
```

Allowed methods: `GET, POST, DELETE, OPTIONS`
Allowed headers: `Content-Type, X-CSRF-Token`
