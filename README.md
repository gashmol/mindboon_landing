# Mindboon landing page

A static Astro page for Mindboon's private beta. The headline is “Focus on
demand”; the tab and social title is “Mindboon”. The page uses the supplied
logo, self-hosted Inter, and a sign-in link to `https://app.mindboon.com`.
It works without JavaScript.

## Local development

Use the Node.js version pinned in `.nvmrc`. Install dependencies from the lockfile:

```sh
npm ci
npm run dev
```

Open the local address Astro prints (normally `http://localhost:4321`).

## Build and preview

```sh
npm run build
npm run preview
```

Upload the **contents of `dist/`** to the web root for `https://mindboon.com/`,
including the `fonts/` and `symbol/` directories. The asset URLs assume the
site is served at the domain root. The site does not require a server runtime.

## Deploy to Cloudflare

Sign in once:

```sh
npx wrangler@latest login
```

Deploy updates:

```sh
npm run deploy
```

This builds the page and uploads `dist/` using `wrangler.jsonc`. A failed build
stops deployment. Connect `mindboon.com` as a custom domain in Cloudflare.

## Editing

- `src/pages/index.astro`: copy, page metadata, logo markup, and sign-in link.
- `public/styles.css`: layout, type, and colors.
- `public/symbol/`: original responsive SVG symbols, including favicon themes.
- `public/fonts/`: self-hosted Inter and its license.
- `wrangler.jsonc`: Cloudflare project name and asset directory.
- `docs/brand/`: original brand package and historical landing-page brief;
  excluded from the build. The current page copy is in `src/pages/index.astro`.

## Before publishing

Run the production build and check the page at 320 px and desktop widths.
Confirm the logo and font load, the link opens the app, keyboard focus is
visible, and favicons follow the browser color scheme.
