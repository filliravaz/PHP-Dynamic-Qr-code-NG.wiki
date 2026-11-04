# Architecture & Developer Guide

This guide covers the internal structure of **PHP-Dynamic-Qr-code-NG**, its database schema, and how to extend the application with new database migrations or QR code types.

---

## 1. Repository & Codebase Structure

```text
PHP-Dynamic-Qr-code-NG/
├── .github/workflows/
│   ├── docker-publish.yml       # Multi-arch (amd64 + arm64) GHCR image build & publish
│   └── ci-pr-check.yml          # PR lint, MariaDB migration & Docker build checks
├── Dockerfile                   # PHP 8.4 + Apache + GD/Imagick/Intl + Composer build
├── docker-compose.yml           # Production Compose stack (App + MariaDB 11.4 LTS)
├── docker-compose.override.yml  # Local source build override
├── composer.json                # Composer dependencies (endroid/qr-code ^5.0 || ^6.0)
└── src/                         # Web application root (/var/www/html)
    ├── config/
    │   ├── environment.php      # Environment variable bindings & defaults
    │   └── config.php           # Bootstrap, CSP/headers, MysqliDb singleton, MigrationManager hook
    ├── dist/
    │   ├── css/                 # AdminLTE 3.2.0 stylesheets + custom.css (Dark Mode & UI)
    │   ├── img/presets/         # 14 built-in SVG/PNG preset emblems for QR logos
    │   └── js/
    │       ├── adminlte.min.js  # AdminLTE 3.2.0 core script
    │       ├── custom.js        # App UI logic, dark mode persistence, bulk actions, validation
    │       └── qr-preview.js    # Client-side real-time SVG QR Live Preview engine
    ├── forms/
    │   ├── qrcode_options.php   # Shared QR styling, gradient, eye color & logo form controls
    │   ├── form_dynamic_*.php   # Dynamic QR add/edit forms & table views
    │   ├── form_static_*.php    # Static QR add/edit forms & table views
    │   └── static/              # 22 individual form templates for each static QR type
    ├── helpers/
    │   └── helpers.php          # Security helpers (CSRF, rate-limit, DOM sanitizer, version info)
    ├── includes/
    │   ├── auth_validate.php    # Session & session_version verification, password change guard
    │   ├── head.php / navbar.php / sidebar.php / footer.php
    │   └── qr_live_preview_card.php
    ├── lib/
    │   ├── Database/
    │   │   └── MigrationManager.php  # Automated DB seeding, recovery & schema migrations
    │   ├── DynamicQrcode/
    │   │   └── DynamicQrcode.php     # Dynamic QR CRUD & business logic
    │   ├── StaticQrcode/
    │   │   └── StaticQrcode.php      # Static QR payload builders, validators & CRUD
    │   ├── Qrcode/
    │   │   ├── Qrcode-endroid.php    # Default local QR renderer (gradients, shapes, logos)
    │   │   └── Qrcode.php            # Legacy external api.qrserver.com renderer
    │   ├── Users/
    │   │   └── Users.php             # User account CRUD & password management
    │   ├── ICS/ICS.php               # iCalendar (.ics) generator
    │   ├── vCard/vCard.php           # vCard 4.0 generator
    │   └── MysqliDb/MysqliDb.php     # MySQLi query builder wrapper
    ├── saved_qrcode/            # Persistent directory for generated QR images & temporary ZIPs
    ├── upgrade/
    │   └── upgrade.php          # Browser & CLI upgrade runner for legacy v1/v2 databases
    ├── authenticate.php         # Login POST handler with rate limiting
    ├── change_password.php      # First-login mandatory password change page
    ├── download.php             # Authenticated single-file download endpoint
    ├── bulk_action.php          # Authenticated bulk delete & ZIP download endpoint
    ├── dynamic_qrcode(s).php    # Dynamic QR controller pages
    ├── static_qrcode(s).php     # Static QR controller pages
    ├── user(s).php              # User management controller pages
    ├── index.php                # Dashboard & Chart.js analytics page
    └── read.php                 # Public Dynamic QR short-link redirect & scan counter endpoint
```

---

## 2. Database Schema Reference

All tables respect the optional `DATABASE_PREFIX` constant (empty by default in Docker).

### `users`
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `INT(25) PK AUTO_INCREMENT` | Unique user ID |
| `username` | `VARCHAR(50) UNIQUE NOT NULL` | Login username |
| `password` | `VARCHAR(255) NOT NULL` | Bcrypt password hash |
| `series_id` | `VARCHAR(60) NULL` | Remember-me cookie series identifier |
| `remember_token` | `VARCHAR(255) NULL` | Hashed remember-me token |
| `expires` | `DATETIME NULL` | Remember-me expiration timestamp |
| `type` | `VARCHAR(10) NOT NULL` | Role: `'super'` or `'admin'` |
| `must_change_password` | `TINYINT(1) NOT NULL DEFAULT 0` | `1` if user must change password on next login |
| `session_version` | `INT(11) NOT NULL DEFAULT 1` | Incremented on password/account update to invalidate old sessions |

