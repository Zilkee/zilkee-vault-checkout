# zilkee-vault-checkout

Standalone marketing/sales landing page for the Zilkee Vault subscription. The Subscribe button calls Shopify's Storefront API `cartCreate` mutation directly from the browser and redirects to Shopify-hosted checkout. The Storefront access token embedded in `index.html` is intentionally public — Shopify designs Storefront tokens to be safe to ship in client-side JavaScript. The site is a single static `index.html` deployed to Cloudflare Pages on every push to `main` via the workflow in `.github/workflows/deploy.yml` (project name: `zilkee-vault-checkout`).
