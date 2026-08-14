# FreshMart Supermarket

A modern, responsive supermarket advertisement/promotional website built with React + Vite.

## Folder Structure

```
freshmart-supermarket/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── data/
│   │   ├── products.js
│   │   ├── categories.js
│   │   ├── offers.js
│   │   └── testimonials.js
│   └── components/
│       ├── Navbar.jsx
│       ├── Hero.jsx
│       ├── SaleBanner.jsx
│       ├── CountdownTimer.jsx
│       ├── OfferCard.jsx
│       ├── Offers.jsx
│       ├── CategoryCard.jsx
│       ├── Categories.jsx
│       ├── ProductCard.jsx
│       ├── ProductList.jsx
│       ├── FlashSale.jsx
│       ├── WhyShop.jsx
│       ├── Loyalty.jsx
│       ├── TestimonialCard.jsx
│       ├── Testimonials.jsx
│       ├── Newsletter.jsx
│       ├── StoreInfo.jsx
│       ├── Footer.jsx
│       └── Toast.jsx
```

## Installation & Running

1. Make sure you have **Node.js 18+** installed.
2. Unzip the project and open a terminal in the `freshmart-supermarket` folder.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the dev server:

   ```bash
   npm run dev
   ```

5. Open the URL Vite prints (usually `http://localhost:5173`) in your browser.

To build a production bundle:

```bash
npm run build
npm run preview
```

## Component Architecture

- **`App.jsx`** is the composition root. It holds the only pieces of state that
  need to be *shared* across sections — the cart, the wishlist, the search
  query, the selected category, and the toast notification — and passes them
  down to child components as props. It renders each section once, in order,
  and nothing else.
- **Section components** (`Hero`, `Offers`, `Categories`, `ProductList`,
  `FlashSale`, `WhyShop`, `Loyalty`, `Testimonials`, `Newsletter`,
  `StoreInfo`, `Footer`) each own one part of the page. Most are self-
  contained; the few that need shared state (search, cart, wishlist, category
  filter) receive it via props from `App.jsx`.
- **Reusable "card" components** (`OfferCard`, `CategoryCard`, `ProductCard`,
  `TestimonialCard`) take a single item as a prop and render it. The section
  components loop over arrays from `src/data/*.js` with `.map()` and render
  one card per item — so adding a new product, offer, or category is a
  one-line change in a data file, not new markup.
- **`data/`** holds all content (products, categories, offers, testimonials)
  completely separate from UI code, matching how a real storefront would pull
  this from a CMS or API.
- **`CountdownTimer.jsx`** is a small reusable utility component used by both
  `SaleBanner` (long countdown) and `FlashSale` (short countdown) via a
  `hoursFromNow` prop, avoiding duplicate timer logic.
- **Local component state** (e.g. sort order in `ProductList`, the mobile
  menu toggle in `Navbar`, form state in `Newsletter`) stays inside the
  component that needs it instead of being lifted to `App.jsx` — only truly
  shared state lives at the top.

## Notes

- Product, category and testimonial images are served from Unsplash/Pravatar
  URLs as realistic placeholders — swap in your own product photography for
  production use.
- "Add to Cart" and "Buy Now" push items into an in-memory cart array and
  show a toast; there's no persistence or checkout flow, since the brief is a
  marketing/promotional site rather than a full storefront.
