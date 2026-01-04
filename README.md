# LFS.TCG — Shopify-style Storefront (No Shopify fees)

This repo is a lightweight storefront you can host from GitHub and deploy on **Netlify** with **Stripe Checkout**.

It includes:
- Product grid + search
- Product quick-view modal
- Cart drawer + quantity controls
- Stripe hosted checkout (secure payments)

> I can’t make it *identical* to your Shopify theme without the actual theme link/assets.
> This is the full working foundation (look + flow is Shopify-ish), and you can skin it fast.

---

## 1) Stripe setup

Create a Stripe account and grab:
- **Publishable key** (`pk_...`)
- **Secret key** (`sk_...`)

---

## 2) Local run

```bash
npm install
npm run dev
```

---

## 3) Deploy (GitHub → Netlify)

1. Push this repo to GitHub.
2. In Netlify: “Import from GitHub”
   - Build: `npm run build`
   - Publish: `dist`
3. Netlify env vars:
   - `STRIPE_SECRET_KEY` = your Stripe secret key

---

## 4) Set redirect URLs + publishable key

Edit `src/js/config.js`:
- `STRIPE_PUBLISHABLE_KEY`
- `CHECKOUT_SUCCESS_URL` (your Netlify URL + `/success.html`)
- `CHECKOUT_CANCEL_URL` (your Netlify URL + `/cancel.html`)

---

## 5) Add / edit products

Update `src/data/products.json`

Replace images in `public/assets/`

---

## Want it to match your Shopify site exactly?

Paste your Shopify store URL (or theme screenshots), and I’ll mirror:
- header + fonts + spacing
- home sections
- product page layout + policies blocks
