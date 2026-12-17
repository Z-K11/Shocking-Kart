# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

## Comes with prettier pre-configured

Eslint has already been configured with eslint-config-prettier to let prettier handle the code formatting you can add or modify your prettier rules in './prettierc'

## Vitest

Added vitest, react-testing-Library and userEvent from testing library for writing react tests.
Used jest-dom to simulate dom tree during testing.

### Getting started

After cloning the repository run `npm install` & then run:
`./setUpProjectName.sh <your-project-name>`.
This will automatically replace the name of the current project `react-template` to whatever project name you provide.
Remember to change the `<title></title>` in **index.html** yourself as it needs to be human readable.

---

# Shocking Kart

Shocking Kart is a responsive React shopping experience built around a playful “QStore” storefront. It combines a category-focused landing page with a live product catalog and a persistent in-browser cart experience.

## Highlights

- **Curated landing page** - A QStore hero, category previews, and links to the store experience.
- **Live product catalog** - Products are loaded from the Fake Store API and rendered with title, category, price, rating, and imagery.
- **Flexible cart controls** - Add or remove quantities with buttons or direct numeric input.
- **Checkout summary** - Review cart items, adjust quantities, remove products, and calculate item, shipping, and grand totals.
- **Cart status indicator** - The header displays the number of distinct products currently in the cart.
- **Loading and error states** - Store and checkout views provide feedback while products are loading or when an API request fails.

## Pages

| Route | Purpose |
| --- | --- |
| `/` | QStore landing page with the hero and stationery, toys, and clothing highlights |
| `/store` | Product catalog with quantity controls and add-to-cart actions |
| `/checkout` | Cart review and checkout cost summary |

## Technology

- React 19
- React Router
- Vite
- CSS Modules
- Fake Store API
- Vitest and React Testing Library
- ESLint and Prettier

## How It Works

The app loads product data once in the root `App` component and adds local `quantity` and `inCart` fields to each product. The fetched products and update function are shared with nested pages through React Router outlet context.

- The home page provides the storefront introduction and category cards.
- The store page manages item quantities and marks selected items as in the cart.
- The checkout page filters cart items and calculates the order summary.
- The header derives its cart count from the shared product state.

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Run locally

```bash
npm run dev
```

Vite will print the local development URL in the terminal.

### Production build

```bash
npm run build
npm run preview
```

## Quality Checks

Run the test suite:

```bash
npm test
```

Run lint checks:

```bash
npm run lint
```

## Project Structure

```text
src/
├── app.jsx                 # Shared layout and product data loading
├── routes.jsx              # Application route configuration
├── components/
│   ├── header/             # Navigation and cart count
│   ├── home/               # Storefront hero
│   ├── homeFlashCard/      # Category feature cards
│   ├── shop/               # Product catalog and cart actions
│   ├── checkout/           # Cart review and totals
│   ├── footer/             # Store links and social links
│   └── errorPage/          # Route error state
├── assets/                 # Logos and storefront imagery
└── styles/                 # Global and application styles
```