### `dynamic_qrcodes`
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `INT(10) PK AUTO_INCREMENT` | Record ID |
| `id_owner` | `INT(25) NULL FK -> users.id` | Owner user ID (`NULL` = shared/all) |
| `filename` | `VARCHAR(45) NOT NULL` | Display name of the QR code |
| `format` | `VARCHAR(45) NULL` | Image format (`png`, `svg`, `webp`, `jpeg`) |
| `identifier` | `VARCHAR(32) UNIQUE NOT NULL` | Unique short-link key used by `read.php?id=` |
| `link` | `VARCHAR(500) NULL` | Destination HTTP/HTTPS URL |
| `qrcode` | `VARCHAR(60) NULL` | Stored disk filename in `saved_qrcode/` |
| `scan` | `INT(11) NOT NULL DEFAULT 0` | Total scan count |
| `state` | `VARCHAR(20) NOT NULL DEFAULT 'enable'` | `'enable'` or `'disable'` |
| `created_by` / `updated_by` | `INT(10) UNSIGNED` | Creator / updater user ID |
| `created_at` / `updated_at` | `TIMESTAMP NULL` | Creation / last update timestamps |

### `static_qrcodes`
| Column | Type | Description |
| :--- | :--- | :--- |
| `id` | `INT(10) PK AUTO_INCREMENT` | Record ID |
| `id_owner` | `INT(25) NULL FK -> users.id` | Owner user ID (`NULL` = shared/all) |
| `filename` | `VARCHAR(45) NOT NULL` | Display name of the QR code |
| `format` | `VARCHAR(45) NULL` | Image format (`png`, `svg`, `webp`, `jpeg`) |
| `type` | `VARCHAR(45) NULL` | Static QR type identifier (e.g. `text`, `wifi`, `sepa`, `pix`) |
| `content` | `MEDIUMTEXT` | Formatted HTML summary of the encoded payload |
| `qrcode` | `VARCHAR(60) NULL` | Stored disk filename in `saved_qrcode/` |
| `state` | `VARCHAR(20) NOT NULL DEFAULT 'enable'` | Record state |
| `created_by` / `updated_by` | `INT(10) UNSIGNED` | Creator / updater user ID |
| `created_at` / `updated_at` | `TIMESTAMP NULL` | Creation / last update timestamps |

### `login_attempts`
Tracks failed login attempts (`ip_address`, `username`, `attempted_at`) with composite indexes for rate-limiting queries.

### `schema_version`
Tracks applied database migrations (`version VARCHAR(20) PK`, `applied_at DATETIME`).

---

## 3. How to Add a New Database Migration

1. Open [`src/lib/Database/MigrationManager.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/Database/MigrationManager.php).
2. Register your new version key in `MigrationManager::getMigrations()`:
   ```php
   public static function getMigrations(): array {
       return [
           '2.0.0' => [self::class, 'migration200'],
           '2.0.1' => [self::class, 'migration201'],
           '2.0.2' => [self::class, 'migration202'],
       ];
   }
   ```
3. Implement `public static function migration202(\mysqli $conn, string $prefix, ?callable $logger, ?int $operatorId = null): void` with idempotent DDL checks (`columnExists`, `tableExists`, etc.).
4. Also update `seedMissingCoreTables()` so brand-new installations include your schema change out of the box.

---

## 4. How to Add a New Static QR Code Type

1. **Create the Form Partial**: Add `src/forms/static/<your_type>.php` containing the form inputs and a submit button with `name="type" value="<your_type>"`.
2. **Register the Tab**: Add the navigation pill and tab pane include in [`src/forms/form_static_add.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/forms/form_static_add.php).
3. **Implement Backend Validation & Encoding**:
   * Add a `<yourType>Qrcode(...)` method in [`src/lib/StaticQrcode/StaticQrcode.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/StaticQrcode/StaticQrcode.php) that validates inputs, sets `$this->sData` (the raw QR payload) and `$this->sContent` (the escaped HTML summary), and calls `$this->addQrcode('<your_type>')`.
   * Wire the `case '<your_type>':` switch branch in [`src/static_qrcode.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/static_qrcode.php).
4. **Add Live Preview Support**: Add the corresponding payload builder case in [`src/dist/js/qr-preview.js`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/dist/js/qr-preview.js) so the Live Preview card renders your new type as the user types.
