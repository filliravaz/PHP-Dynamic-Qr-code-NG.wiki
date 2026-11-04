# Static QR Code Types Reference

**Static QR codes** encode structured data directly into the QR code graphic. Because the payload is stored inside the image itself, Static QR codes work completely offline and do not rely on your server after generation.

**PHP-Dynamic-Qr-code-NG** supports **22 Static QR Code types** (implemented in [`src/lib/StaticQrcode/StaticQrcode.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/StaticQrcode/StaticQrcode.php) with client-side preview mirrors in [`src/dist/js/qr-preview.js`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/dist/js/qr-preview.js)).

---

## Quick Index of All 22 Types

1. [Text](#1-text)
2. [Email (`MATMSG`)](#2-email-matmsg)
3. [Phone (`TEL`)](#3-phone-tel)
4. [SMS (`SMSTO`)](#4-sms-smsto)
5. [WhatsApp (`wa.me`)](#5-whatsapp-wame)
6. [Skype](#6-skype)
7. [Location (`GEO`)](#7-location-geo)
8. [vCard 4.0](#8-vcard-40)
9. [MeCard *(New)*](#9-mecard-new)
10. [Event / Calendar (`iCalendar / ICS`)](#10-event--calendar-icalendar--ics)
11. [Bookmark (`MEBKM`)](#11-bookmark-mebkm)
12. [Wi-Fi (`WIFI`)](#12-wi-fi-wifi)
13. [PayPal](#13-paypal)
14. [Bitcoin (`BIP-21`)](#14-bitcoin-bip-21)
15. [Crypto — Ethereum, Solana, Monero *(New)*](#15-crypto--ethereum-solana-monero-new)
16. [SEPA Bank Transfer (`EPC069-08`) *(New)*](#16-sepa-bank-transfer-epc069-08-new)
17. [Pix Instant Payment (`EMVCo BR Code`) *(New)*](#17-pix-instant-payment-emvco-br-code-new)
18. [Telegram (`t.me`) *(New)*](#18-telegram-tme-new)
19. [Social Media Profiles *(New)*](#19-social-media-profiles-new)
20. [Meeting — Zoom, Teams, FaceTime *(New)*](#20-meeting--zoom-teams-facetime-new)
21. [Emergency Medical ID *(New)*](#21-emergency-medical-id-new)
22. [2FA Authenticator (`otpauth://`)](#22-2fa-authenticator-otpauth)

---

## Detailed Specification by Type

### 1. Text
Encodes plain UTF-8 text or URLs directly.
* **Required Fields**: `Text`
* **Encoded Payload**: Raw text string.

### 2. Email (`MATMSG`)
Opens the scanner's default email client with recipient, subject, and body pre-filled.
* **Required Fields**: `Email`, `Message`
* **Optional Fields**: `Subject`
* **Validation**: RFC email validation; escapes reserved characters (`;`, `:`, `\`).
* **Encoded Payload**:
  ```text
  MATMSG:TO:<email>;SUB:<subject>;BODY:<message>;;
  ```

### 3. Phone (`TEL`)
Prompts the user's phone to dial a telephone number.
* **Required Fields**: `Country Code` (e.g. `+1`, `+39`), `Phone Number`
* **Encoded Payload**:
  ```text
  TEL:<country_code><phone_number>
  ```

### 4. SMS (`SMSTO`)
Opens the SMS messaging app with the recipient phone number and text message pre-filled.
* **Required Fields**: `Country Code`, `Phone Number`, `Message`
* **Encoded Payload**:
  ```text
  SMSTO:<country_code><phone_number>:<message>
  ```

### 5. WhatsApp (`wa.me`)
Opens a WhatsApp chat with the target phone number and an optional pre-filled message.
* **Required Fields**: `Country Code`, `Phone Number`
* **Optional Fields**: `Message`
* **Encoded Payload**:
  ```text
  https://wa.me/<country_code><phone_number>?text=<url_encoded_message>
  ```

### 6. Skype
Initiates a Skype call to the specified username.
* **Required Fields**: `Skype Username`
* **Encoded Payload**:
  ```text
  skype:<username>?call
  ```

### 7. Location (`GEO`)
Opens the device's maps application at the exact geographic coordinates.
* **Required Fields**: `Latitude`, `Longitude`
* **Validation**: Numeric floating-point validation enforcing `Latitude` in `[-90, 90]` and `Longitude` in `[-180, 180]`.
* **Encoded Payload**:
  ```text
  GEO:<latitude>,<longitude>;
  ```

### 8. vCard 4.0
Creates a comprehensive digital business card that imports directly into iOS/Android Contacts.
* **Required Fields**: `Full Name`, `Phone`
* **Optional Fields**: `Nickname`, `Email`, `Website`, `Home Phone`, `Work Phone`, `Company`, `Role`, `Categories`, `Note`, `Photo URL`, `Address`, `City`, `Post Code`, `State`
* **Encoded Payload**: Standard RFC 6350 `BEGIN:VCARD` (`VERSION:4.0`) block generated via [`src/lib/vCard/vCard.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/vCard/vCard.php).

### 9. MeCard *(New)*
Creates a compact contact card using the NTT DoCoMo `MECARD` format (ideal for smaller, lower-density QR codes than full vCards).
* **Required Fields**: `Full Name`
* **Optional Fields**: `Reading / Pronunciation (SOUND)`, `Phone (TEL)`, `Email`, `Address (ADR)`, `Website (URL)`, `Memo / Note`
* **Validation**: Escapes reserved delimiters (`\`, `;`, `:`, `,`).
* **Encoded Payload**:
  ```text
  MECARD:N:<name>;SOUND:<reading>;TEL:<tel>;EMAIL:<email>;NOTE:<memo>;ADR:<address>;URL:<url>;;
  ```

### 10. Event / Calendar (`iCalendar / ICS`)
Adds a calendar event with timezone normalization to the user's calendar app.
* **Required Fields**: `Event Title`, `Start Date/Time`, `End Date/Time`
* **Optional Fields**: `Timezone` (defaults to `Europe/Berlin`), `Location`, `Description`, `URL`
* **Validation**: Parses dates in the selected IANA timezone and converts timestamps to `UTC` (`YYYYMMDDTHHMMSSZ`).
* **Encoded Payload**: Standard `BEGIN:VCALENDAR` / `BEGIN:VEVENT` (`VERSION:2.0`) block generated via [`src/lib/ICS/ICS.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/ICS/ICS.php).

### 11. Bookmark (`MEBKM`)
Prompts the browser/device to save a website bookmark.
* **Required Fields**: `URL`
* **Optional Fields**: `Title`
* **Encoded Payload**:
  ```text
  MEBKM:TITLE:<title>;URL:<url>;
  ```

### 12. Wi-Fi (`WIFI`)
Allows guests to join a Wi-Fi network automatically when scanned on iOS and Android.
* **Required Fields**: `Encryption` (`WPA`, `WPA2`, `WEP`, or `NOPASS`), `SSID`
* **Optional Fields**: `Password`
* **Validation**: Escapes special characters (`;`, `:`, `"`, `\`, `,`) in SSID and password strings.
* **Encoded Payload**:
  ```text
  WIFI:T:<WPA|WPA2|WEP|nopass>;S:<escaped_ssid>;P:<escaped_password>;;
  ```

### 13. PayPal
Generates a PayPal checkout / Buy Now / Add to Cart / Donation link.
* **Required Fields**: `Payment Type` (`_xclick` Buy Now, `_cart` Add to Cart, `_donations` Donate), `Email`, `Item Name`, `Amount`, `Currency` (`USD`, `EUR`, `GBP`, `JPY`, etc.)
* **Optional Fields**: `Item ID`, `Shipping`, `Tax Rate`
* **Validation**: Enforces currency-specific decimal precision (`0` decimals for `JPY`, `HUF`, `TWD`; up to `2` decimals for standard currencies).
* **Encoded Payload**: `https://www.paypal.com/webapps/xorouter?...` query string.

### 14. Bitcoin (`BIP-21`)
Generates a Bitcoin payment request URI compatible with BTC wallets.
* **Required Fields**: `BTC Address`, `Amount`
* **Optional Fields**: `Label`, `Message`
* **Validation**: Enforces positive numeric amounts with a minimum of `0.00000001` BTC (1 satoshi) and at most 8 decimal places.
* **Encoded Payload**:
  ```text
  bitcoin:<address>?amount=<amount>&label=<label>&message=<message>
  ```

### 15. Crypto — Ethereum, Solana, Monero *(New)*
Generates standards-compliant cryptocurrency payment URIs for altcoin wallets.
* **Required Fields**: `Cryptocurrency` (`Ethereum`, `Solana`, or `Monero`), `Wallet Address`
* **Optional Fields**: `Amount`, `Message / Note`
* **Format Details**:
  * **Ethereum (`EIP-681`)**: Converts amount to scientific wei notation (`ethereum:<address>?value=<amount>e18&message=<msg>`).
  * **Solana (`Solana Pay`)**: `solana:<address>?amount=<amount>&message=<msg>`.
  * **Monero**: `monero:<address>?tx_amount=<amount>&tx_description=<msg>`.

### 16. SEPA Bank Transfer (`EPC069-08`) *(New)*
Generates a European Payments Council **EPC QR code** (GiroCode / Stuzza) supported by European banking apps for instant EUR wire transfers.
* **Required Fields**: `Beneficiary Name` (max 70 chars), `IBAN`
* **Optional Fields**: `BIC / SWIFT` (optional for EEA countries; **required** for non-EEA SEPA countries like `CH`, `GB`, `MC`, `SM`), `Amount (EUR)` (`0.01` to `999999999.99`), `Remittance Information` (max 140 chars)
* **Validation**:
  * Full **ISO 13616 IBAN** country length check + **MOD-97-10 checksum verification**.
  * Verifies the IBAN country belongs to the 42-country SEPA zone and enforces ISO 9362 8/11-character BIC rules for non-EEA SEPA countries.
* **Encoded Payload**: Multi-line `BCD` / `002` / `SCT` EPC069-08 payload.

### 17. Pix Instant Payment (`EMVCo BR Code`) *(New)*
Generates a Brazilian Central Bank **Pix** payment QR code (`BR Code`).
* **Required Fields**: `Pix Key`, `Merchant / Beneficiary Name` (max 25 ASCII chars), `Merchant City` (max 15 ASCII chars)
* **Optional Fields**: `Amount (BRL)`, `Transaction ID (TxID)` (defaults to `***`, max 25 alphanumeric chars)
* **Validation**:
  * Validates DICT Pix key formats: **CPF** (11 digits), **CNPJ** (14 digits), **Email** (≤77 chars), **Phone** (E.164 `+55...`), or **EVP Random Key** (UUID v4).
  * Transliterates merchant name and city to ASCII and computes the **CRC16-CCITT (`0x1021`, init `0xFFFF`)** checksum in tag `6304`.

### 18. Telegram (`t.me`) *(New)*
Links directly to a Telegram user, bot, channel, or group with an optional pre-filled message.
* **Required Fields**: `Telegram Username` (alphanumeric + underscores, leading `@` stripped automatically)
* **Optional Fields**: `Message`
* **Encoded Payload**:
  ```text
  https://t.me/<username>?text=<url_encoded_message>
  ```

### 19. Social Media Profiles *(New)*
Generates profile deep links for major social networks with platform-specific handle validation.
* **Supported Platforms**:
  * **YouTube**: `https://youtube.com/@<handle>` (3–30 chars)
  * **Instagram**: `https://instagram.com/<handle>` (1–30 chars)
  * **LinkedIn**: `https://linkedin.com/in/<handle>` (3–100 chars)
  * **X (Twitter)**: `https://x.com/<handle>` (1–15 chars)
  * **TikTok**: `https://tiktok.com/@<handle>` (2–24 chars)
  * **Custom URL**: Direct `http://` or `https://` profile link.

### 20. Meeting — Zoom, Teams, FaceTime *(New)*
Creates one-scan join links for video calls and conferences.
* **Supported Platforms**:
  * **Zoom**: `https://zoom.us/j/<numeric_meeting_id>?pwd=<password>` (or direct invitation URL).
  * **Microsoft Teams**: Direct `https://teams.microsoft.com/...` meeting invitation URL.
  * **FaceTime**: `facetime:<apple_id_or_phone>` (or direct FaceTime link).

### 21. Emergency Medical ID *(New)*
Encodes a human-readable Emergency Medical ID card (`ICE`) readable by any smartphone camera without internet access.
* **Required Fields**: `Patient Full Name`
* **Optional Fields**: `Blood Type`, `Allergies`, `Medications`, `Emergency Contact`, `Medical Notes`
* **Encoded Payload**:
  ```text
  --- EMERGENCY MEDICAL ID ---
  Name: <name>
  Blood Type: <blood_type>
  Allergies: <allergies>
  Medications: <medications>
  Emergency Contact: <emergency_contact>
  Notes: <notes>
  ```

### 22. 2FA Authenticator (`otpauth://`)
Generates a Two-Factor Authentication enrollment QR code compatible with Google Authenticator, Authy, 1Password, Bitwarden, and Ente Auth.
* **Required Fields**: `Algorithm / Type` (`totp` or `hotp`), `Secret Key` (Base32 `A-Z2-7=`), `Label` (e.g. `Example:alice@domain.com`)
* **Optional Fields**: `Issuer`
* **Encoded Payload**:
  ```text
  otpauth://<totp|hotp>/<label>?secret=<base32_secret>&issuer=<issuer>
  ```
