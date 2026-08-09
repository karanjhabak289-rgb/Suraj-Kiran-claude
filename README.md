# Suraj Kiran — Website

A premium, responsive website for the Suraj Kiran tea brand. Plain HTML/CSS/JavaScript — no build tools, no paid hosting, works on GitHub Pages for free.

## Files

```
surajkiran/
├── index.html          Homepage
├── about.html           About Us / brand story
├── products.html        Full tea catalogue (filterable)
├── product.html          Single product detail (loads by ?id=...)
├── contact.html          Contact form + distributor/wholesale form
├── css/style.css         All styling
├── js/products-data.js   ALL product info lives here (name, price, etc.)
├── js/leaf-art.js        Original SVG illustrations + icons (no stock photos)
├── js/main.js             Nav, search, contact constants, reveal animations
├── js/cart.js             Shopping cart (saved in the browser, no backend)
├── js/product-render.js  Builds product grids/detail page from the data file
├── CNAME                  Your custom domain, for GitHub Pages
└── .nojekyll              Tells GitHub Pages to serve the site as-is
```

## What to edit, and where

| I want to change...              | Edit this file                          |
|-----------------------------------|------------------------------------------|
| Product names, prices, descriptions, sizes | `js/products-data.js` |
| Phone number, WhatsApp number, email, address, hours | `js/main.js` — near the top, the `SK_*` constants |
| Company history / "Our Journey" text | `about.html` (search for `[ADD COMPANY HISTORY HERE]`) |
| Colours, fonts, spacing | `css/style.css` (`:root` section at the top has all the colours) |
| Add a new product | Copy one block in `js/products-data.js` and give it a new unique `id` |

### 1. Phone / WhatsApp / Email / Address
Open `js/main.js` and edit these lines near the top:
```js
const SK_WHATSAPP_NUMBER = "";     // e.g. "919876543210" (country code, no + or spaces)
const SK_PHONE_DISPLAY = "[ADD PHONE NUMBER]";
const SK_PHONE_LINK = "tel:+91XXXXXXXXXX";
const SK_EMAIL = "[ADD EMAIL ADDRESS]";
const SK_ADDRESS = "[ADD COMPANY ADDRESS]";
```
These automatically update every WhatsApp button, phone link, email link and address on the whole site — you only edit them once.

### 2. Product names, prices, descriptions
Open `js/products-data.js`. Each product is a block like this:
```js
{
  id: "classic-gold",
  name: "Classic Gold Tea",
  category: "Classic Tea",
  price: 180,
  priceUnit: "250g pack",
  ...
}
```
Change `name`, `price`, `description`, `sizes`, etc. directly. **Do not change `id`** for an existing product if you can avoid it — it's used in the product's URL (`product.html?id=classic-gold`).

### 3. Product images
Right now every product uses an original illustration (no stock photos, so nothing is ever broken). To use your real product photos instead:
1. Add your image files to a new folder, e.g. `images/products/classic-gold.jpg`.
2. In `js/product-render.js` and `js/main.js`, replace calls to `skGetProductArt(p.leafArt)` with a plain `<img src="images/products/${p.id}.jpg" alt="${p.name}">`.
3. If you'd rather not touch the code, tell me the image files and I can wire this up for you.

### 4. Company history / About page placeholders
Every `[ADD ... HERE]` in `about.html` and `index.html` is a placeholder — search for `[ADD` in your editor to find them all, and replace with your real content.

