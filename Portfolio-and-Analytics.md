# Portfolio and Analytics

The portfolio system lets users track their currency and precious metal investments with groups, tags, goals, and performance analytics.

## Portfolio CRUD

### Adding Items

Items are added via the portfolio UI or API with:
- **Currency code** (required) — from the `currencies` table
- **Amount** (required) — quantity purchased
- **Buy rate** (required) — purchase rate in TRY
- **Buy date** (required) — purchase date
- **Bank** (optional) — bank where purchased
- **Group** (optional) — portfolio group
- **Notes** (optional) — free-text notes (max 500 chars)

### Editing Items

All fields can be updated. Tags can be added/removed independently.

### Soft Delete and Restore

Items use soft-delete (`deleted_at` column). Deleted items:
- Are excluded from summaries and calculations
- Can be restored from the portfolio UI
- Are permanently removed only by direct database cleanup

## Groups

Groups organize portfolio items into categories (e.g., "Safe Haven", "High Risk", "Savings").

| Feature | Description |
|---------|-------------|
| Name | Display name (max 100 chars) |
| Slug | Auto-generated URL-safe identifier |
| Color | Hex color code (default: `#3b82f6`) |
| Icon | Optional emoji icon |
| Scope | Per-user (linked via `user_id`) |

Groups are managed from the portfolio sidebar.

## Tags

Tags provide a flexible, many-to-many labeling system.

| Feature | Description |
|---------|-------------|
| Name | Display name (max 50 chars) |
| Slug | Auto-generated URL-safe identifier |
| Color | Hex color code (default: `#8b5cf6`) |
| Scope | Per-user |

Items can have multiple tags. Tags are managed inline from the portfolio item edit view.

**Database:** `portfolio_tags` + `portfolio_tag_items` (junction table)

## Goals

Goals track progress toward savings targets.

### Goal Properties

| Field | Description |
|-------|-------------|
| `name` | Goal name (e.g., "Emergency Fund") |
| `target_value` | Target amount in TRY |
| `target_type` | Goal type (default: `value`) |
| `target_currency` | Optional currency filter |
| `bank_slug` | Optional bank filter |
| `is_favorite` | Pin to dashboard |
| `goal_deadline` | Target date |

### Goal Sources

Each goal can draw from multiple sources:

| Source Type | Description |
|-------------|-------------|
| `group` | Include all items in a portfolio group |
| `tag` | Include all items with a specific tag |
| `item` | Include a specific portfolio item |

Sources are stored in `portfolio_goal_sources` table.

### Progress Calculation

Progress is computed by summing the current TRY value of all linked portfolio items and comparing to the target:

```
percent = (current_value / target_value) * 100
```

### Period Filtering

Goals support these time periods for performance analysis:

| Period Code | Description |
|-------------|-------------|
| `7d` | Last 7 days |
| `14d` | Last 14 days |
| `1m` | Last 1 month |
| `3m` | Last 3 months |
| `6m` | Last 6 months |
| `9m` | Last 9 months |
| `1y` | Last 1 year |
| custom | Custom date range (`start` + `end`) |

### Date Modes for Percent Goals

| Mode | Description |
|------|-------------|
| `all` | Consider all history |
| `range` | Custom date range |
| `since_first` | Since first purchase |
| `weighted` | Time-weighted calculation |

## CAGR Calculation

The `PortfolioAnalytics` class (`includes/PortfolioAnalytics.php`) computes the Compound Annual Growth Rate:

```
CAGR = ((End Value / Start Value) ^ (1 / Years)) - 1
```

Where:
- **End Value** = current portfolio value in TRY
- **Start Value** = total cost basis in TRY
- **Years** = time elapsed from earliest buy date to today

## CSV Export

The portfolio can be exported to CSV via `portfolio_export.php`:

### Export Columns

| Column | Description |
|--------|-------------|
| Currency | Currency code |
| Group | Group name |
| Tags | Comma-separated tag names |
| Amount | Quantity |
| Buy Rate | Purchase rate |
| Buy Date | Purchase date |
| Current Rate | Latest rate |
| Cost (TRY) | Total cost |
| Value (TRY) | Current value |
| P/L % | Profit/loss percentage |
| Notes | User notes |

### Security

- CSV output includes a UTF-8 BOM for Excel compatibility
- Cell values are sanitized against CSV formula injection (prefixes like `=`, `+`, `-`, `@` are escaped)

## Dashboard Widgets

The portfolio dashboard includes:

- **Summary cards** — Total cost, current value, profit/loss, profit %
- **Holdings table** — All items with real-time P/L calculations
- **Group breakdown** — Value distribution by group
- **Goal progress bars** — Favorite goals with percentage complete
- **Period selector** — Filter analytics by time range
