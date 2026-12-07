# Danielle Angelo Malixi — Automation Portfolio

Live site: https://daniellemalixi-portfolio.vercel.app

Portfolio for GoHighLevel lead systems and workflow automation (Zapier, Make, n8n, Google Apps Script, Gemini).

## What's on the page

- **Services**: three ways to work together, with starter rates
- **Try it yourself**: live automations visitors can run (add them to `TRY_IT` in `index.html`; empty shows a "coming soon" panel)
- **Builds explained**: the GoHighLevel lead system (demo for a fictional company) and Snip to Document (Apps Script + Gemini)
- Process, FAQ, about, skills, design and spreadsheet samples, contact

## How it's built

One static `index.html`. React 18 is loaded from unpkg, so there's no build step. Hosted on Vercel.

## Editing

Settings are at the top of the script in `index.html`:

- `BOOKING_URL`: paste a Calendly or GHL calendar link. While it's empty, the main buttons open an email.
- `TRY_IT`: your live demos. There's a commented example entry right above it.
- `SERVICES[].price`: leave as `''` to show "Starter rate · quoted after a short call", or set a price like `'From $150'`.

Content lives in the arrays below the settings: `TRY_IT`, `SERVICES`, `STEPS`, `FAQ`, `EXPERIENCE`, `CASES`, `DESIGNS`, `SPREADSHEETS` and `SOCIAL`.

## Other files

`robots.txt`, `sitemap.xml`, `favicon.svg`, `og-image.jpg` (link preview), `404.html`, `vercel.json` (image caching).
