# apps.ebraheem.dev

Static marketing site on GitHub Pages for several products. Clients get in touch on WhatsApp; nothing is sold
or stored on the site.

```
index.html            home page: lists the products (cards) and a general contact form
pharmacy/index.html   pharmacy app page, product name كبسولة / Kapsoola (+ its favicon.ico)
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
1. Push the repository to GitHub.
2. Repo → Settings → Pages → Build and deployment → Source: **Deploy from a branch**, branch `master`, folder `/(root)`.
3. Set the Custom domain to `apps.ebraheem.dev`. At your DNS provider add `CNAME  apps  ->  <your-github-username>.github.io`. No wildcard records.
4. Wait for the certificate, then tick "Enforce HTTPS". `.dev` is HTTPS-only, so the site won't open until then.

## Preview locally
Run `python3 -m http.server 8000` from the repository root, then open http://localhost:8000 (add `?lang=en` for English).
By default the page is Arabic for visitors whose browser prefers Arabic or whose time zone is in the Arab region (many Egyptian browsers are set to English), and English for everyone else. Manual selections are remembered, and `?lang=en` or `?lang=ar` overrides the preference.
