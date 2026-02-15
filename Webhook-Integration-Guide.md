# Webhook Integration Guide

Cybokron supports two types of webhook notifications:

1. **Rate Update Webhooks** — Sent after each scraping cycle
2. **Alert Webhooks** — Sent when a price alert is triggered

## Rate Update Webhooks

### Configuration

In `config.php`:

```php
// Single webhook URL
define('RATE_UPDATE_WEBHOOK_URL', 'https://hooks.slack.com/services/...');

// Or multiple URLs
define('RATE_UPDATE_WEBHOOK_URLS', [
    'https://hooks.slack.com/services/...',
    'https://discord.com/api/webhooks/...',
]);
```

### Payload Format

The `WebhookDispatcher` (`includes/WebhookDispatcher.php`) sends a POST request with JSON:

```json
{
    "event": "rates_updated",
    "timestamp": "2024-02-14T10:30:00+03:00",
    "data": {
        "total_rates": 24,
        "banks": ["DunyaKatilim", "TCMB"],
        "bank_results": [
            {
                "status": "success",
                "bank": "DunyaKatilim",
                "rates_count": 14,
                "table_changed": false,
                "duration_ms": 245
            },
            {
                "status": "success",
                "bank": "TCMB",
                "rates_count": 10,
                "table_changed": false,
                "duration_ms": 156
            }
        ]
    }
}
```

### Security

- Only **HTTPS** URLs are allowed (enforced by `WebhookDispatcher`)
- SSL certificate verification is enabled (`CURLOPT_SSL_VERIFYPEER = true`)
- Connection timeout: 10 seconds
- URLs are validated before sending
- Outgoing requests include `X-Cybokron-Event: rates_updated`

## Alert Webhooks

### Configuration

Set the default webhook URL in `config.php`:

```php
define('ALERT_WEBHOOK_URL', 'https://your-domain.com/webhook-receiver');
```

Or configure per-alert via the `channel_config` JSON field:

```json
{
    "url": "https://your-domain.com/webhook-receiver"
}
```

### Payload Format

```json
{
    "subject": "USD Alert: Rate reached 33.50",
    "body": "Currency Alert\n\nCurrency: USD\nCondition: above 33.00\nSell Rate: 33.50\nBuy Rate: 33.25\nLast Update: 2024-02-14 10:30:00\n\nCybokron Exchange Rate Tracker",
    "timestamp": "2024-02-14T10:30:00+03:00"
}
```

## Platform Examples

### Slack (Incoming Webhook)

1. Go to [Slack API](https://api.slack.com/apps) → Create App → Incoming Webhooks
2. Copy the webhook URL
3. Set in config:

```php
define('RATE_UPDATE_WEBHOOK_URL', 'https://hooks.slack.com/services/T00000000/B00000000/XXXXXXXXXXXXXXXXXXXXXXXX');
```

Slack will display the JSON payload. For formatted messages, use a middleware that transforms the payload into Slack's Block Kit format.

### Discord (Webhook URL)

1. Server Settings → Integrations → Webhooks → New Webhook
2. Copy the webhook URL
3. Set in config:

```php
define('RATE_UPDATE_WEBHOOK_URL', 'https://discord.com/api/webhooks/123456789/abcdefg');
```

> **Note:** Discord expects a `content` field for plain text. You may need a proxy/middleware to transform the payload, or use Zapier/n8n as an intermediary.

### Zapier (Catch Hook)

1. Create a Zap with "Webhooks by Zapier" trigger → "Catch Hook"
2. Copy the webhook URL (e.g., `https://hooks.zapier.com/hooks/catch/123456/abcdef/`)
3. Set in config:

```php
define('RATE_UPDATE_WEBHOOK_URL', 'https://hooks.zapier.com/hooks/catch/123456/abcdef/');
```

Zapier will parse the JSON fields automatically, allowing you to route data to 5,000+ apps.

### IFTTT (Webhook Trigger)

1. Go to [IFTTT Webhooks](https://ifttt.com/maker_webhooks) → Documentation
2. Use the URL: `https://maker.ifttt.com/trigger/{event}/json/with/key/{key}`
3. Set in config:

```php
define('RATE_UPDATE_WEBHOOK_URL', 'https://maker.ifttt.com/trigger/rate_update/json/with/key/YOUR_KEY');
```

## Telegram Bot Alerts

Telegram alerts are sent via the Bot API, not webhooks.

### Setup

1. Create a bot via [@BotFather](https://t.me/BotFather)
2. Get the bot token
3. Get your chat ID (send a message to the bot, then check `https://api.telegram.org/bot{token}/getUpdates`)
4. Configure in `config.php`:

```php
define('ALERT_TELEGRAM_BOT_TOKEN', '123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11');
define('ALERT_TELEGRAM_CHAT_ID', '123456789');
```

Or configure per-alert via `channel_config`:

```json
{
    "bot_token": "123456:ABC-DEF...",
    "chat_id": "123456789"
}
```

### Message Format

Messages are sent as HTML-formatted text:

```
Currency Alert

Currency: USD
Condition: above 33.00
Sell Rate: 33.50
Buy Rate: 33.25
Last Update: 2024-02-14 10:30:00

Cybokron Exchange Rate Tracker
```

## Email Alerts

### Configuration

```php
define('ALERT_EMAIL_FROM', 'alerts@your-domain.com');
define('ALERT_EMAIL_TO', 'you@example.com');   // default recipient
define('ALERT_COOLDOWN_MINUTES', 60);           // min minutes between triggers
```

Per-alert override via `channel_config`:

```json
{
    "email": "specific-recipient@example.com"
}
```

Email is sent using PHP's `mail()` function. For production, configure your server's MTA (Postfix, SendGrid, etc.).

## Alert Condition Types

| Type | Trigger Condition | Example |
|------|-------------------|---------|
| `above` | Sell rate >= threshold | "Alert me when USD goes above 33.00" |
| `below` | Sell rate <= threshold | "Alert me when EUR drops below 35.00" |
| `change_pct` | \|daily change %\| >= threshold | "Alert me when gold moves more than 2%" |

## Cooldown

Alerts have a configurable cooldown to prevent notification spam:

- **Default:** 60 minutes (`ALERT_COOLDOWN_MINUTES`)
- After an alert triggers, it will not trigger again until the cooldown period passes
- Tracked via `alerts.last_triggered_at` column
