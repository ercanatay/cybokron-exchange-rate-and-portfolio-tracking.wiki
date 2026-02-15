# Authentication and RBAC

Cybokron uses session-based authentication with HTTP Basic Auth as a fallback for API access.

## Session-Based Authentication

### Login Flow

1. User visits `/login.php`
2. Enters username and password
3. `Auth::login()` verifies credentials against `users` table
4. On success:
   - Session is created with `cybokron_user_id`, `cybokron_username`, `cybokron_role`
   - Session ID is regenerated (`session_regenerate_id(true)`) to prevent fixation
   - User is redirected to the requested page

### Auth Class

Located at `includes/Auth.php`:

| Method | Description |
|--------|-------------|
| `Auth::init()` | Start session |
| `Auth::login(username, password)` | Verify credentials and create session |
| `Auth::logout()` | Destroy session |
| `Auth::check()` | Returns `true` if authenticated |
| `Auth::id()` | Returns current user ID |
| `Auth::user()` | Returns user record (id, username, role) |
| `Auth::isAdmin()` | Returns `true` if role is `admin` |

## HTTP Basic Auth (API)

For programmatic API access, Basic Auth is supported as a fallback:

```bash
curl -u admin:your-password "https://your-domain.com/api.php?action=portfolio"
```

### Configuration

```php
define('AUTH_BASIC_USER', 'admin');
define('AUTH_BASIC_PASSWORD_HASH', '$2y$10$...');  // bcrypt hash
```

Generate a hash:
```bash
php -r "echo password_hash('your-password', PASSWORD_DEFAULT), PHP_EOL;"
```

### Auth Priority

1. Check session (`Auth::check()`)
2. If no session, check Basic Auth headers
3. If neither, return 401 or redirect to login

## Roles and Permissions

| Capability | Admin | User |
|-----------|-------|------|
| View dashboard | Yes | Yes |
| View rates / history | Yes | Yes |
| Manage own portfolio | Yes | Yes |
| Export portfolio CSV | Yes | Yes |
| View alerts | All alerts | Own alerts |
| Create alerts | Yes | Yes |
| Delete alerts | Any alert | Own alerts |
| Access admin panel | Yes | No |
| Toggle banks/currencies | Yes | No |
| Manage users | Yes | No |
| View observability | Yes | No |
| Trigger manual repair | Yes | No |
| Change OpenRouter settings | Yes | No |
| View system config | Yes | No |
| Manage SEO settings | Yes | No |
| Manage data retention | Yes | No |

## Login Rate Limiting

Brute-force protection is built in:

| Config | Default | Description |
|--------|---------|-------------|
| `LOGIN_RATE_LIMIT` | `5` | Max attempts per window |
| `LOGIN_RATE_WINDOW_SECONDS` | `300` | Window (5 minutes) |

Rate limiting is IP-based using `getRateLimitClientKey()`, which uses `REMOTE_ADDR`.
If you run behind a reverse proxy/CDN, configure your web server to pass the real client IP into `REMOTE_ADDR`.

## Cloudflare Turnstile CAPTCHA

For additional login protection:

### Setup

1. Create a Turnstile widget at [Cloudflare Dashboard](https://dash.cloudflare.com/?to=/:account/turnstile)
2. Get your site key and secret key
3. Configure:

```php
define('TURNSTILE_ENABLED', true);
define('TURNSTILE_SITE_KEY', '0x4AAAAAAAB...');
define('TURNSTILE_SECRET_KEY', '0x4AAAAAAAB...');
```

### Verification

The `verifyTurnstile()` function in `helpers.php` sends a POST to Cloudflare's `siteverify` endpoint and returns `true` if the token is valid.

## Password Hashing

Passwords are stored as bcrypt hashes using PHP's `password_hash()`:

```php
// Hashing (during user creation)
$hash = password_hash($password, PASSWORD_DEFAULT);

// Verification (during login)
password_verify($password, $hash); // returns bool
```

The default cost factor is 10 (PHP default). The `PASSWORD_DEFAULT` algorithm will automatically upgrade to newer algorithms in future PHP versions.

## Session Security

### Cookie Configuration

```php
session_set_cookie_params([
    'lifetime' => 0,        // Browser session only
    'path' => '/',
    'secure' => $isSecure,  // HTTPS only when available
    'httponly' => true,      // No JavaScript access
    'samesite' => 'Lax',    // CSRF protection
]);
```

### Additional Hardening

- `session.use_strict_mode = 1` — Reject uninitialized session IDs
- `session.use_only_cookies = 1` — Prevent session fixation via URL
- Session ID is regenerated on login (`session_regenerate_id(true)`)

## CSRF Protection

Write operations (POST/PUT/DELETE) require a CSRF token:

- **Token generation:** `getCsrfToken()` generates a 64-character hex token stored in the session
- **Token delivery:** Included in forms as a hidden field and in meta tags for AJAX
- **Token verification:** `verifyCsrfToken()` uses `hash_equals()` for timing-safe comparison
- **API header:** `X-CSRF-Token`
- **Can be disabled:** `API_REQUIRE_CSRF = false` (not recommended)
