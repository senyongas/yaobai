# Yaobai Cement Karamoja — Website

Marketing website for Yaobai Cement Karamoja, built with [Astro 7](https://astro.build).

## Structure

- `site/` — the Astro project (pages, components, styles, public assets)
- `Logos/` — brand logo SVG sources
- `Yaobai Website.pdf` — the reference design (2 pages: landing + For Home Builder)
- `yaobai-design-system.html` — design-system reference

## Development

```bash
cd site
npm install
npm run dev      # http://localhost:4321
npm run build    # production build to site/dist/
```

## Deployment

Deployed on Netlify. Configuration lives in `netlify.toml`:
Netlify builds from the `site/` base directory with `npm run build` and publishes `site/dist`. Node 22 is pinned via `NODE_VERSION`.
