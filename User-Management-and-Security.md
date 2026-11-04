# User Management & Security

**PHP-Dynamic-Qr-code-NG** is designed for multi-user environments with role-based access control, strict ownership isolation, and defense-in-depth security hardening.

---

## 1. Account Roles & Ownership Rules

The application supports two user roles in the `users` table (`type` column):

| Capability | Superadmin (`super`) | Admin (`admin`) |
| :--- | :---: | :---: |
| Create Dynamic & Static QR Codes | ✅ | ✅ |
| Assign QR Code Owner (`id_owner`) to any user or `All` (`NULL`) | ✅ | ❌ *(Assigned to self)* |
| View & Download Own QR Codes (`id_owner = self`) | ✅ | ✅ |
| View & Download Shared QR Codes (`id_owner IS NULL`) | ✅ | ✅ |
| View, Edit, Download, or Delete Other Users' QR Codes | ✅ | ❌ |
| Delete Shared QR Codes (`id_owner IS NULL`) | ✅ | ❌ |
| Manage User Accounts (`/users.php`, `/user.php`) | ✅ | ❌ |
| Run Browser Database Upgrade (`/upgrade/upgrade.php`) | ✅ | ❌ |

---

## 2. Authentication & Session Lifecycle

### Mandatory First-Login Password Change (`must_change_password`)
* The seeded `superadmin` account—as well as any new user account created or password-reset by a Superadmin in `/user.php`—is flagged with `must_change_password = 1`.
* Until the user submits a new password (minimum 8 characters) on `/change_password.php`, [`src/includes/auth_validate.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/includes/auth_validate.php) blocks access to all other pages and redirects to `/change_password.php`.

### Session Versioning (`session_version`)
* Every user row in `users` has an integer `session_version` column (starting at `1`).
* When a user logs in, `$_SESSION['session_version']` is recorded.
* On every authenticated request, `auth_validate.php` compares `$_SESSION['session_version']` against `users.session_version` in the database.
* Whenever a user changes their password (or a Superadmin updates/resets their account), `session_version` is incremented (`session_version + 1`) and any stored `remember_token` is cleared. This **immediately invalidates all other active sessions and remember-me cookies** across other browsers/devices.

### Brute-Force Login Rate Limiting (`login_attempts`)
* [`src/authenticate.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/authenticate.php) enforces a strict limit of **5 failed login attempts per 15-minute window** (tracked by both username and client IP address in the `login_attempts` table).
* Attempts are pre-recorded with fail-closed semantics before user lookup, and successful authentication clears prior failed attempts for that username/IP pair.

### Cookie & Token Hardening
* Session cookies are configured with `HttpOnly`, `SameSite=Lax`, `use_strict_mode=1`, and `Secure` (when HTTPS is detected or `FORCE_HTTPS=true`).
* "Remember Me" cookies (`series_id` + `remember_token`) use `random_bytes()` tokens hashed with `password_hash(..., PASSWORD_DEFAULT)` in the database.

---

## 3. Application Security Controls

### Anti-CSRF Protection
* Every state-changing `POST` form and bulk action endpoint validates a per-session 256-bit cryptographic token (`$_SESSION['csrf_token']`) using constant-time `hash_equals()` comparison (`validateCsrfToken()` in [`src/helpers/helpers.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/helpers/helpers.php)).

### Stored & Reflected XSS Prevention
* All user-supplied values rendered into HTML templates, tables, and form inputs are escaped via `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')`.
* Formatted HTML summaries stored in `static_qrcodes.content` are sanitized at render time by `sanitizeStaticContent()` using PHP's `DOMDocument` parser, stripping all attributes and allowing only `<div class="row|col-sm-4">`, `<strong>`, `<b>`, and `<br>` tags.

### HTTP Security Headers
Emitted automatically by [`src/config/config.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/config/config.php):
* `Content-Security-Policy`: Restricts scripts, connections, and frames to `'self'`, and images to `'self' data: blob:`.
* `X-Frame-Options: SAMEORIGIN`
* `X-Content-Type-Options: nosniff`
* `Referrer-Policy: strict-origin-when-cross-origin`
* `Strict-Transport-Security: max-age=31536000; includeSubDomains` (on HTTPS requests).

### File Upload & Storage Hardening
* **Logo Uploads**: Checked for upload errors, size (`≤ 5 MB`), real MIME type via `finfo_file()` (`image/png`, `image/jpeg`, `image/webp`), and image dimensions (`≤ 4096×4096` px and `≤ 16,777,216` total pixels) to prevent decompression bomb (pixel flood) attacks.
* **Filename Sanitization & IDOR Prevention**: Filenames are stripped of path traversal characters (`[^a-zA-Z0-9_\-\s]`). Editing a QR code renames the database display label while resolving the physical file on disk strictly from the existing database record (preventing CWE-639 arbitrary file overwrite/rename).
* **Script Execution Disallowed**: `src/saved_qrcode/.htaccess` disables PHP/CGI script execution and forces `Content-Security-Policy: sandbox` inside the QR storage directory.
