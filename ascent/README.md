# Ascent

Landing page for Ascent — websites for local service businesses (plumbers, HVAC techs, electricians, roofers) in the US.

Built and run by Murodbek Rashidov.

## What's here

| File | What it is |
|---|---|
| `index.html` | The entire site. Self-contained — all CSS and JS are inline. No build step, no dependencies. |
| `404.html` | Not-found page. Vercel serves this automatically. |
| `robots.txt` | Lets search engines crawl everything. |

## Editing it

Open `index.html` in any editor, change it, save. That's the whole workflow — there is nothing to compile or install.

Once this repo is connected to Vercel, committing and pushing publishes the change automatically. Give it about a minute.

## The booking link

Near the bottom of `index.html`:

```js
var BOOKING_LINK = "";
```

Put a Cal.com URL between the quotes and **every** "Book a free call" button on the page points at it — nav, hero, offer, and the closing CTA. Leave it empty and they fall back to email instead. Nothing breaks either way.

## Portfolio links

The three cards in the Work section link to live demo sites hosted separately on Vercel:

- AquaFlow Plumbing — https://aquaflow-plumbing-ten.vercel.app
- IronPeak Roofing — https://ironpeak-roofing.vercel.app
- Voltmark Electric — https://voltmark-electric-bice.vercel.app

Those live in their own project folders under `Desktop\websites\`. If a demo's URL ever changes, update the `href` on its card in `index.html`.
