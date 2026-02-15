# Scraper Development Guide

This guide explains how the scraping engine works and how to add support for new banks.

## Base Class: `Scraper`

All bank scrapers extend the abstract `Scraper` class located at `includes/Scraper.php`.

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `$bankName` | `string` | Human-readable bank name (e.g., "Dünya Katılım") |
| `$bankSlug` | `string` | URL-safe identifier (e.g., "dunya-katilim") |
| `$url` | `string` | Source URL to scrape |
| `$bankId` | `int` | Database ID (set during `init()`) |
| `$supportsAutoRepair` | `bool` | Whether self-healing is supported (default: `true`) |

### Abstract Method

Every scraper **must** implement:

```php
abstract public function scrape(string $html, DOMXPath $xpath, string $tableHash): array;
```

**Returns:** `array<int, array{code:string, buy:float, sell:float, change:?float}>`

### Key Public Methods

| Method | Description |
|--------|-------------|
| `init()` | Load bank record from database, set `$bankId` |
| `setBankData(array $row)` | Inject bank data directly (for generic scrapers) |
| `run()` | Full scrape cycle: fetch → parse → detect changes → save → log |
| `isSelfHealingEnabled()` | Check if self-healing is enabled and supported |
| `loadActiveRepairConfig()` | Load saved AI-generated repair config |
| `prepareRepairContext()` | Build context data for SSE repair endpoint |

### Key Protected Methods

| Method | Description |
|--------|-------------|
| `fetchPage(string $url)` | Fetch URL with cURL (retry logic, host validation) |
| `createXPath(string $html)` | Parse HTML into DOMXPath |
| `computeTableHash(string $html)` | SHA-256 hash of table structure for change detection |
| `saveRates(array $rates, string $scrapedAt)` | Upsert rates to `rates` and `rate_history` tables |
| `getKnownCurrencyCodes()` | Get active currency codes from database |
| `mergeRatesByCode(array $primary, array $secondary)` | Merge rate arrays, preferring primary |
| `attemptOpenRouterRateRecovery(...)` | AI fallback for incomplete scrapes |
| `logScrape(...)` | Write to `scrape_logs` table |

## The `run()` Cycle

```
fetchPage($url)
    ↓
createXPath($html)
    ↓
computeTableHash($html) → compare with banks.table_hash
    ↓
scrape($html, $xpath, $tableHash)
    ↓
if rates < OPENROUTER_MIN_EXPECTED_RATES:
    loadActiveRepairConfig() → try repair config
    ↓
    if still insufficient + table changed:
        ScraperAutoRepair::run() → self-healing
    ↓
saveRates($rates, $scrapedAt)
    ↓
logScrape(status, message, count, duration, tableChanged)
```

## HTML Table Parsing

Most bank scrapers parse HTML tables using XPath selectors.

### Common XPath Patterns

```php
// Select all table body rows
$rows = $xpath->query('//table//tbody//tr');

// Fallback: all table rows
$rows = $xpath->query('//table//tr');

// Specific table by ID
$rows = $xpath->query('//table[@id="indexes"]//tr');

// Extract cell text
$cells = $xpath->query('.//td', $row);
$text = trim($cells->item(0)->textContent);
```

### Number Parsing

Turkish number format uses dot for thousands separator and comma for decimal:

| Format | Example | Parsed Value |
|--------|---------|-------------|
| Turkish | `7.049,5249` | `7049.5249` |
| English | `7,049.5249` | `7049.5249` |
| Plain | `7049.5249` | `7049.5249` |

The scrapers auto-detect format by checking the position of the last comma vs. last dot.

### Currency Detection

The base scrapers use multiple strategies to identify currencies:

1. **Code in parentheses:** Extract from `(USD)` pattern
2. **Direct code match:** Check if cell text contains a known 3-letter code
3. **Name mapping:** Match Turkish/English names against a currency map
4. **Normalized search:** Case-insensitive, accent-folded comparison

## XML Source Parsing (TCMB)

The `TCMB` scraper handles XML instead of HTML:

```php
class TCMB extends Scraper
{
    protected bool $supportsAutoRepair = false; // XML, no table repair

    public function run(): array
    {
        // Overrides base run() — parses XML directly
        $xml = $this->fetchPage($this->url);
        $rates = $this->parseXml($xml);
        // ...
    }

    private function parseXml(string $xmlContent): array
    {
        // <Currency Kod="USD">
        //   <Unit>1</Unit>
        //   <ForexBuying>32.4589</ForexBuying>
        //   <ForexSelling>32.5234</ForexSelling>
        // </Currency>
    }
}
```

