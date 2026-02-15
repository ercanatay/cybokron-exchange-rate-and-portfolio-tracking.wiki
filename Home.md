# Cybokron Exchange Rate & Portfolio Tracking — Wiki

Welcome to the Cybokron Wiki. This documentation covers the deep technical details that go beyond the project's README and setup guides.

## Quick Links

| Topic | Description |
|-------|-------------|
| [Architecture Overview](Architecture-Overview) | System components, data flow, directory structure |
| [API Reference](API-Reference) | Endpoints, parameters, response formats, curl examples |
| [Database Schema](Database-Schema) | Tables, columns, indexes, relationships |
| [Scraper Development Guide](Scraper-Development-Guide) | Base class API, XPath, adding new banks |
| [Self-Healing System](Self-Healing-System) | Auto-repair pipeline, AI integration, cooldown |
| [Webhook Integration Guide](Webhook-Integration-Guide) | Payload formats, Slack/Discord/Telegram setup |
| [Configuration Reference](Configuration-Reference) | All config constants with types and defaults |
| [Portfolio and Analytics](Portfolio-and-Analytics) | CRUD, goals, tags, CAGR, CSV export |
| [Authentication and RBAC](Authentication-and-RBAC) | Session auth, Basic Auth, roles, CAPTCHA |
| [Localization Guide](Localization-Guide) | Adding languages, t() helper, RTL support |
| [Admin Dashboard Guide](Admin-Dashboard-Guide) | Bank/currency management, widgets, system health |

## Existing Documentation

These topics are already covered in the repository:

- **Installation** → [SETUP.md](https://github.com/ercanatay/cybokron-exchange-rate-and-portfolio-tracking/blob/main/SETUP.md)
- **Troubleshooting** → [TROUBLESHOOTING.md](https://github.com/ercanatay/cybokron-exchange-rate-and-portfolio-tracking/blob/main/TROUBLESHOOTING.md)
- **Contributing** → [CONTRIBUTING.md](https://github.com/ercanatay/cybokron-exchange-rate-and-portfolio-tracking/blob/main/CONTRIBUTING.md)
- **Security Policy** → [SECURITY.md](https://github.com/ercanatay/cybokron-exchange-rate-and-portfolio-tracking/blob/main/SECURITY.md)
- **Changelog** → [CHANGELOG.md](https://github.com/ercanatay/cybokron-exchange-rate-and-portfolio-tracking/blob/main/CHANGELOG.md)

## Project Overview

Cybokron is a self-hosted PHP application that scrapes exchange rates from Turkish banks, stores historical data, and provides a portfolio tracking dashboard. Key features include:

- Multi-bank rate scraping with self-healing capabilities
- Real-time dashboard with comparison tables
- Portfolio management with groups, tags, and goals
- Price alerts via email, Telegram, and webhooks
- OpenRouter AI-powered scraper auto-repair
- Multi-language support (TR, EN, AR, DE, FR)
- Admin panel with observability and system health monitoring
