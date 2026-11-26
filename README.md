# Zbory

A packing list for families who travel with kids. Answer a few questions about who is going, your children's ages and the trip, and Zbory builds a list for everyone: you, your partner and each child.

Live: https://zbory.pages.dev

## What it does

- **Who is travelling.** Adults and kids with names, optional special needs (medicine, a prosthesis, a sleep device) and the things you always forget.
- **About each child.** Diapers, feeding, sleep, getting around and health, asked only where they matter for the child's age.
- **The trip.** Destination with suggestions, dates in a range calendar, transport and kind of trip.
- **Everything look right?** A summary of all answers with links back to each step.
- **The list.** One column per person, scrolling sideways, or grouped by category. Tick things off, add or remove items, save the list on this device.

## Files

- `zbory-design.html` — the whole prototype in one file (HTML, CSS and JavaScript)
- `fonts/` — Suisse Intl font files used by the page

## Deploy

The site runs on Cloudflare Pages:

```bash
mkdir -p dist && cp zbory-design.html dist/index.html && cp -r fonts dist/
npx wrangler@4.40.0 pages deploy dist --project-name zbory --branch main
```
