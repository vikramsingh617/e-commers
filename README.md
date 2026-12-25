# e-commers — Electronics eCommerce Shop with Admin Dashboard

A responsive electronics eCommerce store ("Singitronic") with a customer storefront and an admin dashboard, built with Next.js.

> **Attribution:** This codebase originates from the open-source project by **Aleksandar Kuzmanović ([@Kuzma02](https://github.com/Kuzma02))** — see the included MIT `LICENSE` (© 2024 Aleksandar Kuzmanović) and the original project documentation. It is kept here for learning/reference. *(Whether this copy contains local modifications is uncertain.)*

## Features

Based on the routes and components in this repository:

- Product catalogue with shop, category menu, search, filters (price range, colour, stock), sorting and pagination
- Single-product pages with ratings/reviews, quantity selection, Add to Cart / Buy Now
- Cart, checkout and wishlist
- User registration and login (NextAuth)
- Admin dashboard: product table, order management, stats/charts
- Home page sections: hero, product sections, incentives, newsletter, footer

## Tech Stack

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Database/ORM:** Prisma 5 (MySQL, per the original project documentation)
- **Auth:** NextAuth 4, bcryptjs
- **State:** Zustand
- **Styling/UI:** Tailwind CSS 3, DaisyUI, Flowbite React, Headless UI, React Icons, React Slick, React Hot Toast, ApexCharts

## How to Run

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

> Note: a database connection (Prisma/`DATABASE_URL`) and NextAuth environment variables will be needed for full functionality — check `prisma/schema.prisma` and the original upstream project for setup details. *(Exact required env vars were not verified in this copy.)*

Other scripts: `npm run build`, `npm run start`, `npm run lint`.

## License

MIT — see `LICENSE` (© 2024 Aleksandar Kuzmanović).

## Author

Repository maintained by **Vikram Singh**
- GitHub: https://github.com/vikramsingh617
- LinkedIn: http://www.linkedin.com/in/vikramsingh617

Original author: Aleksandar Kuzmanović — https://github.com/Kuzma02
