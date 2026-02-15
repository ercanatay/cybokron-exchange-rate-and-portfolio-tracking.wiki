# Admin Dashboard Guide

The admin panel (`/admin.php`) is accessible only to users with the `admin` role. It provides centralized management of all system components.

## Accessing the Admin Panel

1. Log in with an admin account
2. Click "Admin" in the navigation menu
3. Or navigate directly to `/admin.php`

Non-admin users receive a 403 Forbidden response.

## Bank Management

### Activating/Deactivating Banks

The admin panel shows all registered banks with their status. Toggle a bank's `is_active` flag to enable or disable scraping:

| Column | Description |
|--------|-------------|
| Name | Bank display name |
| Slug | URL-safe identifier |
| Scraper | PHP class name |
| Status | Active (green) / Inactive (gray) |
| Last Scraped | Timestamp of last successful scrape |
| Action | Activate/Deactivate button |

When a bank is deactivated:
- It is skipped during cron scraping
- Its rates remain in the database but are not updated
- It is excluded from the dashboard display

## Currency Management

Toggle currencies on or off. Deactivated currencies:
- Are excluded from scraping results
- Are hidden from the dashboard
- Are not available for new portfolio items

| Column | Description |
|--------|-------------|
| Code | ISO currency code |
| Currency | Localized name |
| Type | `fiat`, `precious_metal`, or `crypto` |
| Status | Active/Inactive |

## Homepage Rate Controls

### Visibility Toggle

Each rate row (bank + currency combination) can be shown or hidden on the homepage:

- `show_on_homepage = 1` → visible
- `show_on_homepage = 0` → hidden

### Display Order

Rates can be reordered via drag-and-drop in the admin panel. The `display_order` column controls the sort order (0 = default).

### Default Bank

The system uses the first active bank as the default for dashboard display. Admin can change which bank's rates appear first.

## Widget Layout

The admin panel organizes content into cards:

1. **System Overview** — Version, PHP version, database status
2. **Banks** — Enable/disable banks
3. **Homepage Rates** — Visibility and ordering
4. **Currencies** — Enable/disable currencies
5. **Users** — User list with roles
6. **OpenRouter AI Settings** — API key and model configuration
7. **System Configuration** — Read-only view of key config values
8. **SEO Settings** — noindex toggle
9. **Data Retention** — History cleanup period
10. **Cache Management** — Clear cached data

## User Management

The admin panel displays all registered users:

| Column | Description |
|--------|-------------|
| ID | User ID |
| Username | Login name |
| Role | `admin` or `user` |
| Status | Active/Inactive |
| Created | Registration date |

> **Note:** User creation and password changes are currently done via CLI or direct database operations. See [SETUP.md](https://github.com/ercanatay/cybokron-exchange-rate-and-portfolio-tracking/blob/main/SETUP.md) for details.

## OpenRouter AI Settings

From the admin panel, you can configure:

- **API Key** — Stored securely in the database (overrides `config.php`)
- **Model** — Change the AI model without editing config files (e.g., `z-ai/glm-5`)
- **Status** — Shows whether the API key is configured and its source (DB or config file)

Changes take effect immediately without restarting the application.

## System Health Panel

The System Configuration card shows key settings in read-only mode:

- Application version
- PHP version
- Database connection status
- Active banks count
- Active currencies count
- Self-healing status
- OpenRouter status
- Last rate update time
- Last update check time

## Observability Panel

The Observability page (`/observability.php`) provides deeper monitoring:

### Scrape Logs

- View recent scrape results for all banks
- Filter by bank, status (success/error/warning)
- See duration, rates count, and table change indicators
- Identify failing scrapers at a glance

### Success Rates

- Per-bank success rate over configurable time windows
- Visual indicators for healthy (green), degraded (yellow), and failing (red) scrapers

### Self-Healing History

- View active repair configs
- See repair log entries with step-by-step details
- Deactivate repair configs manually
- Trigger manual repairs

### Live Repair Tracker

- Select a bank and start a live repair
- Watch each pipeline step execute in real-time via SSE
- See success/failure status for each step

## Cache Management

The admin can clear various caches:

- Rate cache (forces fresh data on next page load)
- Locale cache (reloads translation files)
- Session data cleanup

## SEO Settings

### noindex Toggle

Control whether search engines index the site:

- **Enabled:** Adds `<meta name="robots" content="noindex, nofollow">` to all pages
- **Disabled:** Site is visible to search engines

Stored in the `settings` table with key `noindex`.

### SEO Meta Descriptions

Each page has a localized meta description defined in the locale files under the `seo.*` prefix:

| Key | Page |
|-----|------|
| `seo.index_description` | Dashboard |
| `seo.portfolio_description` | Portfolio |
| `seo.admin_description` | Admin panel |
| `seo.observability_description` | Observability |
| `seo.login_description` | Login page |
| `seo.openrouter_description` | OpenRouter panel |

## Data Retention

Configure how long rate history data is kept:

- Set the retention period in months/years
- The `cleanup_rate_history.php` cron job automatically purges old records
- Default: 365 days (configurable via `RATE_HISTORY_RETENTION_DAYS`)
- Admin panel setting overrides the config file value
