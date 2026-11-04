# Dynamic QR Codes & Scan Tracking

**Dynamic QR codes** allow you to change the destination URL of a QR code at any time—even after the QR code has already been printed and distributed—while tracking how many times each QR code is scanned.

---

## 1. How Dynamic QR Codes Work

```
┌─────────────────┐     Scans QR Code      ┌────────────────────────────────────────┐
│  User's Phone   │ ─────────────────────► │  GET /read.php?id=<16-char-identifier> │
└─────────────────┘                        └───────────────────┬────────────────────┘
                                                               │
                                         1. Validates identifier & checks state == 'enable'
                                         2. Atomically increments `scan` counter (+1)
                                         3. Validates HTTP/HTTPS target URL
                                                               │
                                                               ▼
                                           ┌────────────────────────────────────────┐
                                           │  HTTP 302 Redirect to Destination URL  │
                                           └────────────────────────────────────────┘
```

1. **Creation (`DynamicQrcode::addQrcode`)**:
   * When you create a Dynamic QR code, the application generates a cryptographically random 16-character hexadecimal identifier (`bin2hex(random_bytes(8))`, e.g., `a4f9c20e1b88d37a`).
   * The QR code image itself is encoded with the short URL:
     ```
     <BASE_URL>/read.php?id=<identifier>
     ```
   * The database stores the mapping between that `identifier` and your target `link` (`http://` or `https://`), along with its `state` (`enable` or `disable`) and `scan` count.
2. **Scanning (`src/read.php`)**:
   * When someone scans the QR code, their browser opens `/read.php?id=<identifier>`.
   * `read.php` queries `dynamic_qrcodes` using the unique `idx_identifier` index.
   * If the QR code exists and its `state` is `enable`, `read.php` atomically increments `scan = scan + 1` in the database and issues an **`HTTP 302 Found`** redirect to the target `link`.

---

## 2. Managing Dynamic QR Codes

### Creating a Dynamic QR Code
Navigate to **Dynamic Qr codes → Add new** (`/dynamic_qrcode.php`):
1. **URL (`link`)**: Enter the destination URL (must begin with `http://` or `https://`).
2. **Styling & Customization**: Configure colors, gradients, module shapes, corner eye colors, and optional embedded logo while watching the **Live Preview** update in real time.
3. **Filename & Format**: Choose a name for the file and select an image format (`PNG`, `SVG`, `WebP`, or `JPEG`).
4. **Owner** *(Superadmin only)*: Assign the QR code to a specific user account, or leave as `All` (shared).

### Editing a Dynamic QR Code
Click the **Edit** (pencil) button on any Dynamic QR code in `/dynamic_qrcodes.php`:
* **Change Destination URL**: Update the **URL** field to point existing printed QR codes to a new webpage immediately.
* **Enable / Disable Redirect (`state`)**:
  * **`enable`**: Scanning the QR code increments the scan counter and redirects to the destination URL.
  * **`disable`**: Scanning the QR code stops at `read.php` with an `HTTP 403 Disabled link` response and **does not** increment the scan counter.
* **Rename File**: Renames the display filename in the database while preserving the stored image file on disk.

> **Note:** Editing a Dynamic QR code updates its database routing metadata (`link`, `state`, `filename`, `id_owner`). Because the short URL encoded inside the graphic (`/read.php?id=<identifier>`) never changes, the QR code image itself does not need to be regenerated or reprinted.

---

## 3. Customizing the Redirect Endpoint (`READ_PATH`)

By default, Dynamic QR codes use `/read.php?id=` as the redirect endpoint, defined in [`src/config/config.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/config/config.php):

```php
define('READ_PATH', $siteOrigin . SCRIPT_FOLDER . '/read.php?id=');
```

* Ensure your `BASE_URL` environment variable in `docker-compose.yml` is set to your public domain (e.g., `https://qr.yourdomain.com`) **before** generating Dynamic QR codes so `READ_PATH` resolves to your public domain.
* If you want shorter URLs (for example via an Apache rewrite rule like `/r/<id>` → `/read.php?id=<id>`), you can add the rewrite rule in `src/.htaccess` and update `READ_PATH` in `src/config/config.php`.

---

## 4. Dashboard & Scan Analytics

The main **Dashboard** (`/index.php`) provides real-time statistics scoped to the logged-in user's role (`super` sees system-wide totals; `admin` sees their own and shared QR codes):

* **Summary KPI Cards**:
  * **Total Qr codes**: Combined count of Dynamic and Static QR codes.
  * **Dynamic Qr codes**: Total number of Dynamic QR codes.
  * **Static Qr codes**: Total number of Static QR codes.
  * **Total Scans**: Sum of all `scan` counters across Dynamic QR codes.
* **Interactive Charts (Chart.js)**:
  * **Created Chart**: 7-day daily creation history comparing Dynamic vs. Static QR codes created each day.
  * **Scan Chart**: Breakdown of scan activity across Dynamic QR codes.

---

## 5. Downloading & Bulk Actions

On both the **Dynamic Qr codes** (`/dynamic_qrcodes.php`) and **Static Qr codes** (`/static_qrcodes.php`) listing tables:

* **Single Download**: Click the download icon on any row to download the QR code image via [`src/download.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/download.php) (which verifies user authentication and ownership before streaming the file with strict MIME headers).
* **Bulk Download (`.zip`)**: Select multiple checkboxes in the table and click **Download selected** to generate and download a `.zip` archive of all selected QR code images via [`src/bulk_action.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/bulk_action.php).
* **Bulk Delete**: Select multiple checkboxes and click **Delete selected** to remove both the database records and the corresponding image files from disk.
