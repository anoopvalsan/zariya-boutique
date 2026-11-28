# Zariya Boutique

A responsive boutique discovery website for women and children, hosted on GitHub Pages at https://boutique.zedqhub.com.

## Run locally

Run `python3 -m http.server 4173` in this folder, then visit http://localhost:4173.

No build step or dependencies are required. The site uses HTML, CSS, vanilla JavaScript, Google Fonts and local campaign imagery.

## Features

- Collection filters, search and design details
- Favourites stored locally in the visitor’s browser
- Consultation brief generator with a text download; no form submission or backend
- Responsive layouts, native accessible dialogs, keyboard controls and reduced-motion support

## Deployment

GitHub Pages: deploy the root of the `main` branch. The CNAME file configures `boutique.zedqhub.com`. DNS should contain a DNS-only CNAME for `boutique` pointing to `anoopvalsan.github.io`.

## Content and imagery

Images are AI-generated campaign illustrations, not a verified product catalogue. Pricing and contact details have intentionally not been invented. Add real contact details when available.

Built-in imagegen was used for assets/hero.png and assets/collections.png. Prompts: a South Asian mother and daughter in coordinated dusty rose occasionwear in a pink heritage courtyard; and a six-panel Indian fashion campaign showing sage salwar, burgundy anarkali, rose saree, pink frock, green girls’ lehenga and lilac gown. No text or watermarks.

## Campaign revision

The hero uses a panoramic Kerala courtyard campaign. Six separate 1024 × 1536 portraits replace the contact sheet, rendered with `object-fit: contain` so photographs retain natural proportions. Floral SVG dividers reflect the supplied reference.

New imagery was generated with built-in imagegen: `assets/hero-v2.png` (mother in teal anarkali and daughter in yellow pattu pavada in a modern Kerala courtyard), and `assets/look-0.png` through `assets/look-5.png` (ivory kasavu kurta/palazzo, peacock teal anarkali, coral saree, yellow frock, magenta pattu pavada and powder blue dress). Each prompt requested full-length realistic proportions, natural daylight, no text and no watermark. Original generation prompts and asset names are documented here for reproducibility.
