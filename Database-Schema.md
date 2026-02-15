# Database Schema

Cybokron uses MySQL 8.0+ (or MariaDB 10.6+) with the `utf8mb4` character set. The complete schema is in `database/database.sql` for fresh installs; incremental changes are managed through migration files in `database/migrations/`.

## Entity Relationship Diagram

```
┌──────────┐       ┌──────────────┐       ┌────────────┐
│  users   │       │    banks     │       │ currencies │
│──────────│       │──────────────│       │────────────│
│ id (PK)  │◄──┐   │ id (PK)      │   ┌──▶│ id (PK)    │
│ username │   │   │ slug (UQ)    │   │   │ code (UQ)  │
│ role     │   │   │ scraper_class│   │   │ type       │
└──────────┘   │   │ table_hash   │   │   └────────────┘
    │          │   └──────┬───────┘   │        │
    │          │          │           │        │
    ▼          │          ▼           │        ▼
┌──────────────┴──┐  ┌────────────┐  │  ┌─────────────┐
│   portfolio     │  │   rates    │──┘  │ rate_history │
│─────────────────│  │────────────│     │─────────────│
│ id (PK)         │  │ bank_id(FK)│     │ bank_id(FK) │
│ user_id (FK)    │  │ cur_id(FK) │     │ cur_id(FK)  │
│ currency_id(FK) │  │ buy_rate   │     │ buy_rate    │
│ bank_id (FK)    │  │ sell_rate  │     │ sell_rate   │
│ group_id (FK)   │  └────────────┘     └─────────────┘
│ deleted_at      │
└────────┬────────┘
         │
    ┌────┴────┐          ┌──────────────┐
    ▼         ▼          │    alerts    │
┌────────┐ ┌──────────┐ │──────────────│
│ groups │ │ tag_items │ │ user_id      │
│────────│ │──────────│ │ currency_code│
│ id(PK) │ │ port_id  │ │ condition    │
│ name   │ │ tag_id   │ │ channel      │
└────────┘ └──────────┘ └──────────────┘
```

## Tables

### users

Stores registered user accounts.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `username` | `varchar(64)` | NOT NULL, UNIQUE | Login name |
| `password_hash` | `varchar(255)` | NOT NULL | bcrypt hash |
| `role` | `enum('admin','user')` | DEFAULT `'user'` | Role-based access |
| `is_active` | `tinyint(1)` | DEFAULT `1` | Account status |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | `datetime` | ON UPDATE CURRENT_TIMESTAMP | |

**Indexes:** `username` (UNIQUE), `idx_active` (`is_active`)

---

### banks

Registered data sources (banks, exchanges).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `name` | `varchar(100)` | NOT NULL | Display name |
| `slug` | `varchar(100)` | NOT NULL, UNIQUE | URL-safe identifier |
| `url` | `varchar(500)` | NOT NULL | Source URL for scraping |
| `scraper_class` | `varchar(100)` | NOT NULL | PHP class name |
| `is_active` | `tinyint(1)` | DEFAULT `1` | Active for scraping |
| `last_scraped_at` | `datetime` | NULL | Last successful scrape |
| `table_hash` | `varchar(64)` | NULL | SHA-256 hash of source table structure |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | `datetime` | ON UPDATE CURRENT_TIMESTAMP | |

**Indexes:** `slug` (UNIQUE), `idx_active` (`is_active`)

---

### currencies

Supported currency and precious metal definitions.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `code` | `varchar(10)` | NOT NULL, UNIQUE | ISO code (e.g., `USD`, `XAU`) |
| `name_tr` | `varchar(100)` | NOT NULL | Turkish name |
| `name_en` | `varchar(100)` | NOT NULL | English name |
| `symbol` | `varchar(10)` | NULL | Display symbol |
| `type` | `enum('fiat','precious_metal','crypto')` | DEFAULT `'fiat'` | Category |
| `decimal_places` | `tinyint unsigned` | DEFAULT `4` | Display precision |
| `is_active` | `tinyint(1)` | DEFAULT `1` | Active status |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `code` (UNIQUE), `idx_type` (`type`)

