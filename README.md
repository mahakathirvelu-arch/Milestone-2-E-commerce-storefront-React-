# Morrow Storefront

A responsive React storefront built for SheBuilds Milestone Project 2. Product data comes from the Fake Store API; cart changes stay in React state and are not persisted to a server.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. The catalog requires an internet connection to load product data and images.

## Included

- Product listing with search, category filters, sorting, loading, and error states
- Product detail routes and add-to-cart controls
- Cart quantity editing, item removal, live item count, subtotal, shipping, and grand total
- Responsive home, catalog, product, cart, and not-found pages

Run `npm run build` for a production build and `npm run lint` for Oxlint checks.
