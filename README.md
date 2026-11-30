# MineAtlas QR Generator



MineAtlas QR Generator is a self-contained, client-side QR code studio built in a single HTML file. It lets you generate, style, inspect, and export scannable QR codes in real time without sending any data to a server.



## Pages & Navigation



The app is organized into four dedicated pages accessible from the top navigation bar:



- **1. Generator**: Build QR payloads (URL/Text, Wi-Fi, vCard, Email/SMS), add optional UTM campaign parameters, or load quick examples with live preview.

- **2. Design Studio**: Customize matrix & corner geometry, center branding emblems, sticker frame captions, solid or gradient color palettes, export resolution, and error correction levels.

- **3. Batch Export**: Enter up to 12 lines in the batch queue and generate a grid of styled QR cards with individual PNG downloads.

- **4. History & Presets**: Reload recent QR codes saved in `localStorage` or launch quick-start templates for Guest Wi-Fi, Business vCard, or Support Email.



## Core Features



- **Self-Contained QR Engine**: Implements ISO/IEC 18004 Byte-mode encoding (UTF-8, Versions 1-40, Error Correction Levels L/M/Q/H, Reed-Solomon GF(256), and optimal 8-mask penalty scoring) directly in JavaScript with no external QR library required at runtime.

- **URL / Text Builder**: Live character counter, automatic payload type detection, and optional UTM campaign parameter builder (`utm_source`, `utm_medium`, `utm_campaign`).

- **Wi-Fi Builder**: Generates `WIFI:` QR strings with SSID, password, security type (`WPA/WPA2/WPA3`, `WEP`, or Open), and hidden-network support.

- **vCard 3.0 Builder**: Encodes full name, organization, phone number, email, and website into a standard `BEGIN:VCARD` contact card.

- **Email / SMS Builder**: Builds `mailto:` links with pre-filled recipient, subject, and body.

- **Module & Corner Geometry**: Choose `Square`, `Round`, `Dots`, or `Gem` (diamond) data modules, and `Square`, `Rounded`, or `Circle` finder eyes.

- **Branding & Sticker Frame**: Add a center emblem (`MineAtlas Compass`, `Lightning Bolt`, `Star Emblem`, or `Wi-Fi Symbol`, automatically bumping error correction to `H`) and an optional bottom caption rendered directly into exported files.

- **Colors & Gradients**: Solid or linear-gradient foreground colors, custom background color, curated palette swatches, and live contrast checking.

- **Export & Diagnostics**: Download PNG (`180px` to `600px`) or SVG, copy the QR image or encoded text to the clipboard, toggle the **Scan FX** laser animation, and inspect matrix version, mask pattern, and readability score.

- **Dark & Light Theme**: Toggle between light and dark UI modes from the header.



## How to Run



1. Open `qr-code-generator.html` directly in any modern web browser (Chrome, Firefox, Safari, or Edge).

2. Type a URL or text on the **1. Generator** page and watch the QR code update live on the right.

3. Switch to **2. Design Studio** to customize shapes, colors, badges, or captions, then export as **PNG** or **SVG**.



## Technical Stack



- **HTML5 & Canvas API**: High-DPI QR rendering and PNG export

- **Inline SVG Generation**: Resolution-independent vector downloads

- **Tailwind CSS (3.4.17) & Lucide Icons (0.460.0)**: Responsive styling and iconography via CDN

- **Browser `localStorage`**: Persistent recent QR history with safe fallback

Here is our site! :  https://cropsecrack.github.io/MineAtlas-QRgenerator/
