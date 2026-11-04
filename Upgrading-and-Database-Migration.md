# Upgrading & Database Migration

**PHP-Dynamic-Qr-code-NG** includes a built-in, concurrency-safe schema management engine ([`MigrationManager`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/Database/MigrationManager.php)) that automates database initialization and versioned upgrades.

---

## 1. Upgrading Between `PHP-Dynamic-Qr-code-NG` Releases (`v2.4.0+`)

If you are already running **PHP-Dynamic-Qr-code-NG**, upgrading to a newer release requires no manual database steps:

```bash
docker compose pull
docker compose up -d
```

When the updated container boots and handles its first request:
1. `MigrationManager::ensureMigrated()` checks the `schema_version` table using an indexed fast-path query.
2. If new migrations exist, it acquires a MySQL advisory lock (`GET_LOCK`), applies any unapplied migrations in chronological sequence, records the new version in `schema_version`, and releases the lock.

---

## 2. Migrating from Original Project (`giandonatoinverso/PHP-Dynamic-Qr-code`)

If you are migrating an existing deployment from the original `giandonatoinverso/PHP-Dynamic-Qr-code` (`v1.x` or `v2.x`), there are **two parts** to the migration:
1. **Database Engine Migration (`MySQL 8` → `MariaDB 11.4 LTS`)**: Requires a manual SQL dump and import.
2. **Application Schema Migration (`v1.x` / `v2.x` → `NG`)**: Performed via the built-in `/upgrade/upgrade.php` tool (Browser or CLI).

> ⚠️ **CRITICAL WARNING**: Do **not** mount an existing MySQL 8 data volume (`php_dynamic_qrcode_db_data`) directly into the new MariaDB 11.4 container! MySQL 8 and MariaDB 11.4 have incompatible internal InnoDB data dictionary and redo log formats. Always perform a logical SQL export (`mysqldump`) and import into a fresh MariaDB volume.

---

### Step 1: Export Your Database from the Old MySQL 8 Container

1. **Stop the old PHP web container** first so no new QR codes or scan increments are written after the dump starts:
   ```bash
   docker stop <old_php_container>
   ```
2. **Create a temporary credentials file** inside the running MySQL 8 container (avoids exposing your root password on the command line):
   ```bash
   docker exec <mysql8_container> sh -c "printf '[client]\nuser=root\npassword=your_root_password\n' > /tmp/my.cnf && chmod 600 /tmp/my.cnf"
   ```
3. **Export only the `qrcode` application database** (do **not** use `--all-databases`, as importing MySQL 8 system tables into MariaDB will corrupt privilege tables):
   ```bash
   docker exec <mysql8_container> mysqldump --defaults-extra-file=/tmp/my.cnf qrcode --routines --triggers > qrcode_dump.sql
   ```
4. **Remove the temporary credentials file and stop the old MySQL container**:
   ```bash
   docker exec <mysql8_container> rm -f /tmp/my.cnf
   docker stop <mysql8_container>
   ```

---

### Step 2: (Optional) Test Your Dump in a Temporary MariaDB Container

If you want to verify your `qrcode_dump.sql` before touching your production volume:

```bash
# 1. Start a temporary MariaDB 11.4 container
docker run --name test-mariadb -v test_mariadb_data:/var/lib/mysql \
  -e MARIADB_ROOT_PASSWORD=changeme -e MARIADB_DATABASE=qrcode -d mariadb:11.4

# 2. Wait a few seconds for initialization, then create the temporary option file
docker exec test-mariadb sh -c "printf '[client]\nuser=root\npassword=changeme\n' > /tmp/my.cnf && chmod 600 /tmp/my.cnf"

# 3. Import the SQL dump
docker exec -i test-mariadb mariadb --defaults-extra-file=/tmp/my.cnf qrcode < qrcode_dump.sql

# 4. Verify tables exist
docker exec -it test-mariadb mariadb --defaults-extra-file=/tmp/my.cnf -e "SHOW TABLES IN qrcode;"

# 5. Clean up test container and volume
docker rm -f test-mariadb && docker volume rm test_mariadb_data
```

---

### Step 3: Import into the New Production MariaDB 11.4 Container

1. Make sure the old MySQL 8 volume is removed or renamed so MariaDB initializes a fresh data directory, while **keeping** your `php_dynamic_qrcode_saved_qrcode_data` volume (or `saved_qrcode/` files) intact.
2. **Start only the MariaDB service** using the new `docker-compose.yml`:
   ```bash
   docker compose up -d php-dynamic-qrcode-db
   ```
