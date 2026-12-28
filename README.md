# Aura Wellness Spa — Static Website

A responsive, editorial luxury spa website for **Aura Wellness Spa** (Banjara Hills, Hyderabad), built strictly with:

- HTML5 (semantic markup)
- Tailwind CSS (CDN)
- Vanilla JavaScript
- Google Fonts (`Cormorant Garamond` & `DM Sans`)

No frameworks, no build tools, and no backend dependencies required.

## Project Structure

```text
aura-wellness-spa/
├── index.html
├── assets/
│   ├── images/
│   └── icons/
└── README.md
```

## Running Locally

Open `index.html` directly in any modern browser, or serve the folder with a lightweight local server:

```bash
cd aura-wellness-spa
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Sections Included

1. **Header & Navigation** — Transparent editorial header over the hero with a `Massages` dropdown menu and responsive mobile slide-out drawer.
2. **Hero Section** — Full-width cinematic warm-toned hero with serif typography, dual CTAs, Banjara Hills location pin, and the circular *Premium Wellness Spa* emblem.
3. **Trust Features Strip** — 4-column desktop / 2-column mobile feature strip with thin vertical dividers and custom line icons.
4. **Massage Services Grid** — Asymmetric desktop split with the 4-card top row and 3-card wider bottom row covering all 7 signature massages, each with a detail modal linking to the enquiry form.
5. **The Aura Experience** — Upright editorial split pairing a calm spa room photograph with a 4-item numbered list (`01`–`04`).
6. **Your Visit, Made Simple (The Journey)** — Horizontal 4-step connecting timeline on desktop adapting into a clean vertical step-by-step timeline on tablet and mobile.
7. **About Aura** — 3-part editorial band featuring spa interior photography, brand overview with 3 icon highlights, and serene treatment imagery.
8. **Special Offers Banner** — Dark espresso promotional strip with antique gold accents and botanical line art.
9. **Gallery** — Balanced band with a 3-photo interactive lightbox gallery (keyboard arrows & Escape supported).
10. **Guest Experiences** — Dark espresso editorial showcase with a featured review slot, two desktop previews, arrow/dot controls, and mobile swipe support using honest editable placeholders only.
11. **Frequently Asked Questions** — Two-column editorial layout with an accessible, single-open 8-question accordion (`01`–`08`).
12. **Appointment Enquiry Section** — Dark moody photographic backdrop with the champagne enquiry card, iOS-safe input sizing, accessible validation, and WhatsApp enquiry launch (`+91 88820 94597`).
13. **Footer** — 4-column deep espresso footer with quick links, contact info, opening hours, botanical corner detail, and copyright bar.

## Verified Business Details (from aurawellnessspa.net)

- **Phone / WhatsApp**: `+91 88820 94597`
- **Address**: Building 8, Delta Seacon, 3rd Floor, Unit 2-618/2, Road No. 11, Avenue 4, Banjara Hills, Hyderabad, Telangana 500034
- **Opening Hours**: Open every day (Monday – Sunday), `10:00 AM – 9:00 PM`
- **Google Maps Listing**: https://www.google.com/maps?cid=3921279990624659423
- **Official Rating**: `4.7★ on Google` (displayed on the official homepage)
- **Published Offer**: Flat `20% OFF` on every massage (limited-time offer — mention it when booking)

## Items to Confirm Before Publishing

- **Photography**: Visual assets in `assets/images/` are art-directed generated spa imagery matching the reference aesthetic, plus two licensed stock photos (`service-thai.jpg` from Wikimedia Commons and `service-deep-tissue.jpg` from Unsplash). They are representative editorial visuals, not documentary photos of the physical premises. Replace with genuine photography of the Banjara Hills spa when available.
- **Testimonials**: Replace the sample reflection copy in `#reviews` once you select specific verified customer quotes and names to feature.
- **Social Media Links**: Footer social icon URLs are left unlinked until verified official profile URLs are supplied (no social URLs were listed on `aurawellnessspa.net`).
- **Enquiry Form**: Since there is no backend, submitting the form opens WhatsApp (`wa.me/918882094597`) with the pre-filled enquiry message and displays a clear note that the appointment is not yet confirmed.
