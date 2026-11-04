# Installation & Configuration  

**PHP-Dynamic-Qr-code-NG** is packaged and distributed as a multi-architecture Docker container (`linux/amd64` and `linux/arm64`) alongside the official **MariaDB 11.4 LTS** database image.

---
## 1. System Requirements
* **Docker Engine** `20.10+` and **Docker Compose** `v2+`
* **Supported Architectures**:
  * `x86_64` / `amd64` (Standard servers, VPS, desktop PCs)
  * `arm64` / `aarch64` (Oracle Cloud Ampere A1 Always Free instances, Raspberry Pi 3/4/5 64-bit, Apple Silicon)
> **Note on Non-Docker Setups**: While Docker Compose is the primary supported deployment method, the application in `src/` can also run on a bare-metal Apache + PHP 8.4 + MariaDB 11.4 stack (see [Bare-Metal / Manual Setup](#5-bare-metal--manual-setup) below).
---
## 2. Deployment Option A: Prebuilt GHCR Image (Recommended)
This method pulls the official prebuilt image (`ghcr.io/filliravaz/php-dynamic-qr-code-ng:latest`) from GitHub Container Registry.
### Step 1: Download `docker-compose.yml`
Download the [`docker-compose.yml`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/docker-compose.yml) file into a dedicated directory:
```bash
mkdir php-dynamic-qrcode && cd php-dynamic-qrcode
curl -fsSL https://raw.githubusercontent.com/filliravaz/PHP-Dynamic-Qr-code-NG/master/docker-compose.yml -o docker-compose.yml
```
### Step 2: Configure Environment / Secrets
Before starting the stack in production, update the database passwords and `BASE_URL` either directly in `docker-compose.yml` or by creating a `.env` file in the same directory:
```dotenv
# Public URL of your instance (scheme + host + optional port, NO trailing slash)
BASE_URL=https://qr.example.com
FORCE_HTTPS=true
# Database credentials
MYSQL_ROOT_PASSWORD=replace_with_strong_root_password
MYSQL_DATABASE=qrcode
MYSQL_USER=qrcode
MYSQL_PASSWORD=replace_with_strong_db_password
DATABASE_PREFIX=
DATABASE_CHARSET=utf8mb4
```
### Step 3: Start the Stack
```bash
docker compose up -d
```
On the very first request (or boot), [`MigrationManager`](Architecture-and-Developer-Guide#2-database-schema-reference) detects that the `qrcode` database is empty and **automatically**:
1. Creates all 5 core tables (`users`, `dynamic_qrcodes`, `static_qrcodes`, `login_attempts`, `schema_version`).
2. Provisions the initial `superadmin` account.
3. Marks all current schema migrations as applied.
### Step 4: First Login & Mandatory Password Change
1. Open your browser at `http://localhost:80` (or your configured `BASE_URL`).
2. Log in with the default credentials:
   * **Username**: `superadmin`
   * **Password**: `superadmin`
3. You will be immediately redirected to `/change_password.php`. **You cannot access any other page until the initial password has been changed.**
> ⚠️ **Security Note**: If an unauthorized party logs in and changes the initial `superadmin` password before you do on a newly exposed instance, wipe the database volume (`docker compose down -v && docker compose up -d`) to reset the first-login state.
---
## 3. Deployment Option B: Build from Source Repository
Use this method if you want to customize the source code or build the image locally:
```bash
git clone https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG.git
cd PHP-Dynamic-Qr-code-NG
docker compose up -d --build
```

The repository includes a [`docker-compose.override.yml`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/docker-compose.override.yml) file that instructs Docker Compose to build the local `Dockerfile` when `--build` is passed.

---

## 4. Environment Variables Reference
The application reads configuration from environment variables in [`src/config/environment.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/config/environment.php):
| Environment Variable | Default (Docker) | Default (PHP Fallback) | Description |
| :--- | :--- | :--- | :--- |
| `BASE_URL` | `https://localhost` | `http://localhost` | **Important:** Must contain the site origin (`scheme://host[:port]`) without a trailing slash. Used to construct the redirect URL encoded into Dynamic QR codes (`<BASE_URL>/read.php?id=...`). |
| `FORCE_HTTPS` | `false` | `false` | Set to `true` when running behind an HTTPS reverse proxy so session cookies receive the `Secure` flag and `Strict-Transport-Security` (HSTS) headers are emitted. |
| `TRUSTED_PROXIES` | *(empty)* | *(empty)* | Comma-separated list of reverse proxy IP addresses (e.g., `172.18.0.1,10.0.0.2`). Only when a request originates from an IP in `TRUSTED_PROXIES` will the app trust `X-Forwarded-For` and `X-Forwarded-Proto` headers for rate-limiting and HTTPS detection. |
| `TYPE` | `docker` | `local` | Environment mode (`docker`, `local`, `prod`, or `dev`/`debug`). Error display is suppressed unless set to `dev`, `development`, or `debug`. |
| `QRCODE_GENERATOR` | `internal-endroid.qrcode` | `internal-endroid.qrcode` | QR rendering backend. Defaults to `internal-endroid.qrcode` (local PHP engine with gradients, logos, and custom modules). Can be set to `external-api.qrserver.com` for legacy compatibility. |
| `DATABASE_HOST` | `php-dynamic-qrcode-db` | `localhost` | MySQL / MariaDB hostname or container service name. |
| `DATABASE_PORT` | `3306` | `3306` | MySQL / MariaDB TCP port. |
| `DATABASE_NAME` | `qrcode` | `qrcode` | Database name. |
| `DATABASE_USER` | `qrcode` | `root` | Database username. |
| `DATABASE_PASSWORD` | `changeme` | `root` | Database password. |
| `DATABASE_PREFIX` | *(empty)* | `qr_` | Table prefix prepended to all database tables. In `docker-compose.yml`, this defaults to empty (`""`). |
| `DATABASE_CHARSET` | `utf8mb4` | `utf8mb4` | Database connection character set. |

---

## 5. Reverse Proxy & HTTPS Configuration
When hosting **PHP-Dynamic-Qr-code-NG** behind a reverse proxy (such as **Nginx**, **Traefik**, **Caddy**, or **Cloudflare Tunnel**):
1. Set `BASE_URL` to your public HTTPS domain (e.g., `BASE_URL=https://qr.yourdomain.com`).
   * *Why this matters:* Dynamic QR codes encode `<BASE_URL>/read.php?id=<identifier>` when generated. If `BASE_URL` is left as `https://localhost`, phones scanning your Dynamic QR codes will try to open `localhost`!
2. Set `FORCE_HTTPS=true`.
3. Set `TRUSTED_PROXIES` to the IP address of your reverse proxy container/host so login rate limiting (`login_attempts`) tracks the real client IP from `X-Forwarded-For` rather than the proxy's internal IP.
### Example Nginx Reverse Proxy Block
```nginx
server {
    listen 443 ssl http2;
    server_name qr.yourdomain.com;
    client_max_body_size 10M;
    location / {
        proxy_pass http://127.0.0.1:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 6. Persistent Docker Volumes
`docker-compose.yml` defines two named volumes to ensure your data survives container recreations and image upgrades:
| Volume Name | Container Path | Purpose |
| :--- | :--- | :--- |
| `php_dynamic_qrcode_db_data` | `/var/lib/mysql` (in `php-dynamic-qrcode-db`) | Stores MariaDB database tables, users, scan statistics, and QR metadata. |
| `php_dynamic_qrcode_saved_qrcode_data` | `/var/www/html/saved_qrcode` (in `php-dynamic-qrcode`) | Stores all generated QR code image files (`.png`, `.svg`, `.webp`, `.jpeg`) on disk. |

---

## 7. Bare-Metal / Manual Setup (Without Docker)
If you prefer deploying directly onto an Apache + PHP 8.4 + MariaDB server:
1. **Install PHP 8.4** and required extensions:
   `bcmath`, `bz2`, `calendar`, `exif`, `gd`, `gettext`, `imagick`, `intl`, `mysqli`, `opcache`, `pdo_mysql`, `zip`.
2. **Enable Apache modules**: `mod_rewrite` and `mod_headers`, and ensure `AllowOverride All` is enabled for the document root so `.htaccess` security rules take effect.
3. **Install Composer dependencies**:
   ```bash
   composer install --no-dev --optimize-autoloader
   cp -r vendor src/vendor
   ```
4. **Point Apache DocumentRoot** to the `src/` directory and ensure `src/saved_qrcode` is writable by the web server user (`www-data`).
5. **Configure database credentials** via environment variables or in `src/config/environment.php`.
6. Visit the site in your browser—`MigrationManager` will automatically create all tables and the initial `superadmin` user.