# Configuration Reference

All configuration is defined in `config.php` (copied from `config.sample.php`). Docker deployments use `config.docker.php` which reads from environment variables.

## Database

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `DB_HOST` | string | `'localhost'` | MySQL server hostname |
| `DB_NAME` | string | `'cybokron'` | Database name |
| `DB_USER` | string | `'cybokron_app'` | Database user |
| `DB_PASS` | string | `'change_me_strong_password'` | Database password |
| `DB_CHARSET` | string | `'utf8mb4'` | Character encoding |
| `DB_PERSISTENT` | bool | `false` | Enable persistent connections |

## Application

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `APP_NAME` | string | `'Cybokron Exchange Rate & Portfolio Tracking'` | Application title |
| `APP_URL` | string | `'http://localhost/cybokron'` | Base URL |
| `APP_TIMEZONE` | string | `'Europe/Istanbul'` | Default timezone |
| `APP_DEBUG` | bool | `false` | Debug mode (disable in production) |
| `LOG_ENABLED` | bool | `true` | Application logging |
| `LOG_FILE` | string | `'../cybokron-logs/cybokron.log'` | Log file path |

## Locale

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `DEFAULT_LOCALE` | string | `'tr'` | Default language |
| `FALLBACK_LOCALE` | string | `'en'` | Fallback when translation missing |
| `AVAILABLE_LOCALES` | array | `['tr','en','ar','de','fr']` | Enabled languages |

## Security

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `ENABLE_SECURITY_HEADERS` | bool | `true` | Enable CSP, HSTS, etc. |
| `CSP_POLICY` | string | (strict default) | Content Security Policy |
| `HSTS_MAX_AGE_SECONDS` | int | `31536000` | HSTS max-age (1 year) |

## Scraping

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `SCRAPE_TIMEOUT` | int | `30` | HTTP timeout in seconds |
| `SCRAPE_USER_AGENT` | string | `'Cybokron/1.0'` | User-Agent header |
| `SCRAPE_RETRY_COUNT` | int | `3` | Retry attempts on failure |
| `SCRAPE_RETRY_DELAY` | int | `5` | Seconds between retries |
| `SCRAPE_ALLOWED_HOSTS` | array | (see below) | Whitelisted scraping hosts |
| `$ACTIVE_BANKS` | array | `['DunyaKatilim','TCMB','IsBank']` | Bank classes to activate |

Default allowed hosts:
```php
['dunyakatilim.com.tr', 'www.dunyakatilim.com.tr', 'www.tcmb.gov.tr', 'tcmb.gov.tr', 'kur.doviz.com', 'doviz.com']
```

## Market Hours

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `UPDATE_INTERVAL_MINUTES` | int | `15` | Scrape frequency |
| `MARKET_OPEN_HOUR` | int | `9` | Market open (24h format) |
| `MARKET_CLOSE_HOUR` | int | `18` | Market close |
| `MARKET_DAYS` | array | `[1,2,3,4,5]` | Active days (1=Mon, 5=Fri) |

## OpenRouter AI

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `OPENROUTER_AI_REPAIR_ENABLED` | bool | `true` | Enable AI rate recovery |
| `OPENROUTER_API_KEY` | string | `''` | API key from openrouter.ai |
| `OPENROUTER_MODEL` | string | `'z-ai/glm-5'` | AI model |
| `OPENROUTER_API_URL` | string | `'https://openrouter.ai/api/v1/chat/completions'` | Endpoint |
| `OPENROUTER_ALLOWED_HOSTS` | array | `['openrouter.ai']` | Allowed API hosts |
| `OPENROUTER_MIN_EXPECTED_RATES` | int | `8` | Min rates to trigger AI |
| `OPENROUTER_AI_COOLDOWN_SECONDS` | int | `21600` | Cooldown (6 hours) |
| `OPENROUTER_AI_MAX_INPUT_CHARS` | int | `12000` | Max HTML chars to AI |
| `OPENROUTER_AI_MAX_ROWS` | int | `160` | Max table rows to AI |
| `OPENROUTER_AI_MAX_TOKENS` | int | `600` | Max response tokens |
| `OPENROUTER_AI_TIMEOUT_SECONDS` | int | `25` | API timeout |

## Self-Healing

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `SELF_HEALING_ENABLED` | bool | `true` | Enable auto-repair |
| `SELF_HEALING_COOLDOWN_SECONDS` | int | `3600` | Min seconds between repairs |
| `SELF_HEALING_MAX_RETRIES` | int | `2` | Max retries per change |

