# eCart – E-commerce Demo

A Next.js e-commerce demo with **App Router** and **Page Router** versions, using product data from [FakeStore API](https://fakestoreapi.com). No backend; cart state is client-side only.

## Features

- **Navbar**: Home, Product List, About Us, Contact Us, Cart (with item count badge)
- **Home**: Carousel + featured product cards
- **Product list**: Grid of product cards (title, image, price, “Add to cart”)
- **Cart**: List of items with **+** / **−** quantity, line price and total
- **About & Contact**: Static content pages
- **Two routing versions**:
  - **App Router**: `/`, `/products`, `/about`, `/contact`, `/cart`
  - **Page Router**: `/p`, `/p/products`, `/p/about`, `/p/contact`, `/p/cart`

## Tech

- Next.js 14, React 18, TypeScript
- Tailwind CSS
- React Context for cart state
- Hardcoded product list from FakeStore API in `lib/products.ts`

## Run

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) for the App Router site. Use [http://localhost:3000/p](http://localhost:3000/p) for the Page Router version.

## Project structure

- `app/` – App Router (layout, pages)
- `pages/` – Page Router (`pages/p/*`)
- `components/` – Navbar, ProductCard, Carousel, CartItemRow
- `context/` – CartContext (add/remove/quantity, total)
- `lib/` – types and hardcoded products list
