# Danielle Angelo Malixi — Automation Portfolio

Live site: https://daniellemalixi-portfolio.vercel.app

Portfolio for GoHighLevel lead systems and workflow automation (Zapier, Make, n8n, Google Apps Script, Gemini).

## What's on the page

In order: hero (with the lead-workflow card from the demo build), the tools strip, then

1. **Work**: the GoHighLevel lead system (demo for a fictional company) and Snip to Document (Apps Script + Gemini), each with a problem / build / result summary and the full write-up behind "Read the full case study". Live demos from `TRY_IT` appear under them; while it's empty, a small "being built" strip shows and the "Try it" nav link is hidden.
2. **Services**: three ways to work together, with starter rates
3. **Process**: four steps
4. **About**: bio, quick facts, a condensed background timeline, toolkit and certifications, and a drawer with the design and spreadsheet samples
5. **FAQ** and **Contact**

## How it's built

One static `index.html`. React 18 is loaded from unpkg, so there's no build step. Hosted on Vercel.

## Editing

Settings are at the top of the script in `index.html`:

- `BOOKING_URL`: paste a Calendly or GHL calendar link. While it's empty, the main buttons open an email.
- `TRY_IT`: your live demos. There's a commented example entry right above it.
- `SERVICES[].price`: leave as `''` to show "Starter rate · quoted after a short call", or set a price like `'From $150'`.

Content lives in the arrays below the settings: `TRY_IT`, `SERVICES`, `STEPS`, `FAQ`, `EXPERIENCE` / `EDUCATION` (the `short` line shows in the background timeline), `TOOLS`, `CERTS`, `CASES` (`pbr` and `gallery` drive the case-study cards), `DESIGNS`, `SPREADSHEETS` and `SOCIAL`. The hero workflow card is `HERO_FLOW`.

## Other files

`robots.txt`, `sitemap.xml`, `favicon.svg`, `og-image.jpg` (link preview), `404.html`, `vercel.json` (image caching).
