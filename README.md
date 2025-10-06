# ShopSphere – React + Tailwind E‑commerce Demo

A fully responsive, multi‑page e‑commerce front-end built with React 18, Vite, Tailwind CSS, and React Router. It includes a persistent cart via Context + localStorage, filterable shop grid, product detail with gallery/specs/reviews, and basic checkout/contact forms with front‑end validation.

## Quick Start

1) Install dependencies

```bash
npm install
```

2) Start the dev server

```bash
npm run dev
```

3) Build for production

```bash
npm run build
npm run preview
```

## Tech Stack

- React 18 + Vite
- Tailwind CSS 3
- React Router v6
- Context API + localStorage (cart)

## Project Structure

```
/ (project root)
├─ index.html                 # Base HTML with SEO/OG meta
├─ vite.config.js             # Vite config
├─ tailwind.config.js         # Tailwind theme (custom colors)
├─ postcss.config.js          # PostCSS plugins
├─ src/
│  ├─ main.jsx                # App bootstrap with Router + CartProvider
│  ├─ App.jsx                 # Routes + Layout (Navbar/Footer)
│  ├─ index.css               # Tailwind directives + global styles
│  ├─ context/
│  │  └─ CartContext.jsx      # Cart state + totals + persistence
│  ├─ components/             # Shared UI components
│  │  ├─ Navbar.jsx
│  │  ├─ Footer.jsx
│  │  ├─ Hero.jsx
│  │  ├─ ProductCard.jsx
│  │  ├─ ProductGrid.jsx
│  │  ├─ Filters.jsx
│  │  ├─ ImageGallery.jsx
│  │  ├─ RatingStars.jsx
│  │  ├─ Reviews.jsx
│  │  ├─ RelatedProducts.jsx
│  │  ├─ Newsletter.jsx
│  │  └─ Breadcrumbs.jsx
│  ├─ pages/
│  │  ├─ Home.jsx
│  │  ├─ Shop.jsx
│  │  ├─ ProductDetail.jsx
│  │  ├─ Cart.jsx
│  │  ├─ Checkout.jsx
│  │  ├─ About.jsx
│  │  ├─ Contact.jsx
│  │  └─ NotFound.jsx
│  └─ data/
│     └─ products.json        # Sample product catalog (12+ items)
└─ README.md
```

## Tailwind Theme

Color palette:
- primary: `#4a6cf7`
- secondary: `#fbbf24`
- background: `#f8f9fa`
- dark text: `#1d2144`

Configured in `tailwind.config.js` so you can use classes like `bg-primary`, `text-dark`, etc.

## Features

- Sticky header with responsive navbar + hamburger menu
- Home: hero banner, featured categories carousel, top products, newsletter signup
- Shop: filterable grid with category radios, price range slider, and search
- Product Detail: gallery with zoom-on-hover, description, specs table, reviews, related products, add to cart/wishlist
- Cart: update quantity, remove item, promo code (SAVE10), totals with shipping rule, persistent cart
- Checkout: shipping form with front-end validation, payment method placeholder, order summary
- About & Contact pages with static info; Contact has front-end validation only
- Smooth scrolling (`scroll-smooth` on body)
- SEO + Open Graph meta tags in `index.html`

## Image Guidance

Add/replace images by editing `src/data/products.json` and updating the `images` arrays.

Prompts to generate images:
- Hero banner prompt:
  "High-quality hero banner for an electronics e-commerce store: modern minimal scene with smartphone, laptop, and earbuds arranged on a clean white table, soft studio lighting, left side reserved for headline text, 1920x800, photorealistic."
- Product image prompt template:
  "Studio product photo of {product_name} on a neutral background, soft shadows, centered composition, 1200x1200, photorealistic."

These prompts are also commented in `src/index.css` for quick reference.

## Connecting a Backend / API Later

- Replace local JSON imports (e.g., in `Shop.jsx`, `ProductDetail.jsx`) with API calls using `fetch`/`axios` inside `useEffect` or route loaders.
- Ensure the API returns products with the same shape as entries in `src/data/products.json`:
  `{ id, title, category, price, rating, images[], description, specs{} }`
- Move cart state to your backend by creating endpoints for cart CRUD, then adapt `CartContext.jsx` actions to call those endpoints.
- Integrate a payment provider (Stripe, Razorpay). Replace the placeholder radio group in `Checkout.jsx` with the provider's widget and handle success callbacks.

## Customization Tips

- Swap brand name in `Navbar.jsx`, `Footer.jsx`, and meta tags in `index.html`.
- Update colors in `tailwind.config.js` to match your brand.
- Add more pages or sections by following existing component patterns.
- Replace social links in `Footer.jsx` with real profiles and icons.

## Notes

- This is a front-end demo. No real payments, orders, or backend storage are performed.
- The cart persists in `localStorage` under key `shopsphere_cart_v1`.