---

### rates

Current exchange rates (one row per bank-currency pair, upserted on each scrape).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `bigint unsigned` | PK, AUTO_INCREMENT | |
| `bank_id` | `int unsigned` | NOT NULL, FK → banks.id | |
| `currency_id` | `int unsigned` | NOT NULL, FK → currencies.id | |
| `buy_rate` | `decimal(18,6)` | NOT NULL | Buy price in TRY |
| `sell_rate` | `decimal(18,6)` | NOT NULL | Sell price in TRY |
| `change_percent` | `decimal(8,4)` | NULL | Daily change % |
| `show_on_homepage` | `tinyint(1)` | DEFAULT `1` | Visibility on dashboard |
| `display_order` | `int unsigned` | DEFAULT `0` | Custom sort order |
| `scraped_at` | `datetime` | NOT NULL | Scrape timestamp |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `uk_bank_currency` (UNIQUE: `bank_id`, `currency_id`), `idx_scraped`, `idx_homepage`, `idx_display_order`
**Foreign Keys:** `bank_id` → `banks.id` (CASCADE), `currency_id` → `currencies.id` (CASCADE)

---

### rate_history

Historical rate snapshots (append-only, one row per scrape per bank-currency).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `bigint unsigned` | PK, AUTO_INCREMENT | |
| `bank_id` | `int unsigned` | NOT NULL, FK → banks.id | |
| `currency_id` | `int unsigned` | NOT NULL, FK → currencies.id | |
| `buy_rate` | `decimal(18,6)` | NOT NULL | |
| `sell_rate` | `decimal(18,6)` | NOT NULL | |
| `change_percent` | `decimal(8,4)` | NULL | |
| `scraped_at` | `datetime` | NOT NULL | |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_history_lookup` (`bank_id`, `currency_id`, `scraped_at`), `idx_currency_scraped` (`currency_id`, `scraped_at`), `idx_scraped_at`
**Foreign Keys:** `bank_id` → `banks.id` (CASCADE), `currency_id` → `currencies.id` (CASCADE)

---

### settings

Key-value application settings.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `key` | `varchar(100)` | PK | Setting name |
| `value` | `text` | NULL | Setting value |
| `updated_at` | `datetime` | ON UPDATE CURRENT_TIMESTAMP | |

**Known keys:** `app_version`, `last_update_check`, `last_rate_update`, `openrouter_model`, `openrouter_api_key`, `rate_history_retention_days`, `noindex`

---

### alerts

Price alert definitions.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `user_id` | `int unsigned` | NULL | Alert owner (NULL = global) |
| `currency_code` | `varchar(10)` | NOT NULL | Target currency |
| `condition_type` | `enum('above','below','change_pct')` | NOT NULL | Trigger condition |
| `threshold` | `decimal(18,6)` | NOT NULL | Trigger value |
| `channel` | `enum('email','telegram','webhook')` | DEFAULT `'email'` | Notification channel |
| `channel_config` | `text` | NULL | JSON config (webhook URL, bot token, etc.) |
| `is_active` | `tinyint(1)` | DEFAULT `1` | |
| `last_triggered_at` | `datetime` | NULL | Cooldown tracking |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | `datetime` | ON UPDATE CURRENT_TIMESTAMP | |

**Indexes:** `idx_currency_active` (`currency_code`, `is_active`), `idx_alerts_user` (`user_id`)

---

### portfolio_groups

Portfolio grouping (e.g., "Safe Haven", "High Risk").

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `user_id` | `int unsigned` | NULL, FK → users.id | |
| `name` | `varchar(100)` | NOT NULL | Group name |
| `slug` | `varchar(100)` | NOT NULL | URL-safe identifier |
| `color` | `varchar(7)` | DEFAULT `'#3b82f6'` | Hex color |
| `icon` | `varchar(10)` | NULL | Emoji icon |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | `datetime` | ON UPDATE CURRENT_TIMESTAMP | |

**Indexes:** `uq_group_slug_user` (UNIQUE: `slug`, `user_id`), `idx_group_user`
**Foreign Keys:** `user_id` → `users.id` (CASCADE)

---

### portfolio

Individual portfolio entries (currency holdings).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `user_id` | `int unsigned` | NULL, FK → users.id | |
| `currency_id` | `int unsigned` | NOT NULL, FK → currencies.id | |
| `bank_id` | `int unsigned` | NULL, FK → banks.id | |
| `group_id` | `int unsigned` | NULL, FK → portfolio_groups.id | |
| `amount` | `decimal(18,6)` | NOT NULL | Quantity held |
| `buy_rate` | `decimal(18,6)` | NOT NULL | Purchase rate |
| `buy_date` | `date` | NOT NULL | Purchase date |
| `notes` | `varchar(500)` | NULL | User notes |
| `deleted_at` | `datetime` | NULL | Soft-delete timestamp |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | `datetime` | ON UPDATE CURRENT_TIMESTAMP | |

**Indexes:** `idx_bank_currency`, `idx_user_id`, `idx_currency`, `idx_buy_date`, `idx_portfolio_group`
**Foreign Keys:** `user_id` → `users.id` (SET NULL), `currency_id` → `currencies.id` (CASCADE), `bank_id` → `banks.id` (SET NULL), `group_id` → `portfolio_groups.id` (SET NULL)

---

### portfolio_tags

Tag definitions for portfolio items.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `user_id` | `int unsigned` | NULL, FK → users.id | |
| `name` | `varchar(50)` | NOT NULL | Tag name |
| `slug` | `varchar(100)` | NOT NULL | URL-safe identifier |
| `color` | `varchar(7)` | DEFAULT `'#8b5cf6'` | Hex color |
| `created_at` | `timestamp` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_portfolio_tags_user`, `idx_portfolio_tags_slug`
**Foreign Keys:** `user_id` → `users.id` (CASCADE)

