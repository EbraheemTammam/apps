# apps.ebraheem.dev

Static marketing site on GitHub Pages for several products. Clients get in touch on WhatsApp; nothing is sold
or stored on the site.

```
index.html            home page: lists the products (cards) and a general contact form
pharmacy/index.html   pharmacy app page (+ its favicon.ico)
assets/site.css       shared styles and colors (tokens at the top; light and dark)
assets/site.js        language and theme switches, WhatsApp links, contact forms
assets/icons.svg      shared icons, used as <use href="…/icons.svg#i-name">
CNAME                 apps.ebraheem.dev
```

## Add a product later (e.g. Anvil ERP)
1. Copy `pharmacy/` to a new folder (e.g. `erp/`) and rewrite its text. Keep the `../assets/` paths.
2. Change the form's `data-product-ar` / `data-product-en` and the WhatsApp messages (`data-wa-ar` / `data-wa-en`).
3. On `index.html`, copy the pharmacy card in `.products`, point it at the new folder, and add the product to the
   contact form's list.
4. Optional: give the product its own color by adding a class on its `<body>` that sets `--brand`, `--brand-strong`
   and `--brand-soft`.

## Before publishing
1. Put your WhatsApp number in `assets/site.js` (`SITE.whatsapp`, digits only, e.g. `2010xxxxxxxx`).
2. Optional: replace the drawn app picture on the pharmacy page with real screenshots (demo data only).

## Publish
1. Create a public GitHub repo (e.g. `apps`) and push the contents of this folder to `main`.
2. Repo → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. On the same page, set Custom domain to `apps.ebraheem.dev` **before** adding DNS (prevents subdomain takeover).
4. At your DNS provider add: `CNAME  apps  ->  <your-github-username>.github.io`. No wildcard records.
5. Wait for the certificate, then tick "Enforce HTTPS". `.dev` is HTTPS-only, so the site won't open until then.

## Preview locally
`python3 -m http.server 8000` in this folder, then open http://localhost:8000 (add `?lang=en` for English).
