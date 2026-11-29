# bacon.

A bacon cure ratio calculator. Weigh your pork belly, get exact salt, sugar and curing salt amounts, plus spice blends and directions. Your weight is remembered, so the recipe is always one tap away.

**Live:** [bacon.laurencewalshe.dev](https://bacon.laurencewalshe.dev)

## Features

- Enter belly weight in grams, kilograms or pounds
- Cure amounts calculated from fixed ratios (sea salt 2.5%, demerara 2%, Prague Powder #2 0.25%)
- Spice blend suggestions and step-by-step curing directions
- Weight and unit saved in `localStorage` between visits
- Light ("Brunch") and dark ("Griddle") themes, following system preference until you pick one

## Built with

- [Svelte 5](https://svelte.dev) (runes: `$state`, `$derived`, `$effect`)
- [Vite](https://vite.dev)
- Plain CSS, with [Fredoka](https://fonts.google.com/specimen/Fredoka) and [Nunito](https://fonts.google.com/specimen/Nunito) from Google Fonts
- GitHub Pages, deployed via GitHub Actions

## Running locally

```sh
npm install
npm run dev      # start the dev server
npm run build    # build to dist/
npm run preview  # preview the production build
```

## Project structure

```
src/
  App.svelte    # the whole app: ratios, spices, directions, theme toggle
  app.css       # styles and theme tokens
  main.js       # entry point
public/
  CNAME         # custom domain for GitHub Pages
.github/workflows/
  deploy.yml    # builds and deploys to Pages on push to main
```

## Deployment

Every push to `main` builds the site and publishes `dist/` to GitHub Pages. The custom domain is set by `public/CNAME` and a DNS CNAME record pointing `bacon` at `prodigresser.github.io`.

## A note on safety

Curing salts contain sodium nitrite and are toxic in large amounts. Weigh them with a precise scale, and treat this as a personal recipe rather than food safety advice.

## Feedback

Found a bug or have a suggestion? [Open an issue](https://github.com/ProDigresser/bacon/issues).

## Related

Part of a small collection of side projects hanging off [laurencewalshe.dev](https://laurencewalshe.dev).