Unit conversion is applied: `rate = ForexBuying / Unit`.

## Generic Scraper: `DovizComScraper`

The `DovizComScraper` handles 30+ banks that share the same HTML structure on `kur.doviz.com`. It uses `setBankData()` to inject bank details at runtime:

```php
class DovizComScraper extends Scraper
{
    // No hardcoded bank properties — set via setBankData()

    public function scrape(string $html, DOMXPath $xpath, string $tableHash): array
    {
        // Target: //table[@id="indexes"]//tr
        // Currency: .//div[@class="currency-details"]/div[1] (code)
        //           .//div[@class="currency-details"]/div[2] (name)
        // Buy rate: cell[1]
        // Sell rate: cell[2]
    }
}
```

## Adding a New Bank: Step by Step

### Step 1: Create the Scraper Class

Create `banks/MyBank.php`:

```php
<?php

class MyBank extends Scraper
{
    protected string $bankName = 'My Bank';
    protected string $bankSlug = 'my-bank';
    protected string $url = 'https://mybank.com/rates';

    public function scrape(string $html, DOMXPath $xpath, string $tableHash): array
    {
        $rates = [];
        $rows = $xpath->query('//table//tbody//tr');

        if ($rows === false) {
            return $rates;
        }

        foreach ($rows as $row) {
            $cells = $xpath->query('.//td', $row);
            if ($cells->length < 3) {
                continue;
            }

            $currencyText = trim($cells->item(0)->textContent);
            $code = $this->detectCurrencyCode($currencyText);
            if ($code === null) {
                continue;
            }

            $buy = $this->parseNumber($cells->item(1)->textContent);
            $sell = $this->parseNumber($cells->item(2)->textContent);

            if ($buy > 0 && $sell > 0) {
                $rates[] = [
                    'code' => $code,
                    'buy' => $buy,
                    'sell' => $sell,
                    'change' => null,
                ];
            }
        }

        return $rates;
    }
}
```

### Step 2: Register in the Database

Add a migration or insert directly:

```sql
INSERT INTO banks (name, slug, url, scraper_class, is_active) VALUES
('My Bank', 'my-bank', 'https://mybank.com/rates', 'MyBank', 1);
```

### Step 3: Activate the Bank Source

The runtime scraper selection is database-driven:
- `banks.scraper_class` points to your class (e.g., `MyBank`)
- `banks.is_active = 1` enables it for cron runs (`cron/update_rates.php`)

`$ACTIVE_BANKS` in `config.php` can still be kept in sync for compatibility with existing project docs, but the cron job reads active banks from the database.

### Step 4: Add the Host to Allowed List

```php
define('SCRAPE_ALLOWED_HOSTS', [
    'dunyakatilim.com.tr',
    'www.tcmb.gov.tr',
    'mybank.com',  // <-- add this
]);
```

### Step 5: Add Translations

In each locale file (`locales/en.php`, `locales/tr.php`, etc.), add the bank name translation if needed.

### Step 6: Test

```bash
# Run a scrape for the new bank
php cron/update_rates.php

# Check scrape logs
# Visit /observability.php in the admin panel
```

## Debugging Tips

- Enable `APP_DEBUG = true` in `config.php` to see detailed error messages
- Check `scrape_logs` table for error details and duration
- Use the Observability panel (`/observability.php`) to see success rates and trends
- Test XPath selectors in browser DevTools console:
  ```javascript
  document.evaluate('//table//tbody//tr', document, null, XPathResult.ORDERED_NODE_SNAPSHOT_TYPE, null).snapshotLength
  ```

## OpenRouter AI Fallback

When a scraper returns fewer than `OPENROUTER_MIN_EXPECTED_RATES` (default: 8), the system can use OpenRouter AI to extract rates from raw HTML:

1. The HTML content is truncated to `OPENROUTER_AI_MAX_INPUT_CHARS` (12,000 chars)
2. A structured prompt asks the AI to extract currency codes, buy rates, and sell rates
3. The response is parsed and validated against known currency codes
4. Valid rates are merged with any rates found by the standard parser

Configuration:
```php
define('OPENROUTER_AI_REPAIR_ENABLED', true);
define('OPENROUTER_API_KEY', 'sk-or-...');
define('OPENROUTER_MODEL', 'z-ai/glm-5');
define('OPENROUTER_MIN_EXPECTED_RATES', 8);
define('OPENROUTER_AI_COOLDOWN_SECONDS', 21600); // 6 hours
define('OPENROUTER_AI_MAX_TOKENS', 600);
```