### 5. Contact form (currently a demo)
The "Send Enquiry" and "Become a Distributor" forms currently just show a "Thank you" message in the browser — they are **not** connected to your email yet, because this is a static site with no backend. The easiest free way to receive real submissions:
1. Create a free account at [formspree.io](https://formspree.io).
2. Create a form there and copy the endpoint URL it gives you (looks like `https://formspree.io/f/xxxxxxx`).
3. In `contact.html`, change `<form data-demo-form novalidate>` to `<form action="https://formspree.io/f/xxxxxxx" method="POST">` for each form.
4. You can remove the `data-demo-form` attribute once you do this, since Formspree will handle the submission itself.

### 6. Google Maps
In `contact.html`, find `<div class="map-embed">` and replace the placeholder text with an `<iframe>` from Google Maps (Google Maps → Share → Embed a map → copy the `<iframe>` code).

---

## Running the website locally (before uploading anywhere)

You don't need to install anything special — this is plain HTML.

**Easiest option:** double-click `index.html` and it opens in your browser. (A few things, like the cart, still work fine this way.)

**Better option (recommended):** run a simple local server so every page and the search feature all work exactly like they will online.

If you have Python installed (most Mac/Linux computers do; on Windows install it from [python.org](https://python.org)):
```
cd surajkiran
python3 -m http.server 8000
```
Then open `http://localhost:8000` in your browser. Press `Ctrl+C` in the terminal to stop it.

---

## Uploading to GitHub

1. Go to [github.com](https://github.com) and create a free account if you don't have one.
2. Click the **+** icon (top right) → **New repository**.
3. Name it e.g. `surajkiran-website`. Keep it **Public**. Don't add a README/gitignore (you already have one). Click **Create repository**.
4. On the new repo's page, click **uploading an existing file**.
5. Drag in **all the files and folders** from the `surajkiran` folder (index.html, about.html, css/, js/, CNAME, .nojekyll, etc.) — you may need to enable "show hidden files" to see `.nojekyll`.
6. Scroll down, click **Commit changes**.

(If you're comfortable with Git instead of the browser upload, the usual commands work too: `git init`, `git add .`, `git commit -m "Initial site"`, `git remote add origin <your-repo-url>`, `git push -u origin main`.)

---

## Deploying with GitHub Pages (free hosting)

1. In your repository, click **Settings** (top menu).
2. In the left sidebar, click **Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, choose `main` and folder `/ (root)`, then click **Save**.
5. Wait about a minute, then refresh — GitHub will show you a link like `https://yourusername.github.io/surajkiran-website/`. Open it to see your live site.

---

## Connecting your GoDaddy domain (surajkiran.in)

You already own `surajkiran.in` on GoDaddy. Two changes are needed — one on GitHub, one on GoDaddy.

**A. On GitHub:**
1. Repository → **Settings → Pages**.
2. Under **Custom domain**, type `surajkiran.in` and click **Save**. (This writes the `CNAME` file for you — it's also already included in this project, so this step should auto-detect it.)
3. Wait for the DNS check to pass (can take a few minutes to a day), then tick **Enforce HTTPS** once it's available.

**B. On GoDaddy:**
1. Log in to GoDaddy → **My Products** → find `surajkiran.in` → **DNS** (or "Manage DNS").
2. Add these DNS records (edit existing `A`/`CNAME` records if GoDaddy already created default ones — remove any conflicting default "Parked" records):

   | Type | Name | Value |
   |------|------|-------|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | yourusername.github.io |

3. Save. DNS changes can take anywhere from a few minutes to 24–48 hours to fully apply.
4. Once it's working, `https://surajkiran.in` will show your website.

---

## What's placeholder vs. real right now

- **Products:** 6 example products across the categories you listed, with placeholder prices and pack sizes — edit in `js/products-data.js`.
- **Images:** original illustrations, not real product photos — see "Product images" above.
- **Phone / WhatsApp / Email / Address:** empty placeholders — edit in `js/main.js`.
- **Company history:** placeholder text marked `[ADD COMPANY HISTORY HERE]` in `about.html` / `index.html`.
- **Forms:** functional in the browser (show a thank-you message) but not yet wired to send you an email — see "Contact form" above.
- **Checkout / payments:** intentionally not built yet (Phase 1 = showcase site). The cart, "Add to Cart", and quantity selector all work today; a "Checkout — Coming Soon" button sits in the cart drawer ready to be replaced with a real payment gateway later. The cart also offers "Enquire on WhatsApp", which sends your cart contents as a WhatsApp message today — a working way to take orders without a payment gateway.

## Roadmap already accounted for in the code

The product data structure, `ProductCard` rendering, and cart module are already separated from the page markup, so:
- **Phase 2** (cart page, checkout, customer details) can reuse `js/cart.js` as-is.
- **Phase 3** (payment gateway, orders, shipping) only needs a new checkout page/flow — the cart total and item list are already computed for you in `skCartTotal()`.
- **Phase 4** (accounts, coupons, inventory, admin) will need a real backend/database at that point, which is outside a static GitHub Pages site — when you're ready for this, let me know and we can plan the migration (e.g. to a small hosted backend) without having to rebuild the frontend.

## Looking ahead: an admin panel

After the public website is complete and you're happy with it, the same project can be extended with a secure admin panel where you can log in and add, edit or delete products, upload product images, update homepage banners, manage categories, and review customer enquiries — instead of hand-editing `js/products-data.js` yourself. That will need a small backend and database (GitHub Pages alone can't run one), so it's a natural "Phase 4" step rather than something to add now. When you're ready, come back and we can plan that build on top of this same codebase.
