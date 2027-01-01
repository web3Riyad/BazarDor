# বাজার দর — BazarDor

**Live Demo:** https://bazardor-ecru-five.vercel.app/

![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Better Auth](https://img.shields.io/badge/Auth-Better_Auth-047857?style=flat-square)
![Deployed on Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

A modern, responsive **Bangla daily market price tracker** built with Next.js App Router. BazarDor displays real-time essential commodity prices across Bangladesh with price trend highlights, category filtering, market-wise breakdowns, authentication, and full light/dark theme support.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Data Sources & Caching](#data-sources--caching)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Authentication & Database](#authentication--database)
- [Scripts](#scripts)
- [Deployment](#deployment)

---

## Features

- **Live Price Ticker (Marquee):** Continuous scrolling strip featuring product icons, Bengali names, today's prices, and percentage change indicators.
- **Hero Section:** Localized Bengali date (`bn-BD`), overview copy, and quick-scroll CTA to the full catalog.
- **Daily Price Highlights:** Automatically surfaces the **Top 6 Risers** (দাম বেড়েছে) and **Top 6 Fallers** (দাম কমেছে) alongside the complete product grid.
- **Dynamic Category Pages (`/categories/[slug]`):** API-driven category navigation bar, price sorting (Default, Low → High, High → Low), loading states, and empty-state fallbacks.
- **Protected Product Details (`/product/[slug]`):** Authenticated route showing today's price vs. yesterday's difference, min/max/average price summary, and a full market-wise breakdown table.
- **Authentication & Profile Management:** Email/password registration and login plus Google and GitHub OAuth via **Better Auth** (backed by MongoDB), toast feedback, and editable user profile (`/profile`).
- **Light & Dark Theme:** Persistent theme toggle in the navbar (`localStorage` + system preference fallback) with a pre-hydration inline script to prevent theme flash.
- **Responsive UI & Brand Identity:** Mobile-first layouts across all breakpoints with a matching vector SVG brand logo in both the navbar and browser tab (`src/app/icon.svg`).

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js `16.4.5` (App Router) |
| UI Library | React `19.3.0` |
| Styling | Tailwind CSS v4, DaisyUI v5, HeroUI v3 |
| Authentication | Better Auth (`better-auth` + `@better-auth/mongo-adapter`) |
| Database | MongoDB (`mongodb` Node driver) |
| Notifications | React Toastify + custom `ToastContext` |
| UI Extras | `react-marquee-text` |
| Hosting | Vercel |

---

## Data Sources & Caching

Product and category data are fetched server-side from the Programming Hero OpenAPI with Next.js Incremental Static Regeneration (ISR):

| Endpoint | Used In | Revalidate |
| --- | --- | --- |
| `https://openapi.programming-hero.com/api/bazardor/products` | Home, Marquee, Categories, Product Details | `1800s` (`60s` on details) |
| `https://openapi.programming-hero.com/api/bazardor/categories` | Navbar, Categories | `3600s` |

> **Note:** MongoDB is used strictly for authentication data (users, sessions, and OAuth accounts) via Better Auth—not for product catalog storage.

---

## Project Structure

```text
bazar-dor/
├── public/                     # Static assets (hero image, icons)
├── src/
│   ├── app/
│   │   ├── api/auth/[...all]/  # Better Auth catch-all route handler
│   │   ├── categories/[slug]/  # Dynamic category listing & loading UI
│   │   ├── category/[slug]/    # Category route alias
│   │   ├── product/[slug]/     # Protected product detail page
│   │   ├── profile/            # User profile & update route
│   │   ├── signin/             # Sign-in page
│   │   ├── signup/             # Sign-up page
│   │   ├── globals.css         # Tailwind v4, DaisyUI & dark theme tokens
│   │   ├── icon.svg            # Browser tab favicon
│   │   ├── layout.js           # Root layout, theme init script & providers
│   │   └── page.js             # Home page (risers, fallers, all products)
│   ├── component/              # Reusable UI (Navbar, ThemeToggle, Hero, Marquee, ProductCard, CategoryView, AuthButton, SocialLogin, Footer)
│   ├── context/                # ToastProvider notification wrapper
│   └── lib/
│       ├── auth.js             # Server-side Better Auth & MongoDB setup
│       └── auth-client.js      # Client-side auth helpers
├── next.config.mjs
└── package.json
```

---

## Getting Started

### Prerequisites

- **Node.js** `20+`
- **npm** (or `pnpm` / `yarn`)
- A **MongoDB Atlas** cluster (or local MongoDB instance)

### Local Setup

```bash
# 1. Clone the repository
git clone https://github.com/web3Riyad/bazar-dor.git
cd bazar-dor

# 2. Install dependencies
npm install

# 3. Create a .env file in the project root (see Environment Variables below)

# 4. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Variables

Create a `.env` file in the root directory with the following keys:

```env
# Better Auth
BETTER_AUTH_SECRET=your_random_secret_string
BETTER_AUTH_URL=http://localhost:3000

# MongoDB
MONGODB_URL=mongodb+srv://<username>:<password>@<cluster-host>/bazarDor?retryWrites=true&w=majority

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# GitHub OAuth
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
```

> Never commit `.env` or real credentials to version control. Ensure your MongoDB Atlas cluster hostname is active and your IP address is allowed under **Network Access**.

---

## Authentication & Database

- Configured in [src/lib/auth.js](src/lib/auth.js) using `mongodbAdapter` targeting the **`bazarDor`** database.
- Better Auth creates collections (`user`, `session`, `account`) lazily on the first sign-up/sign-in.
- Trusted origins include `http://localhost:3000` and `https://bazardor-ecru-five.vercel.app`.
- When running OAuth locally or in production, register the callback URLs in your Google/GitHub developer consoles:
  - Google: `<BASE_URL>/api/auth/callback/google`
  - GitHub: `<BASE_URL>/api/auth/callback/github`

---

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production bundle |
| `npm run start` | Start the production server locally |
| `npm run lint` | Run ESLint across the project |

---

## Deployment

The app is deployed on **Vercel**. To deploy your own instance:

1. Push the repository to GitHub and import it into Vercel.
2. Add all required [Environment Variables](#environment-variables) in **Project Settings → Environment Variables**, setting `BETTER_AUTH_URL` to your production URL.
3. Update `trustedOrigins` in `src/lib/auth.js` and your OAuth provider callback URLs to match the deployed domain.
4. Trigger a production deployment.

---

> Market prices shown on BazarDor are indicative and may vary by market condition.
