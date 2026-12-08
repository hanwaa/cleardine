# ClearDine

A digital menu kiosk that makes ordering food honest and comfortable: clear portions, visible allergens, health colour labels and a live estimate of how busy the kitchen is.

**Live:** [cleardine.vercel.app](https://cleardine.vercel.app)

<img src="docs/screenshot.webp" alt="ClearDine menu screen" width="320" />

The interface is in Indonesian and is designed for a phone-sized or kiosk screen.

## Why

Ordering from a menu is hard when you are elderly, on a diet or have a food allergy: portion sizes are vague, ingredients are hidden, and you often have to ask the staff. ClearDine puts that information on the menu itself.

## Features

- **Smart search**: type what you are looking for instead of scrolling through the whole menu.
- **Measured portions**: weight in grams and number of pieces for every dish.
- **Allergen warnings**: ingredients and seasonings listed openly, with allergen badges.
- **Kitchen queue**: each restaurant shows whether its kitchen is *normal*, *busy* or *very busy*, with the extra waiting time in minutes.
- **Health colour labels**, with a filter:
  - green: safe and elderly-friendly (low sodium, soft texture)
  - orange: needs attention (high sugar or sodium, hard texture)
  - blue: special diets (keto, vegan, plant-based)
  - pink: contains allergens
- **Nutrition panel** in each dish's detail view.
- **Cart and checkout** with a choice of payment method (e-wallet, bank transfer or cash) and an order confirmation screen.
- A **guide page** that explains the labels before ordering.

## Pages

| Route | Page |
| --- | --- |
| `/` | Landing page |
| `/guide` | How to read the labels |
| `/order` | Choose a restaurant |
| `/restaurant/:id` | Menu, search, filters and cart |
| `/order-confirm` | Order confirmation |

## Tech stack

- React 18 and React Router 6
- Vite
- Plain CSS with CSS variables
- Deployed on Vercel

Restaurant and menu data is mock data in `src/api/data.js`, read through small async functions in `src/api/api.js`, so it can be swapped for a real API later without changing the pages. Payment is a demo; no real transaction happens.

## Getting started

Requires Node.js 18 or newer.

```bash
git clone https://github.com/hanwaa/cleardine.git
cd cleardine
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the build locally |

## Project structure

```
src/
├ pages/        Landing, Guide, Home (restaurant list), Menu, OrderConfirm
├ components/   MenuCard, DetailModal, NutritionPanel, AllergenBadge, ColorFilter,
│               KitchenStatus, CartBar, CartDrawer, PaymentModal, SearchBar, ...
├ api/          mock data and async accessors
└ utils/        kitchen status levels
public/images/  dish photos
```
