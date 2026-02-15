# Architecture Overview

## System Component Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Cybokron System                              │
│                                                                     │
│  ┌──────────┐    ┌──────────────┐    ┌────────────┐                │
│  │  Cron    │───▶│   Scraper    │───▶│  Database  │                │
│  │  Jobs    │    │   Engine     │    │  (MySQL)   │                │
│  └──────────┘    └──────┬───────┘    └─────┬──────┘                │
│                         │                  │                        │
│                  ┌──────▼───────┐    ┌─────▼──────┐                │
│                  │ Self-Healing │    │    API      │                │
│                  │  Pipeline    │    │  (REST)     │                │
│                  └──────────────┘    └─────┬──────┘                │
│                                            │                        │
│                                      ┌─────▼──────┐                │
│                                      │  Dashboard  │                │
│                                      │  (PHP/HTML) │                │
│                                      └─────────────┘                │
└─────────────────────────────────────────────────────────────────────┘
```

## Data Flow

1. **Cron Scheduler** (`cron/update_rates.php`) triggers rate scraping every 15 minutes during market hours (Mon-Fri, 09:00-18:00)
2. **Scraper Engine** (`includes/Scraper.php`) fetches bank websites, parses HTML/XML, extracts rates
3. **Self-Healing Pipeline** (`includes/ScraperAutoRepair.php`) detects structure changes and generates new parsing configs via OpenRouter AI
4. **Database** stores current rates (`rates`), historical snapshots (`rate_history`), and scrape logs (`scrape_logs`)
5. **REST API** (`api.php`) serves rate data, portfolio operations, and alert management
6. **Dashboard** (`index.php`) renders a real-time comparison table with bank-by-bank rates
7. **Webhooks** (`includes/WebhookDispatcher.php`) notify external services on rate updates
8. **Alert Checker** (`cron/check_alerts.php`) evaluates price alerts and sends notifications

## Directory Structure

```
cybokron-exchange-rate-and-portfolio-tracking/
├── banks/                    # Bank-specific scraper classes
│   ├── DunyaKatilim.php     #   Dunya Katilim (HTML table parser)
│   ├── TCMB.php             #   Central Bank of Turkey (XML parser)
│   └── DovizComScraper.php  #   Generic scraper for kur.doviz.com banks
├── includes/                 # Core application classes
│   ├── helpers.php           #   Bootstrap, auth, locale, utility functions
│   ├── Scraper.php           #   Abstract base scraper class
│   ├── ScraperAutoRepair.php #   Self-healing auto-repair pipeline
│   ├── OpenRouterRateRepair.php # OpenRouter AI rate recovery
│   ├── GitHubIntegration.php #   GitHub API for auto-commit
│   ├── Database.php          #   PDO database wrapper (singleton)
│   ├── Auth.php              #   Session-based authentication
│   ├── Portfolio.php         #   Portfolio CRUD, groups, tags, goals
│   ├── PortfolioAnalytics.php #  CAGR and period analytics
│   ├── AlertChecker.php      #   Alert evaluation and notification
│   ├── WebhookDispatcher.php #   Webhook delivery
│   ├── Updater.php           #   Self-update from GitHub releases
│   └── header.php            #   Shared HTML header/navigation
├── cron/                     # Scheduled tasks
│   ├── update_rates.php      #   Scrape all active banks
│   ├── check_alerts.php      #   Evaluate and send alerts
│   ├── cleanup_rate_history.php # Purge old history records
│   └── self_update.php       #   Check for app updates
├── database/                 # Schema and migrations
│   ├── database.sql          #   Complete schema (fresh install)
│   ├── migrations/           #   Incremental SQL migrations
│   ├── migrator.php          #   Migration runner
│   └── migrate.php           #   CLI entry point
├── locales/                  # Translation files
│   ├── tr.php                #   Turkish
│   ├── en.php                #   English
│   ├── ar.php                #   Arabic
│   ├── de.php                #   German
│   └── fr.php                #   French
├── assets/                   # CSS, JS, images
├── repairs/                  # Auto-repair related files
├── scripts/                  # Utility scripts
├── tests/                    # Test suite
├── docs/                     # Additional documentation assets
├── index.php                 # Main dashboard
├── portfolio.php             # Portfolio management UI
├── admin.php                 # Admin panel
├── observability.php         # Scrape logs and system health
├── openrouter.php            # OpenRouter AI management panel
├── api.php                   # REST API endpoint
├── api_repair_stream.php     # SSE endpoint for live repair tracking
├── login.php                 # Authentication page
├── logout.php                # Session termination
├── portfolio_export.php      # CSV export
├── config.sample.php         # Configuration template
├── config.docker.php         # Docker-specific configuration
├── database.sql              # Complete database schema
└── docker-compose.yml        # Docker Compose setup
```

## Key Classes and Responsibilities

| Class | File | Responsibility |
|-------|------|---------------|
| `Scraper` | `includes/Scraper.php` | Abstract base class for all bank scrapers. Handles HTTP fetching, DOM parsing, rate saving, change detection, and self-healing triggers. |
| `ScraperAutoRepair` | `includes/ScraperAutoRepair.php` | Orchestrates the self-healing pipeline: detect table changes, generate new parsing configs via AI, validate, save, and commit to GitHub. |
| `OpenRouterRateRepair` | `includes/OpenRouterRateRepair.php` | Communicates with OpenRouter AI to extract exchange rates from raw HTML when standard parsing fails. |
| `Database` | `includes/Database.php` | PDO singleton wrapper with prepared statement caching, query/insert/update/upsert helpers, and SQL identifier validation. |
| `Auth` | `includes/Auth.php` | Session-based authentication with login, logout, role checking (admin/user). |
| `Portfolio` | `includes/Portfolio.php` | Full portfolio CRUD: add, edit, soft-delete, restore items. Group and tag management. Goal tracking with multiple source types. |
| `PortfolioAnalytics` | `includes/PortfolioAnalytics.php` | CAGR calculation and period-based performance analysis. |
| `AlertChecker` | `includes/AlertChecker.php` | Evaluates price alerts against current rates and dispatches notifications via email, Telegram, or webhook. |
| `WebhookDispatcher` | `includes/WebhookDispatcher.php` | Sends rate update payloads to configured webhook URLs (Slack, Discord, Zapier, etc.). |
| `GitHubIntegration` | `includes/GitHubIntegration.php` | Creates commits on GitHub when self-healing generates new repair configs. |
| `Updater` | `includes/Updater.php` | Checks GitHub releases for updates, downloads, verifies signatures, and applies updates. |

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | PHP 8.1+ |
| Database | MySQL 8.0+ / MariaDB 10.6+ |
| Web Server | Apache with mod_rewrite (or Nginx) |
| Frontend | Vanilla JS, CSS3, Chart.js |
| AI Integration | OpenRouter API (GPT-4o, GLM-5, etc.) |
| Containerization | Docker + Docker Compose |
| Version Control | Git + GitHub (auto-commit for repairs) |