## API Limits

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `API_ALLOW_CORS` | bool | `false` | Enable CORS |
| `API_ALLOWED_ORIGINS` | array | `[]` | Allowed CORS origins |
| `API_REQUIRE_CSRF` | bool | `true` | CSRF for write ops |
| `API_MAX_BODY_BYTES` | int | `32768` | Max request body (32 KB) |
| `API_READ_RATE_LIMIT` | int | `120` | Read requests per window |
| `API_READ_RATE_WINDOW_SECONDS` | int | `60` | Read rate window |
| `API_WRITE_RATE_LIMIT` | int | `30` | Write requests per window |
| `API_WRITE_RATE_WINDOW_SECONDS` | int | `60` | Write rate window |
| `API_JSON_PRETTY_PRINT` | bool | `false` | Pretty-print JSON |

## Authentication

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `AUTH_REQUIRE_PORTFOLIO` | bool | `true` | Require auth for portfolio |
| `AUTH_BASIC_USER` | string | `'admin'` | Basic Auth username |
| `AUTH_BASIC_PASSWORD_HASH` | string | `''` | bcrypt password hash |
| `LOGIN_RATE_LIMIT` | int | `5` | Max login attempts per window |
| `LOGIN_RATE_WINDOW_SECONDS` | int | `300` | Login rate window (5 min) |
| `TURNSTILE_ENABLED` | bool | `false` | Cloudflare Turnstile CAPTCHA |
| `TURNSTILE_SITE_KEY` | string | `''` | Turnstile site key |
| `TURNSTILE_SECRET_KEY` | string | `''` | Turnstile secret key |

Generate a bcrypt hash:
```bash
php -r "echo password_hash('your-password', PASSWORD_DEFAULT), PHP_EOL;"
```

## Alerts

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `ALERT_EMAIL_FROM` | string | `'noreply@localhost'` | From address |
| `ALERT_EMAIL_TO` | string | `''` | Default recipient |
| `ALERT_COOLDOWN_MINUTES` | int | `60` | Min minutes between triggers |
| `ALERT_TELEGRAM_BOT_TOKEN` | string | `''` | Telegram bot token |
| `ALERT_TELEGRAM_CHAT_ID` | string | `''` | Telegram chat ID |
| `ALERT_WEBHOOK_URL` | string | `''` | Default webhook URL |

## Webhooks

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `RATE_UPDATE_WEBHOOK_URL` | string | `''` | Single webhook URL |
| `RATE_UPDATE_WEBHOOK_URLS` | array | `[]` | Multiple webhook URLs |

## GitHub / Auto-Update

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `GITHUB_REPO` | string | `'ercanatay/cybokron-...'` | Repository identifier |
| `GITHUB_BRANCH` | string | `'main'` | Branch to track |
| `GITHUB_API_TOKEN` | string | `''` | PAT for auto-commit |
| `AUTO_UPDATE` | bool | `false` | Enable auto-updates |
| `ENFORCE_CLI_CRON` | bool | `true` | Block web cron execution |
| `BACKUP_DIR` | string | `'../cybokron-backups'` | Backup directory |
| `UPDATE_REQUIRE_SIGNATURE` | bool | `true` | Require signed updates |
| `UPDATE_ALLOWED_HOSTS` | array | (GitHub domains) | Whitelisted update hosts |

## Data Retention

| Constant | Type | Default | Description |
|----------|------|---------|-------------|
| `RATE_HISTORY_RETENTION_DAYS` | int | `365` | Days to keep rate history |

Can also be set via Admin Panel > Data Retention (stored in `settings` table as `rate_history_retention_days`).

## Display

| Variable | Type | Default | Description |
|----------|------|---------|-------------|
| `$DISPLAY_CURRENCIES` | array | `['USD','EUR','GBP','XAU']` | Currencies on dashboard (empty = all) |

## Docker Environment Variables

When using `config.docker.php`, all constants can be overridden via environment variables:

```yaml
# docker-compose.yml
environment:
  DB_HOST: db
  DB_NAME: cybokron
  DB_USER: cybokron
  DB_PASS: cybokron_secret
  APP_URL: http://localhost:8080
```

## Admin Panel Settings

Some settings can be changed from the Admin Panel without editing `config.php`:

| Setting | Admin Panel Location | Database Key |
|---------|---------------------|-------------|
| OpenRouter API Key | Admin > OpenRouter Settings | `openrouter_api_key` |
| OpenRouter Model | Admin > OpenRouter Settings | `openrouter_model` |
| Data Retention | Admin > Data Retention | `rate_history_retention_days` |
| SEO noindex | Admin > SEO Settings | `noindex` |
| Rate Display Order | Admin > Homepage Rates | `rates.display_order` |
| Rate Visibility | Admin > Homepage Rates | `rates.show_on_homepage` |
