# The Loft — Kashmir A-frame cabin website

A responsive React + Vite marketing and direct-enquiry website built around the supplied property photographs and logo.

## Run locally

```bash
npm install
npm run dev
```

## Build for deployment

```bash
npm run build
npm run preview
```

Upload the contents of `dist/` to your hosting provider after building.

## Before publishing

1. Open `src/main.jsx`.
2. Replace `REPLACE_WITH_PROPERTY_WHATSAPP_NUMBER` in `WHATSAPP_NUMBER` with the property's WhatsApp number in international format, digits only (example format: `91XXXXXXXXXX`).
3. Confirm that the displayed starting rate of **₹16,000** is correct and clarify whether it is per night, per stay, or a package. The website currently displays it as a starting rate without assigning a duration.
4. Confirm the Google Maps pin/location link. It currently opens a Google Maps search for The Loft Cottages on the Srinagar–Gulmarg Highway.

## Included

- Responsive desktop and mobile layouts
- Supplied logo and optimized property images (WebP)
- Animated hero, editorial image layouts and seasonal sections
- Click-to-expand photo gallery
- Direct WhatsApp enquiry form with dates, guest count and contact details
- Email and Instagram links
- Reduced-motion accessibility support
