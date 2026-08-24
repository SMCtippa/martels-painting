# Martel's Painting

Static marketing site for Martel's Painting (Dayton, OH). Plain HTML/CSS/JS, no build step.

## Local preview

```bash
python3 -m http.server 8946
```

Then open http://localhost:8946

## Contact info

Phone `(937) 296-6566` and address `1406 Arbor Ave, Dayton, OH 45420` were found via a web search
across business directories (Networx, BBB, Homeyou) and are wired up in the header, hero, footer,
and contact section (`tel:` links) — worth confirming both are still current on the call.

No business email was found, so the site is phone-only for now (no `mailto:` links).

Services listed (interior/exterior painting, cabinet refinishing, drywall repair, commercial
painting, deck/fence staining) are a reasonable default set for a Dayton painting outfit — worth
confirming the exact list with them on the call.

## Logo

No real logo was available, so `assets/logo.svg` is a simple hand-built paint-can icon in a
purple/gold palette as a placeholder mark. Swap in their real logo once you have a file:

1. Save the real logo as `assets/logo.png` (or re-export as `assets/logo.svg`).
2. Update the `src="assets/logo.svg"` references in `index.html` (header, footer, and the
   `<link rel="icon">` favicon tag) to point at the new file.

## Contact form

The quote request form posts to Formspree. Before it will actually send email, replace
`YOUR_FORM_ID` in the form's `action` attribute in `index.html` with a real Formspree form ID
(sign up free at https://formspree.io) — you'll need an inbox to receive submissions, even a free
Gmail created just for this works.

## Deploy

Static site — deploys to Vercel, Netlify, or GitHub Pages with zero configuration.