---

### portfolio_tag_items

Many-to-many junction between portfolio items and tags.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `portfolio_id` | `int unsigned` | NOT NULL, FK → portfolio.id | |
| `tag_id` | `int unsigned` | NOT NULL, FK → portfolio_tags.id | |
| `created_at` | `timestamp` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_portfolio_tag_unique` (UNIQUE: `portfolio_id`, `tag_id`)
**Foreign Keys:** `portfolio_id` → `portfolio.id` (CASCADE), `tag_id` → `portfolio_tags.id` (CASCADE)

---

### portfolio_goals

Savings goal definitions.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `user_id` | `int unsigned` | NULL, FK → users.id | |
| `name` | `varchar(100)` | NOT NULL | Goal name |
| `target_value` | `decimal(18,2)` | NOT NULL | Target value in TRY |
| `target_type` | `varchar(20)` | DEFAULT `'value'` | Goal type |
| `target_currency` | `varchar(10)` | NULL | Currency filter |
| `bank_slug` | `varchar(50)` | NULL | Bank filter |
| `is_favorite` | `tinyint(1) unsigned` | DEFAULT `0` | Favorite flag |
| `percent_date_mode` | `enum('all','range','since_first','weighted')` | NULL | Date mode for percent goals |
| `percent_date_start` | `date` | NULL | Start date (range mode) |
| `percent_date_end` | `date` | NULL | End date (range mode) |
| `percent_period_months` | `int unsigned` | DEFAULT `12` | Period (since_first mode) |
| `goal_deadline` | `date` | NULL | Target deadline |
| `created_at` | `timestamp` | DEFAULT CURRENT_TIMESTAMP | |
| `updated_at` | `timestamp` | ON UPDATE CURRENT_TIMESTAMP | |

**Indexes:** `idx_portfolio_goals_user`, `idx_portfolio_goals_favorite` (`user_id`, `is_favorite`)
**Foreign Keys:** `user_id` → `users.id` (CASCADE)

---

### portfolio_goal_sources

Links goals to their data sources (groups, tags, or individual items).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `goal_id` | `int unsigned` | NOT NULL, FK → portfolio_goals.id | |
| `source_type` | `enum('group','tag','item')` | NOT NULL | Source kind |
| `source_id` | `int unsigned` | NOT NULL | ID of group, tag, or item |
| `created_at` | `timestamp` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_goal_source_unique` (UNIQUE: `goal_id`, `source_type`, `source_id`)
**Foreign Keys:** `goal_id` → `portfolio_goals.id` (CASCADE)

