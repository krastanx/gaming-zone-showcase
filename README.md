# Gaming Zone — PC Components Store

An online catalog and ordering site for a PC components shop in Denpasar, Bali. Customers browse parts by category, compare them by their specs, add them to a cart and send the order to the store on WhatsApp, which is how most small Indonesian shops already take orders.

This repository holds the documentation and screenshots. The source code is in a private repository and is available on request.

![Home page](screenshots/01-home-desktop.png)

## What it does

- **Catalog with real filters.** Search, filter by category, brand and sale, and sort by price, discount or name. Filters are kept in the URL, so a filtered view such as `/products?category=vga&sort=price-asc` can be bookmarked or shared.
- **Product pages built for comparison.** Every product shows its key specs as monospace tags on the card, a full spec table on its page, stock status and the discount.
- **Cart with WhatsApp checkout.** Add to cart, change quantities in a slide-in drawer, then send the complete order (items, quantities, total) to the store in one WhatsApp message. The cart is saved in the browser, so it survives a refresh.
- **Interactive hero.** Numbered markers on the build photo link straight to the matching category: monitor, CPU, memory, graphics card, case.
- **Mobile first.** Filters collapse into a panel, and the product page gets a sticky bottom bar with the total and the Add to cart button.

## Screenshots

### Catalog

| All products | Filtered and sorted |
| --- | --- |
| ![Catalog](screenshots/02-catalog-desktop.png) | ![Filtered catalog](screenshots/03-catalog-filtered.png) |

### Product page

![Product page](screenshots/04-product-desktop.png)

### About

![About page](screenshots/05-about-desktop.png)

### Mobile

| Home | Catalog | Product |
| --- | --- | --- |
| ![Home on mobile](screenshots/06-home-mobile.png) | ![Catalog on mobile](screenshots/07-catalog-mobile.png) | ![Product on mobile](screenshots/08-product-mobile.png) |

## Design

The visual direction is a precision-hardware store, in the spirit of brands like Keychron, Wooting and Teenage Engineering, rather than the usual dark neon "gamer" look.

| | |
| --- | --- |
| Layout | Flat surfaces separated by 1px hairline borders. Corner radius 2px or 6px only, no drop shadows or blur. |
| Color | Zinc neutrals (`#F4F4F5` canvas, `#FFFFFF` surfaces, `#E4E4E7` borders, `#18181B` text). Safety orange `#FF4F00` is reserved for buy actions and key badges. |
| Type | Space Grotesk for headings, Inter for interface text, JetBrains Mono with tabular figures for prices and specs. |
| Cards | Photo on a neutral background, name, two or three spec tags, price, stock. Products sit in a bordered grid so they are easy to compare. |

## Tech

| | |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4 with a custom design token theme |
| Rendering | Home, About, Contact and all 23 product pages are prerendered as static HTML. The catalog renders statically first and applies URL filters on the client. |
| State | Cart in React context, persisted to `localStorage` |
| Config | Store details (name, WhatsApp, email, hours) come from environment variables |
| Quality | Type-checked, linted with ESLint, respects the reduced-motion setting, keyboard accessible controls |

## Scope

Built end to end: information architecture, visual design, design system, front-end development and content. Product data, prices and stock are demo data; product photos are promotional images from each brand.
