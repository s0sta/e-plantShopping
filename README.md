# e-plantShopping

**Paradise Nursery** is an online plant shop built with React and Redux Toolkit. This repository, `e-plantShopping`, is the final project for the IBM course *Developing Front-End Apps with React*.

## Features

- **Landing page** with a background image, the company name, a short paragraph about the company and a **Get Started** button.
- **Product listing page** with 3+ categories and 6 plants in each. Every plant card shows a thumbnail, name, description and price, plus an **Add to Cart** button that turns grey and shows **Added to Cart** after you add the plant.
- **Navbar** on the product and cart pages, with links to Home, Plants and the Cart. The cart icon shows the total number of items.
- **Shopping cart page** with the total cart amount, the total cost per plant, **+** and **-** buttons, a **Delete** button, **Continue Shopping** and **Checkout** (Coming Soon).

## Tech

- React 18 + Vite
- Redux Toolkit (`createSlice`, `configureStore`) and React Redux

## Run it

```bash
npm install
npm run preview
```

## Deploy

```bash
npm run deploy
```

This builds the app and publishes the `dist` folder to GitHub Pages.