---

### scrape_logs

Scraping execution logs for observability.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `bigint unsigned` | PK, AUTO_INCREMENT | |
| `bank_id` | `int unsigned` | NOT NULL, FK → banks.id | |
| `status` | `enum('success','error','warning')` | NOT NULL | Result |
| `message` | `text` | NULL | Details |
| `rates_count` | `int unsigned` | DEFAULT `0` | Rates extracted |
| `duration_ms` | `int unsigned` | NULL | Execution time |
| `table_changed` | `tinyint(1)` | DEFAULT `0` | Source structure changed |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_bank_status` (`bank_id`, `status`), `idx_created`
**Foreign Keys:** `bank_id` → `banks.id` (CASCADE)

---

### repair_configs

AI-generated parsing configurations for self-healing.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `bank_id` | `int unsigned` | NOT NULL, FK → banks.id | |
| `xpath_rows` | `varchar(500)` | NOT NULL | XPath to table rows |
| `columns` | `json` | NOT NULL | Column index/selector mapping |
| `currency_map` | `json` | NOT NULL | Local name → ISO code mapping |
| `number_format` | `varchar(20)` | DEFAULT `'turkish'` | Number format style |
| `skip_header_rows` | `tinyint unsigned` | DEFAULT `0` | Header rows to skip |
| `table_hash` | `varchar(64)` | NOT NULL | Hash of table structure |
| `is_active` | `tinyint(1)` | DEFAULT `1` | Active config |
| `github_issue_url` | `varchar(500)` | NULL | Related GitHub issue |
| `github_commit_sha` | `varchar(64)` | NULL | Auto-commit SHA |
| `deactivated_at` | `datetime` | NULL | When deactivated |
| `deactivation_reason` | `varchar(500)` | NULL | Why deactivated |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_bank_active` (`bank_id`, `is_active`), `idx_created`
**Foreign Keys:** `bank_id` → `banks.id` (CASCADE)

---

### repair_logs

Step-by-step logs for self-healing pipeline runs.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `bank_id` | `int unsigned` | NOT NULL, FK → banks.id | |
| `step` | `varchar(50)` | NOT NULL | Pipeline step name |
| `status` | `varchar(20)` | NOT NULL | `success`, `error`, `skipped` |
| `message` | `text` | NULL | Step details |
| `duration_ms` | `int unsigned` | NULL | Step execution time |
| `metadata` | `json` | NULL | Extra data |
| `created_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | |

**Indexes:** `idx_bank_created` (`bank_id`, `created_at`), `idx_step_status` (`step`, `status`)
**Foreign Keys:** `bank_id` → `banks.id` (CASCADE)

---

### schema_migrations

Tracks applied database migrations.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | `int unsigned` | PK, AUTO_INCREMENT | |
| `filename` | `varchar(255)` | NOT NULL, UNIQUE | Migration file name |
| `checksum` | `varchar(32)` | NOT NULL | MD5 hash of migration content |
| `applied_at` | `datetime` | DEFAULT CURRENT_TIMESTAMP | When applied |
| `execution_time_ms` | `int unsigned` | DEFAULT `0` | Run duration |

## Migration System

Migrations live in `database/migrations/` and follow the naming convention `NNN_description.sql` (e.g., `007_add_repair_configs_table.sql`).

Run migrations:
```bash
php database/migrate.php
```

The `migrator.php` script:
1. Scans the `migrations/` directory for `.sql` files
2. Compares against `schema_migrations` table to find unapplied ones
3. Executes them in order, recording filename and checksum
4. Skips already-applied migrations (idempotent)
