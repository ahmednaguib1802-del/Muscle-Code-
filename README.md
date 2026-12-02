# Muscle Code — storefront

Static storefront for **Muscle Code — For Elite Supplements**. No build step, no database, no paid services.
Plain HTML/CSS/JS, deploys to Vercel's free tier straight from a GitHub repo.

## Run locally

```bash
cd muscle-code
python3 -m http.server 8080
# open http://localhost:8080
```

## What is where

| File | What it holds |
| --- | --- |
| `assets/js/data.js` | **The catalog.** Products, categories, prices, Arabic/English copy, WhatsApp number, version. |
| `assets/js/app.js` | Splash, theme, language switch, product grid, offers rail, product overlay, scroll motion. |
| `assets/js/cart.js` | Cart (localStorage), cart drawer, delivery form, WhatsApp checkout message. |
| `assets/css/*.css` | `base` (tokens, header, splash), `sections` (page sections), `ui` (drawer, modal, forms). |
| `assets/img/` | Product photos (webp + jpg fallback), logo badge, favicons, OG image. |
| `index.html` | Page structure + SEO tags + JSON-LD. |

## Add or edit a product

Open `assets/js/data.js`, copy one product block, change the fields. Put the photo in
`assets/img/` as `<name>.jpg` and `<name>-350.jpg`, then set `img: "<name>"`.
Bump `version` at the top so the footer stamp changes.

## Before going live

1. Replace `https://muscle-code.vercel.app/` with the real Vercel address in:
   `index.html` (canonical, og:url, JSON-LD, hreflang), `robots.txt`, `sitemap.xml`.
2. WhatsApp number lives in `data.js` (`whatsapp`, `whatsappDisplay`) and in the
   `wa.me` links inside `index.html`. Change both if it changes.
3. Add real social links in the footer when the accounts exist.
4. Deploy: push this folder to a GitHub repo owned by Ahmed, then on Vercel
   "Add New → Project → Import" that repo. Framework preset: **Other**. Build
   command: none. Output directory: `.` (root). Free `*.vercel.app` address.

## Notes

- Prices are EGP. Delivery cost is not calculated here; it is confirmed on WhatsApp.
- Orders are not stored anywhere: the cart builds one WhatsApp message. That is
  deliberate — zero backend, zero data liability.
- Images have a local JPG fallback if the browser cannot decode WebP.
- Fonts load without blocking paint; system fonts cover the first frame.

## Admin page (`/admin.html`)

Arabic dashboard, no backend. Edits discounts (global % and per-product prices), product
names/descriptions/prices/visibility, the 11 categories, hero/ticker/FAQ/contact text and the
WhatsApp number. Changes save as a draft in the browser. "Publish" writes `assets/js/data.js`
to the GitHub repo with a fine-grained token (Contents: read/write on that one repo) that the
owner pastes in his own browser; Vercel redeploys on the push. Without a token, use
"Download data.js" and replace the file. The page is noindex; anyone can open it but cannot
publish without the token.

### Product images from the admin
Products tab, pick a photo: it is resized in the browser (900 px and 350 px, JPG + WebP, about 140 KB total)
and uploaded to `assets/img/` with the Publish button, using the same GitHub token as data.js.
