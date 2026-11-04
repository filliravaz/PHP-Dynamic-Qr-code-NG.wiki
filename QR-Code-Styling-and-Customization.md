# QR Code Styling & Customization

**PHP-Dynamic-Qr-code-NG** includes a custom-built visual rendering pipeline ([`src/lib/Qrcode/Qrcode-endroid.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/lib/Qrcode/Qrcode-endroid.php)) powered by `endroid/qr-code`, paired with an interactive client-side **Live Preview** ([`src/dist/js/qr-preview.js`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/dist/js/qr-preview.js)).

All styling options are available for both **Dynamic** and **Static** QR codes.

---

## 1. Interactive Real-Time Live Preview

Located on the right side of the **Add Dynamic QR Code** and **Add Static QR Code** pages ([`src/includes/qr_live_preview_card.php`](https://github.com/filliravaz/PHP-Dynamic-Qr-code-NG/blob/master/src/includes/qr_live_preview_card.php)):

* **Instant Feedback**: Updates automatically as you type form fields, switch static QR tabs, pick colors, adjust sliders, or upload a logo.
* **Accurate Parity**: The client-side SVG preview engine replicates the exact payload formatting, gradient math, module rounding, eye marker coloring, and logo punchout geometry used by the server-side PHP renderer.

---

## 2. Core QR Parameters

| Option | Form Field | Values | Default | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Foreground Color** | `foreground` | Hex `#RRGGBB` | `#000000` | Primary module color (or start color when a gradient is enabled). |
| **Background Color** | `background` | Hex `#RRGGBB` | `#ffffff` | Quiet zone and background color. |
| **Precision / ECC** | `level` | `L` (7%), `M` (15%), `Q` (25%), `H` (30%) | `M` | Error Correction Capability. Automatically upgraded to `H` (30%) when a custom or preset logo is embedded. |
| **Size (px)** | `size` | `150`, `200`, `300`, `400`, `500`, `600`, `800`, `1000` | `300` | Output image dimensions in pixels. |
| **Output Format** | `format` | `png`, `svg`, `webp`, `jpeg` | `png` | Vector (`svg`) or raster (`png`, `webp`, `jpeg`). |

---

## 3. Color Modes & Gradients

Under **Color Styling, Gradients & Eye Markers**:

### Solid Single Color (`gradient_type = none`)
Renders all QR data modules using the **Foreground Color**.

### Linear Gradient (`gradient_type = linear`)
Interpolates smoothly between **Foreground Color** (Color 1) and **Gradient Secondary Color** (`gradient_color`, Color 2) across the QR matrix:
* **Rotation Angle (`gradient_angle`)**: Adjustable from `0°` to `360°` in `5°` increments (with quick-select buttons for `0°`, `45°`, `90°`, `135°`, `180°`).
* **Gradient Balance (`gradient_balance`)**: Adjustable from `10%` to `90%` (default `50%`). Shifts the midpoint transition stop between Color 1 and Color 2.

### Radial Gradient (`gradient_type = radial`)
Radiates outward from the center of the QR code (`Foreground Color` at the center → `Gradient Secondary Color` at the outer edges), using the **Gradient Balance** slider to control the inner focal radius.

---

## 4. Custom Eye / Corner Marker Coloring

Every QR code has three large `7×7` finder patterns ("eyes") in the top-left, top-right, and bottom-left corners.

Checking **Customize Eye / Corner Marker Colors independently** (`custom_eyes_enabled = 1`) enables two separate color pickers:
* **Outer Eye / Corner Frame Color (`eye_outer`)**: Colors the outer `7×7` ring of all three finder patterns.
* **Inner Eye / Pupil Dot Color (`eye_inner`)**: Colors the inner `3×3` center dot of all three finder patterns.

Both raster (`PNG`/`WebP`/`JPEG`) and vector (`SVG`) outputs precisely isolate the three `7×7` finder regions so gradients and module rounding never distort the finder patterns or reduce scan reliability.

---

## 5. Block / Module Styles (`round_block`)

* **Square (`margin`)**: Classic sharp square QR modules with zero gap between adjacent dark modules.
* **Dots / Circles (`shrink`)**: Renders data modules as circular dots while keeping the three `7×7` corner finder frames crisp for fast camera lock.
* **Rounded Modules (`rounded`)**: Renders softened, rounded-corner modules (`rx`/`ry` in SVG and anti-aliased supersampled rounded rectangles in GD/Imagick).

---

## 6. Embedded Logos & Preset Emblems

### Custom Logo Upload (`logo_file`)
* **Supported Formats**: `PNG`, `JPEG`, `WebP` (up to `5 MB`, verified via `finfo` MIME inspection and `getimagesize` dimension bounds up to `4096×4096` px).
* **Automatic Temp Cleanup**: Uploaded temporary logo files are tracked and deleted immediately after compositing.

### 14 Built-in Preset Emblems (`preset_logo`)
Located in `src/dist/img/presets/`:
* `whatsapp`, `telegram`, `youtube`, `instagram`, `x-twitter`, `linkedin`, `paypal`, `bitcoin`, `ethereum`, `wifi`, `link`, `phone`, `email`.

### Emblem Shape (`logo_shape`) & Logo Scale (`logo_scale`)
* **Emblem Shape (`logo_shape`)**:
  * `Circle / Round` (`circle`)
  * `Rounded Square` (`rounded`)
  * `Square` (`square`)
  * `None / Transparent` (`none`)
* **Logo Scale (`logo_scale`)**: Adjustable slider from **`15%` to `35%`** of the QR code width (default `20%`).
* **Background Punchout & ECC Auto-Elevation**:
  * The renderer clears a clean background pad (matching your QR background color and chosen `logo_shape`) behind the emblem so QR modules do not bleed through transparent icons.
  * Whenever a logo is active, Error Correction is automatically elevated to **`H` (30% recovery)** so scanners can read the QR code effortlessly.
