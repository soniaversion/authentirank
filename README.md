# AuthentiRank — by Jacky Chou

Standalone landing page for **AuthentiRank**, the 14-day page-1 ranking system from Jacky Chou (Indexsy + Version SEO).

## Stack
- Static HTML + inline CSS — no build step, no JS framework
- Calendly embed for booking the free trial call
- Hosted on Vercel

## Local preview
```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy
Auto-deploys to Vercel on push to `main`.

## Structure
- `index.html` — single-page site (hero / 3-step method / vs-table / case studies / Jacky / eligibility / FAQ / Calendly / footer)
- `images/jacky.jpg` — operator headshot
- `vercel.json` — security headers + image caching

## Calendly
Embed source: `https://calendly.com/glenversionso/30-mins-with-indexsy`. Update the iframe `src` in `index.html` to change.