3. **Create a temporary credentials file** inside the MariaDB container:
   ```bash
   docker compose exec php-dynamic-qrcode-db sh -c 'printf "[client]\nuser=root\npassword=%s\n" "$MYSQL_ROOT_PASSWORD" > /tmp/my.cnf && chmod 600 /tmp/my.cnf'
   ```
4. **Import `qrcode_dump.sql` into MariaDB**:
   ```bash
   docker compose exec -T php-dynamic-qrcode-db mariadb --defaults-extra-file=/tmp/my.cnf qrcode < qrcode_dump.sql
   ```
5. **Delete the temporary credentials file**:
   ```bash
   docker compose exec php-dynamic-qrcode-db rm -f /tmp/my.cnf
   ```

---

### Step 4: Start the Application & Run the Legacy Schema Upgrade

1. **Start the full application stack**:
   ```bash
   docker compose up -d
   ```
2. **Run the one-time legacy schema upgrade**:
   When `MigrationManager` detects a legacy `v1.x` or `v2.x` database without the `-NG` baseline schema (`2.0.0`), it pauses automatic boot migration so you can choose how to assign ownership (`id_owner`) for any unowned legacy QR codes.

   You can run the upgrade using **either** the Web Browser or the CLI:

   #### Option A: Upgrade via Web Browser (Available when migrating from `v2.x`)
   1. Open your browser and log in as a `super` administrator at `http://localhost/login.php`.
   2. Navigate to **`http://localhost/upgrade/upgrade.php`**.
   3. Choose which user should be assigned any unowned legacy QR codes (or leave them as `-- Preserve NULL (Leave Unassigned) --`).
   4. Click **Proceed with Upgrade**.

   #### Option B: Upgrade via Command Line (Works for both `v1.x` and `v2.x`)
   > *Note: Installations upgrading from `v1.x` (where the user table is still named `admin_accounts`) cannot log in via the web interface prior to upgrading and must use the CLI command below.*

   ```bash
   docker compose run --rm php-dynamic-qrcode php upgrade/upgrade.php
   ```
   To automatically assign any unowned QR codes to a specific user ID (e.g., user ID `1`) during the CLI upgrade, pass `DEFAULT_OPERATOR_ID`:
   ```bash
   docker compose run --rm -e DEFAULT_OPERATOR_ID=1 php-dynamic-qrcode php upgrade/upgrade.php
   ```

---

## 3. What the Schema Upgrade Does Under the Hood

When `upgrade.php` (or `MigrationManager`) runs migrations `2.0.0` and `2.0.1`:

1. **Automatic Pre-Upgrade Backup Snapshots (`*_backup_v1`)**:
   * Before altering any existing table (`admin_accounts`, `users`, `dynamic_qrcodes`, `static_qrcodes`), the migrator creates a full structural and data copy with the suffix `_backup_v1` (e.g., `users_backup_v1`, `dynamic_qrcodes_backup_v1`, `static_qrcodes_backup_v1`).
   * If copying data into a snapshot fails, the migration aborts immediately before touching your live tables.
2. **Legacy `v1.x` Table & Column Normalization**:
   * Renames `admin_accounts` → `users` (if upgrading from `v1.x`).
   * Renames `user_name` → `username` and `admin_type` → `type`.
3. **Authentication & Session Hardening Columns**:
   * Adds `must_change_password TINYINT(1) NOT NULL DEFAULT 0` to `users`.
   * Adds `session_version INT(11) NOT NULL DEFAULT 1` to `users`.
   * Creates the `login_attempts` table for brute-force protection.
4. **QR Code Ownership Backfill & Foreign Keys**:
   * Adds `id_owner` to `dynamic_qrcodes` and `static_qrcodes` (if missing).
   * Automatically restores `id_owner` from `created_by` where `created_by` matches a valid user ID.
   * Assigns remaining unowned records to your selected operator ID (or normalizes to `NULL`), and adds `ON DELETE SET NULL ON UPDATE CASCADE` foreign key constraints.
5. **Legacy Static Content Normalization**:
   * Normalizes double-escaped HTML entities in `static_qrcodes.content` from older versions so they render cleanly through the new DOM whitelist sanitizer.
6. **Dynamic Identifier Collision Audit & Indexing (`2.0.1`)**:
   * Audits `dynamic_qrcodes.identifier` for any `NULL`, empty, `>32` char, or case-insensitive duplicate identifiers, repairs any invalid/colliding rows, narrows `identifier` to `VARCHAR(32) NOT NULL`, and adds a `UNIQUE KEY idx_identifier` index for fast `O(1)` lookups in `read.php`.
