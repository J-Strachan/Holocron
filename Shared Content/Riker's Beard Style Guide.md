---
isCurrent: false
needsUpdating: true
---

# Riker's Beard — Brand Style Guide Template

---

## 1. Brand Overview & Identity

- **Brand Name:** Riker’s Beard
- **Tagline:** `[Insert Tagline, e.g., "Tame the Wild. Master the Mane."]`
- **Mission Statement:** `[Insert 1–2 sentences describing what the company does—e.g., men's grooming products, barbershop chain, or beard care subscription—and who it serves.]`
- **Brand Voice & Tone:** `[Insert 3–4 adjectives, e.g., Rugged, Witty, Approachable, Confident]`
  - **Do:** `[e.g., Use plain, bold language with a touch of humor.]`
  - **Don't:** `[e.g., Use overly clinical jargon or pretentious luxury buzzwords.]`

---

## 2. Logo Usage & Variations

Your uploaded assets show a **progression system** from neat and groomed (`Logo 1`) to wild and untamed (`Logo 5`), plus a novelty/special-edition variant (`Logo 6`). Document how each file is deployed across your UI or product line:

| Asset | File Link | Visual Style | Intended Use Case |
| :--- | :--- | :--- | :--- |
| **Primary Logo** | `![[Logo 2.png]]` / `![[Logo 3.png]]` | Classic, balanced beard & hair | Main website header, invoices, primary packaging, and official documents |
| **Minimal Variant** | `![[Logo 1.png]]` | Crisp, structured blocks | Small UI spaces, favicons, app icons, and embroidery where fine hairlines get lost |
| **Progressive Tiers** | `Logo 1` – `Logo 5` | Clean-cut to wild & bushy | Product strength levels (e.g., Light Hold to Heavy Balm), loyalty tiers, or growth trackers |
| **Special Edition** | `![[Logo 6.png]]` | Tentacle / Cthulhu-style beard | Limited-edition drops, Halloween/novelty promos, or Easter-egg UI states |

### Logo Placement Rules
- **Clear Space:** Maintain a minimum padding buffer of `[e.g., 20px or 1x the height of the letter 'R']` around all sides of the logo.
- **Minimum Size:** Do not scale detailed logos (`Logo 2`–`Logo 6`) below `[e.g., 80px]` wide on screen; switch to `Logo 1` for smaller UI elements.
- **Logo Misuse (Never Do):**
  - Never stretch, skew, or rotate the emblem.
  - Never alter the internal brown/amber hair shading.
  - Never place the dark brown wordmark directly onto a dark background without a light container or badge.

---

## 3. Colour Palette

Your palette uses a warm, monochromatic brown spectrum paired with high-contrast text colors.

### Background & Brand Browns (Darkest to Lightest)

| Swatch Role | Hex Code | RGB (IT Specs) | Suggested UI / Print Application |
| :--- | :--- | :--- | :--- |
| **Espresso Dark** | `#34150B` | `rgb(52, 21, 11)` | Primary dark backgrounds, footers, wordmark text |
| **Roasted Bean** | `#3B1B0E` | `rgb(59, 27, 14)` | Secondary dark containers, navigation bars |
| **Mahogany** | `#4F2E1F` | `rgb(79, 46, 31)` | Cards, borders on dark mode, shadow accents |
| **Chestnut** | `#6F4424` | `rgb(111, 68, 36)` | Mid-tone surfaces, secondary buttons, icons |
| **Amber Bronze** | `#AE6F3C` | `rgb(174, 111, 60)` | Primary interactive elements, active states |
| **Warm Ochre** | `#D18F4F` | `rgb(209, 143, 79)` | Highlights, hover states, badges |
| **Golden Tan** | `#DC955F` | `rgb(220, 149, 95)` | Subtle accents, borders, light highlights |

### Typography & Surface Colours

| Colour Name | Hex Code | Usage Rule |
| :--- | :--- | :--- |
| **Pure Black** | `#000000` | Body text on white or uncolored documents |
| **Soft Cream** | `#F5EFD6` | Primary text when placed over dark browns (`#34150B` – `#6F4424`) |
| **Pure White / Off-White** | `#FFFFFF` / `#F4F5F6` | Standard document background and logo canvas |

> [!tip] Accessibility Check (WCAG Contrast)
> `#F5EFD6` on `#34150B` yields a contrast ratio of **14.2:1** (AAA compliant). Avoid putting `#F5EFD6` text on the lightest tans (`#D18F4F` or `#DC955F`), as contrast drops below readable limits.

---

## 4. Typography

Your logo uses a clean, geometric/rounded sans-serif typeface (`Riker's Beard`). Pair it with matching web-safe or Google Fonts for your IT deliverables:

- **Primary Headings (`H1`, `H2`):** `[Insert Font, e.g., Montserrat or Nunito Sans — Bold (700)]`
  - *Usage:* Page titles, hero banners, product names.
- **Subheadings (`H3`, `H4`):** `[Insert Font, e.g., Montserrat — SemiBold (600)]`
  - *Usage:* Section headers, card titles, navigation links.
- **Body Copy:** `[Insert Font, e.g., Open Sans or Inter — Regular (400)]`
  - *Usage:* Paragraphs, product descriptions, documentation.
- **Monospace / Code:** `[Insert Font, e.g., Fira Code or Consolas]`

### Type Scale Example
- **H1:** `36px` / Line-height `1.2`
- **H2:** `28px` / Line-height `1.3`
- **Body:** `16px` / Line-height `1.6`
- **Caption / Small:** `12px` / Line-height `1.4`

---

## 5. UI & Digital Component Guidelines

- **Buttons:**
  - **Primary CTA:** Background `#AE6F3C` (hover `#D18F4F`), text `#F5EFD6`, border-radius `6px`.
  - **Secondary CTA:** Transparent background, `2px solid #4F2E1F` border, text `#34150B`.
- **Imagery & Photography Style:** `[e.g., Warm lighting, natural wood textures, high-contrast portraits, clean studio product shots on #F5EFD6 backgrounds.]`
- **Iconography:** `[e.g., Thick-stroke line icons (2px weight) with rounded caps to match the logo's typography.]`

---

## 6. Document & File Naming Conventions

- **Official Brand Spelling:** `Riker's Beard` 
- **Asset Naming Format:** `[Brand]_[AssetType]_[Variant]_[ColorMode].[ext]`
  - *Example:* `RikersBeard_Logo_Primary02_FullColor.png`