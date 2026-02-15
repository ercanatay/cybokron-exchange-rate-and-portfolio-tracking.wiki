# Localization Guide

Cybokron supports multiple languages with a simple PHP-array-based translation system.

## Available Languages

| Code | Language | File | Direction |
|------|----------|------|-----------|
| `tr` | Turkish | `locales/tr.php` | LTR |
| `en` | English | `locales/en.php` | LTR |
| `ar` | Arabic | `locales/ar.php` | RTL |
| `de` | German | `locales/de.php` | LTR |
| `fr` | French | `locales/fr.php` | LTR |

## Language File Structure

Each locale file returns a flat associative array of `key => translation` pairs:

```php
<?php
// locales/en.php
return [
    'nav.home' => 'Home',
    'nav.portfolio' => 'Portfolio',
    'nav.admin' => 'Admin',
    'nav.observability' => 'Observability',
    'nav.openrouter' => 'OpenRouter AI',

    'index.title' => 'Exchange Rates',
    'index.table.currency' => 'Currency',
    'index.table.buy' => 'Buy',
    'index.table.sell' => 'Sell',
    'index.table.change' => 'Change',

    'portfolio.title' => 'Portfolio',
    'portfolio.add' => 'Add Position',
    // ... hundreds more keys
];
```

### Key Naming Convention

Keys use dot notation organized by feature:

| Prefix | Area |
|--------|------|
| `nav.*` | Navigation menu |
| `index.*` | Main dashboard |
| `portfolio.*` | Portfolio pages |
| `admin.*` | Admin panel |
| `auth.*` | Login/authentication |
| `alert.*` | Alert notifications |
| `api.*` | API error messages |
| `common.*` | Shared/reusable strings |
| `csv.*` | CSV export headers |
| `seo.*` | SEO meta descriptions |
| `openrouter.*` | OpenRouter AI panel |
| `selfhealing.*` | Self-healing repair UI |
| `repair.*` | Live repair tracker |

## The `t()` Helper Function

The `t()` function (`includes/helpers.php`) retrieves a translation by key:

```php
// Simple usage
echo t('nav.home'); // "Home"

// With replacements
echo t('alert.subject', ['currency' => 'USD', 'rate' => '33.50']);
// "USD Alert: Rate reached 33.50"
```

### How It Works

1. Loads the current locale's message file (`locales/{locale}.php`)
2. Looks up the key in the loaded array
3. If not found, tries the fallback locale (`FALLBACK_LOCALE`, default: `en`)
4. If still not found, returns the key itself as a fallback
5. Applies `{{placeholder}}` replacements if provided

```php
function t(string $key, array $replacements = []): string
{
    // Load messages for current locale
    $messages = loadLocaleMessages(getAppLocale());
    $text = $messages[$key] ?? null;

    // Fallback to default locale
    if ($text === null) {
        $fallback = loadLocaleMessages(getFallbackLocale());
        $text = $fallback[$key] ?? $key;
    }

    // Apply replacements: {{currency}} → USD
    foreach ($replacements as $placeholder => $value) {
        $text = str_replace('{{' . $placeholder . '}}', (string) $value, $text);
    }

    return $text;
}
```

## Locale Detection

The locale is determined in this order:

1. **URL parameter:** `?lang=en`
2. **Cookie:** `cybokron_locale`
3. **Browser header:** `Accept-Language`
4. **Config default:** `DEFAULT_LOCALE` (default: `'tr'`)

The resolved locale is stored in a cookie for subsequent requests.

## Adding a New Language

### Step 1: Create the Locale File

Copy `locales/en.php` as a starting point:

```bash
cp locales/en.php locales/es.php
```

### Step 2: Translate All Keys

Edit `locales/es.php` and translate every value:

```php
<?php
return [
    'nav.home' => 'Inicio',
    'nav.portfolio' => 'Cartera',
    'nav.admin' => 'Administración',
    // ... translate all keys
];
```

### Step 3: Register the Language

In `config.php`, add the language code to `AVAILABLE_LOCALES`:

```php
define('AVAILABLE_LOCALES', ['tr', 'en', 'ar', 'de', 'fr', 'es']);
```

### Step 4: Verify

- Visit `?lang=es` to switch to the new language
- Check for missing translations (they will display the key name)
- Test all pages: dashboard, portfolio, admin, login

## Date and Number Formatting

### Numbers

The `formatNumberLocalized()` function formats numbers according to locale:

```php
formatNumberLocalized(1234.56, 2, 'tr'); // "1.234,56"
formatNumberLocalized(1234.56, 2, 'en'); // "1,234.56"
```

### Currency

```php
formatTRY(1234.56);   // "₺1.234,56" (Turkish locale)
formatRate(32.4589);   // "32,4589" (4 decimal places)
```

### Dates

```php
formatDateTime('2024-02-14 10:30:00'); // Locale-aware format
formatDate('2024-02-14');               // Locale-aware date
```

## RTL Support (Arabic)

When the Arabic locale is active:
- The `dir="rtl"` attribute is set on the `<html>` element
- CSS automatically handles right-to-left text flow
- Tables and layout adapt to RTL direction
- The language selector in the header shows the correct direction

## Localized Currency Names

Currency names are stored in both Turkish and English in the `currencies` table (`name_tr`, `name_en`). The `localizedCurrencyName()` helper selects the appropriate column:

```php
function localizedCurrencyName(array $row): string
{
    $locale = getAppLocale();
    return $locale === 'en'
        ? ($row['name_en'] ?? $row['currency_name_en'] ?? '')
        : ($row['name_tr'] ?? $row['currency_name_tr'] ?? '');
}
```
