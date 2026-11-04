# Welcome to the PHP-Dynamic-Qr-code-NG Wiki 

**PHP-Dynamic-Qr-code-NG** is a modern, self-hosted web application and control panel for generating, customizing, managing, and tracking **Dynamic** and **Static** QR codes.
It is one of the actively maintained successor forks of [`giandonatoinverso/PHP-Dynamic-Qr-code`](https://github.com/giandonatoinverso/PHP-Dynamic-Qr-code) (archived in September 2025), rebuilt for **PHP 8.4**, **MariaDB 11.4 LTS**, **AdminLTE 3.2.0** (with persistent Dark Mode), with a switch to the local **`endroid/qr-code`** rendering engine.

---
## 📚 Documentation Pages
Use the sidebar on the right or the links below to navigate the full documentation:
| Page | Description |
| :--- | :--- |
| **[📦 Installation & Configuration](Installation-and-Configuration)** | Docker Compose setup (`amd64` & `arm64`), building from source, reverse proxy / HTTPS setup, and full environment variable reference. |
| **[🔄 Upgrading & Database Migration](Upgrading-and-Database-Migration)** | Zero-touch automatic migrations between `NG` releases, and step-by-step migration from the original project (`MySQL 8` → `MariaDB 11.4 LTS`). |
| **[🔗 Dynamic QR Codes & Scan Tracking](Dynamic-QR-Codes-and-Scan-Tracking)** | Creating modifiable short-link QR codes, how `read.php` handles redirects and scan counting, link state toggling, and bulk operations. |
| **[📋 Static QR Code Types Reference](Static-QR-Code-Types-Reference)** | Complete specification and field reference for all **22 Static QR Code types** (including SEPA, Pix, Crypto, MeCard, Medical ID, 2FA, vCard 4.0, and more). |
| **[🎨 QR Code Styling & Customization](QR-Code-Styling-and-Customization)** | Real-time Live Preview, linear & radial gradients, custom module shapes (`Square`, `Dots`, `Rounded`), custom eye colors, logo uploads, and 14 preset emblems. |
| **[🔐 User Management & Security](User-Management-and-Security)** | Role-based access control (`super` vs. `admin`), ownership isolation, mandatory first-login password change, session versioning, rate limiting, and CSRF/CSP hardening. |
| **[🏗️ Architecture & Developer Guide](Architecture-and-Developer-Guide)** | Codebase directory layout, database schema reference, frontend stack, how to write new database migrations, and how to add new QR code types. |
---
## ✨ Key Capabilities at a Glance
### Dynamic vs. Static QR Codes
* **Dynamic QR Codes**: Encode a short redirect URL (`/read.php?id=<identifier>`) managed by your server. The destination URL can be modified at any time—even after printing—while tracking scan counts and allowing instant link activation/deactivation.
* **Static QR Codes**: Encode fixed data payloads directly into the QR code graphic across **22 standard formats** (Text, Wi-Fi, vCard 4.0, MeCard, Calendar Events, SEPA Bank Transfers, Brazilian Pix, Cryptocurrency URIs, 2FA Authenticator keys, Emergency Medical ID, and more). Because the data is self-contained inside the image, static QR codes work completely offline and never expire, though their payload cannot be changed once generated.
### What's New in the `-NG` Fork (`v2.4.0+`)
* **100% Local & Private QR Generation**: Replaced the legacy external `api.qrserver.com` dependency with local `endroid/qr-code` generation (`PNG`, `SVG`, `WebP`, `JPEG`).
* **Real-Time Client-Side Live Preview**: Instant visual feedback as you type payloads or tweak colors, gradients, module styles, and logos.
* **Advanced Visual Styling**: Dual-color linear & radial gradients (with angle and balance controls), rounded/dot modules, independent corner eye coloring, custom logo uploads, and 14 built-in vector emblems.
* **22 Static QR Code Types**: Added 8 new static QR generators (`SEPA`, `Pix`, `Crypto`, `MeCard`, `Telegram`, `Social Media`, `Meeting`, `Medical ID`) and upgraded existing standards (`vCard 4.0`, strict RFC/ISO validation).
* **Zero-Touch Database Seeding & Migrations**: `MigrationManager` automatically initializes empty databases and applies incremental schema updates on container boot.
* **AdminLTE 3.2.0 & Full Dark Mode**: Modernized UI with persistent light/dark theme toggle.
* **Comprehensive Security Overhaul**: Hardened authentication, login brute-force rate limiting, anti-CSRF tokens on every form, strict ownership checks (preventing IDOR), DOM-based XSS sanitization, and Content Security Policy (CSP) headers.