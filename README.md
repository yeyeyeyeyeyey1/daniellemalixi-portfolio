# Danielle Angelo Malixi — Automation Portfolio

Live site: https://daniellemalixi-portfolio.vercel.app

Portfolio for GoHighLevel lead systems and workflow automation (Zapier, Make, n8n, Google Apps Script, Gemini).

## What's on the page

1. **Home**: tool pills, "Hello, I'm Danielle.", and an animated map of the GoHighLevel demo build (`MAP_NODES`, `MAP_WIRES`; `MAP_SM` is the phone layout)
2. **About**: a short statement and three numbers (`ABOUT_STATS`)
3. **Projects**: a card carousel (the two builds, social media designs, spreadsheets). Picking a card shows its details below; the builds have a full case study behind "Read the full case study". Live demos from `TRY_IT` appear under it; while it's empty, a short "on the way" note shows.
4. **Services**: the three packages plus process steps
5. **Background**: photo, quick facts, experience and education, toolkit and certifications
6. **FAQ** and **Contact**, then a footer with local time (UTC+8)

## Motion

- **Intro screen**: "Hello" in a few languages, then a curtain lifts with a curved edge. Once per visit.
- **Smooth scrolling**: [Lenis](https://github.com/darkroomengineering/lenis) (MIT), the engine locomotive-scroll v5 is built on. It's kept in `vendor/lenis.min.js`, so the site doesn't depend on a CDN for it.
- **Parallax**: elements with `data-speed` move slightly slower or faster than the page; `data-speed-x` drifts sideways as you scroll (hero text). Desktop only.
- **Entrances**: elements with `data-reveal` fade and rise once when they come into view; the nav items and hero come in one after another.
- **Carousel**: tilt and glare on hover, drag with the mouse, swipe on touch.

Everything above switches off for visitors who turn on "reduce motion" in their device settings, and keyboard scrolling keeps working.

## Design

Black, white and blue: `--blue` (#60A5FA) with a light-to-dark blue gradient for names and numbers. Clash Grotesk (Fontshare) for display words, Inter for text. The logo is a speech bubble with a check ("lead answered"); `favicon.svg` is the same drawing.

Layout and feel are inspired by [wendoj/developer-portfolio](https://github.com/wendoj/developer-portfolio) (MIT). This site is a hand-written rebuild in one HTML file, with no Next.js, Tailwind or 3D scene.

## How it's built

One static `index.html`. React 18 is loaded from unpkg, so there's no build step. Hosted on Vercel.

## Editing

Settings are at the top of the script in `index.html`:

- `BOOKING_URL`: paste a Calendly or GHL calendar link. While it's empty, "Get in touch" opens the email window (Gmail, copy address, or mail app).
- `TRY_IT`: your live demos. There's a commented example entry right above it.
- `GHL_LIVE`: the GoHighLevel demo's landing page and booking calendar buttons. Switched off (`false`) because those pages returned 404; set it to `true` once they're republished, and update `GHL_LANDING` / `GHL_BOOKING` if the links changed.
- `SERVICES[].price`: leave as `''` to show "Starter rate, quoted after a short call", or set a price like `'From $150'`.

Content lives in the arrays below the settings: `SERVICES`, `STEPS`, `FAQ`, `EXPERIENCE` / `EDUCATION` (the `short` line shows in the timeline), `TOOLS`, `CERTS`, `CASES` (`cardCap`, `kind`, `pbr`, `gallery` and `stats` drive the project cards and details), `DESIGNS`, `SPREADSHEETS` and `SOCIAL`.

## Other files

`vendor/lenis.min.js`, `robots.txt`, `sitemap.xml`, `favicon.svg`, `og-image.jpg` (link preview), `404.html`, `vercel.json` (image caching).
