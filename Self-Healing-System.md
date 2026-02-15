# Self-Healing System

The self-healing system automatically detects when a bank's website structure changes and generates new parsing configurations using AI, without manual intervention.

## Overview

When a bank redesigns their exchange rate page, the scraper's XPath selectors break and rates drop to zero. The self-healing pipeline detects this and:

1. Fetches the new page HTML
2. Computes a hash of the table structure
3. Checks cooldown to avoid redundant repairs
4. Sends the HTML to OpenRouter AI to generate new parsing rules
5. Validates the generated configuration
6. Saves the config to the database
7. Commits the change to GitHub

## Pipeline Architecture

```
┌─────────────┐
│ Cron scrape  │  ← rates < minimum threshold
│ detects drop │
└──────┬──────┘
       ▼
┌──────────────┐     ┌────────────────┐
│ ScraperAuto  │────▶│ 1. Fetch HTML  │
│ Repair.run() │     └───────┬────────┘
└──────────────┘             ▼
                     ┌────────────────┐
                     │ 2. Hash table  │ ← compare with banks.table_hash
                     └───────┬────────┘
                             ▼
                     ┌────────────────┐
                     │ 3. Cooldown    │ ← skip if same hash repaired recently
                     │    check       │
                     └───────┬────────┘
                             ▼
                     ┌────────────────┐
                     │ 4. AI generate │ ← OpenRouter API call
                     │    config      │
                     └───────┬────────┘
                             ▼
                     ┌────────────────┐
                     │ 5. Validate    │ ← test config against HTML
                     │    config      │
                     └───────┬────────┘
                             ▼
                     ┌────────────────┐
                     │ 6. Save config │ ← repair_configs table
                     └───────┬────────┘
                             ▼
                     ┌────────────────┐
                     │ 7. GitHub      │ ← auto-commit via API
                     │    commit      │
                     └────────────────┘
```

## Key Class: `ScraperAutoRepair`

Located at `includes/ScraperAutoRepair.php`.

### Main Method

```php
public function attemptRepair(
    string $html,
    string $oldHash,
    string $newHash,
    array $currencyCodes
): ?array
```

**Returns:**
```php
// Success: parsed rates
[
    ['code' => 'USD', 'buy' => 32.45, 'sell' => 32.51, 'change' => null],
    ['code' => 'EUR', 'buy' => 35.02, 'sell' => 35.10, 'change' => null],
]

// Failure/skip: null
```

### Pipeline Steps

| Step | Description | Failure Behavior |
|------|-------------|-----------------|
| `check_enabled` | Verify self-healing is enabled | Abort pipeline |
| `cooldown_check` | Check if same hash was repaired recently | Skip (return `null`) |
| `generate_config` | Call OpenRouter AI to generate XPath config | Abort pipeline |
| `validate_config` | Test generated config against HTML | Abort pipeline |
| `save_config` | Write to `repair_configs` table | Abort pipeline |
| `github_commit` | Commit repair config to GitHub | Log warning (non-fatal) |
| `pipeline_complete` | Final success log with duration and rate count | End pipeline |

`fetch_html` is executed by the caller (`Scraper::run()` or `api_repair_stream.php`) before `attemptRepair()`.

## Cooldown Mechanism

The system uses a hash-based cooldown to prevent redundant AI calls:

- When a repair runs, the table hash is recorded in `repair_configs.table_hash`
- Before running another repair, the system checks if an active config exists for that hash
- If a config exists and was created within `SELF_HEALING_COOLDOWN_SECONDS` (default: 3600), the repair is skipped
- The OpenRouter AI also has its own cooldown: `OPENROUTER_AI_COOLDOWN_SECONDS` (default: 21600 = 6 hours)

## OpenRouter AI Integration

The AI receives a structured prompt with:
- Truncated HTML of the bank's rate page
- List of known currency codes
- Instructions to return XPath selectors and column mappings

**Model:** Configurable via `OPENROUTER_MODEL` (default: `z-ai/glm-5`)

**Cost Controls:**
| Config | Default | Description |
|--------|---------|-------------|
| `OPENROUTER_AI_MAX_INPUT_CHARS` | 12,000 | Max HTML chars sent to AI |
| `OPENROUTER_AI_MAX_ROWS` | 160 | Max table rows sent |
| `OPENROUTER_AI_MAX_TOKENS` | 600 | Max response tokens |
| `OPENROUTER_AI_TIMEOUT_SECONDS` | 25 | API timeout |

**Generated Config Structure:**
```json
{
    "xpath_rows": "//table[@class='rates']//tbody//tr",
    "columns": {
        "currency": 0,
        "buy": 1,
        "sell": 2
    },
    "currency_map": {
        "Amerikan Doları": "USD",
        "Euro": "EUR",
        "İngiliz Sterlini": "GBP"
    },
    "number_format": "turkish",
    "skip_header_rows": 1
}
```

## Database Tables

### `repair_configs`
Stores AI-generated parsing configurations. Each row represents one repair attempt. Only one config per bank is active at a time (`is_active = 1`).

### `repair_logs`
Step-by-step execution logs. Each pipeline run generates 7+ log entries (one per step). Useful for debugging failed repairs.

## GitHub Auto-Commit

When a repair succeeds, the system commits the new config to GitHub using the API:

- **Class:** `GitHubIntegration` (`includes/GitHubIntegration.php`)
- **Config:** `GITHUB_API_TOKEN` (Personal Access Token with `repo` scope)
- **Branch:** `GITHUB_BRANCH` (default: `main`)
- The commit message includes bank name and rates count

If `GITHUB_API_TOKEN` is not set, the commit step is skipped (non-fatal).

## SSE Live Repair Tracker

The admin panel includes a live repair UI at `api_repair_stream.php`:

- Uses Server-Sent Events (SSE) for real-time progress
- Admin selects a bank and clicks "Start Repair"
- Each pipeline step emits an SSE event with status and duration
- Rate limit: 5 repairs per minute per session

**Example SSE output:**
```
event: step
data: {"step":"fetch_html","status":"success","message":"Fetched 45KB","duration_ms":1200}

event: step
data: {"step":"generate_config","status":"in_progress","message":"Calling OpenRouter AI..."}

event: step
data: {"step":"generate_config","status":"success","message":"Config generated","duration_ms":3500}

event: complete
data: {"status":"success","rates_count":15,"message":"Repair completed"}
```

## Configuration Constants

| Constant | Default | Description |
|----------|---------|-------------|
| `SELF_HEALING_ENABLED` | `true` | Master switch for auto-repair |
| `SELF_HEALING_COOLDOWN_SECONDS` | `3600` | Min seconds between repairs per bank |
| `SELF_HEALING_MAX_RETRIES` | `2` | Max repair retries per table change |
| `OPENROUTER_AI_REPAIR_ENABLED` | `true` | Enable AI-powered rate recovery |
| `OPENROUTER_API_KEY` | `''` | OpenRouter API key |
| `OPENROUTER_MODEL` | `'z-ai/glm-5'` | AI model to use |
| `OPENROUTER_API_URL` | `'https://openrouter.ai/api/v1/chat/completions'` | API endpoint |
| `OPENROUTER_AI_COOLDOWN_SECONDS` | `21600` | AI cooldown (6 hours) |
| `GITHUB_API_TOKEN` | `''` | GitHub PAT for auto-commit |
