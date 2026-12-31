# Weal

The Weal homepage: static HTML and CSS, served by a Cloudflare Worker. There is no build step.

- `public/` is the site. Every file in it is public, except `_headers`, which sets the response headers.
- `wrangler.jsonc` is the Worker config.

## Run it locally

Needs Node 22 or later.

```sh
npm install
npm run dev
```

## Deploy

```sh
npx wrangler login   # first time only
npm run deploy
```

This publishes to `weal.<your-subdomain>.workers.dev`.

To deploy on every push instead, connect this repository in the Cloudflare dashboard under Workers & Pages. The Worker there must be named `weal`, to match `wrangler.jsonc`.

To use your own domain, add it to the same Cloudflare account, then add this to `wrangler.jsonc` and deploy again:

```jsonc
"routes": [{ "pattern": "example.com", "custom_domain": true }]
```

## Good to know

- The content security policy in `public/_headers` blocks all scripts, inline styles and third-party files. Adding analytics, an embed or a form means changing it.
- Files in `public/fonts/` are cached for a year, so give a changed font a new filename.

## Open bids

A bid appears in two places: the "Open bids" section of `public/index.html`, and its own page in `public/bids/`. When its status changes, update both, including the "Last updated" date.

Everything here is public, and so is this repository. Keep anything confidential about a bid out of both, comments and commit messages included.
