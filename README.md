# Brand Mstaamal — براند مستعمل

> Arabic-first (RTL) luxury pre-owned marketplace + staff management portal

[![Node.js](https://img.shields.io/badge/Node.js-v24-green)](https://nodejs.org)
[![pnpm](https://img.shields.io/badge/pnpm-v10-orange)](https://pnpm.io)
[![React](https://img.shields.io/badge/React-19-blue)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue)](https://typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-cyan)](https://tailwindcss.com)

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Environment Variables](#environment-variables)
- [Database & Seed](#database--seed)
- [API Documentation](#api-documentation)
- [Deployment](#deployment)
- [Tech Stack](#tech-stack)

---

## Overview

**Brand Mstaamal** is a C2C marketplace for luxury second-hand fashion items (clothing, shoes, bags, accessories). The platform is Arabic-first (RTL layout, black/white luxury theme) and consists of three main applications:

| App | Path | Description |
|-----|------|-------------|
| **Store App** | `/` | Customer-facing mobile-style storefront (max-width 390px) |
| **Staff Portal** | `/staff-portal/` | Internal order management dashboard |
| **API Server** | `localhost:3001/api` | Express REST API backed by PostgreSQL |

**Business rules:**
- Platform commission: **5%** of the item price
- Flat shipping fee: **20 SAR** (Aramex)
- Saudi IBAN format: `SA` + 22 digits = 24 characters total

---

## Quick Start

### Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Node.js | **v24** (required) | [nodejs.org/en/download](https://nodejs.org/en/download) |
| pnpm | **v10** | `npm install -g pnpm` |
| PostgreSQL | 16 or 17 | [postgresql.org/download](https://www.postgresql.org/download) |
| Git | Any | [git-scm.com](https://git-scm.com) |

> **Note:** The project enforces pnpm — `npm install` and `yarn install` will throw an error.

### 1 — Clone

```bash
git clone https://github.com/YOUR_USERNAME/brand-mstaamal.git
cd brand-mstaamal
```

### 2 — Create .env files

**`artifacts/api-server/.env`**
```env
DATABASE_URL=postgresql://brand_user:yourpassword@localhost:5432/brand_mstaamal
SESSION_SECRET=change-this-to-a-long-random-secret-32chars
PORT=3001
NODE_ENV=development
```

**`artifacts/luxury-market/.env`**
```env
PORT=5173
BASE_PATH=/
VITE_API_BASE_URL=http://localhost:3001
NODE_ENV=development
```

**`artifacts/staff-portal/.env`**
```env
PORT=5174
BASE_PATH=/staff-portal/
VITE_API_BASE_URL=http://localhost:3001
NODE_ENV=development
```

**`lib/db/.env`**
```env
DATABASE_URL=postgresql://brand_user:yourpassword@localhost:5432/brand_mstaamal
```

> ⚠️ `BASE_PATH=/staff-portal/` — both slashes are required or the portal will show a blank page.

### 3 — Install & set up DB

```bash
# Install all dependencies (one command covers all apps)
pnpm install

# Push the schema to create database tables
pnpm --filter @workspace/db run db:push
```

### 4 — Run

Open **three terminals** simultaneously:

```bash
# Terminal 1 — API Server (start first)
pnpm --filter @workspace/api-server run dev

# Terminal 2 — Store App
pnpm --filter @workspace/luxury-market run dev

# Terminal 3 — Staff Portal
pnpm --filter @workspace/staff-portal run dev
```

Or run all three at once using `concurrently`:

```bash
npm install -g concurrently
concurrently \
  "pnpm --filter @workspace/api-server run dev" \
  "pnpm --filter @workspace/luxury-market run dev" \
  "pnpm --filter @workspace/staff-portal run dev"
```

### 5 — Open in browser

| URL | App |
|-----|-----|
| `http://localhost:5173/` | Store App |
| `http://localhost:5174/staff-portal/` | Staff Portal |
| `http://localhost:3001/api/healthz` | API health check |

### Staff Portal credentials (mock auth)

| Role | Email | Password |
|------|-------|----------|
| Admin | `admin@brandmustaamal.sa` | `Admin@2024` |
| Staff | `staff@brandmustaamal.sa` | `Staff@2024` |

> Sessions are stored in `localStorage["staff_user"]`.

---

## Project Structure

```
/
├── artifacts/
│   ├── luxury-market/        # Store app — React + Vite
│   │   ├── src/
│   │   │   ├── pages/        # Home, Profile, Checkout, MyOrders…
│   │   │   ├── hooks/        # useAccount.ts (name, phone, city, iban)
│   │   │   ├── components/   # Layout, shared UI
│   │   │   └── lib/          # utils, SAUDI_CITIES
│   │   └── vite.config.ts
│   │
│   ├── staff-portal/         # Staff portal — React + Vite
│   │   ├── src/
│   │   │   ├── pages/        # Dashboard, Orders, Customers, Payments, Reports
│   │   │   ├── lib/
│   │   │   │   ├── data.ts   # MOCK_ORDERS + helpers
│   │   │   │   └── auth.ts   # Mock login/logout
│   │   │   └── components/   # Layout with sidebar
│   │   └── vite.config.ts
│   │
│   └── api-server/           # Express 5 REST API
│       ├── src/
│       │   ├── routes/       # brands, categories, listings, health
│       │   ├── lib/          # logger
│       │   ├── app.ts        # Express setup, CORS, middleware
│       │   └── index.ts      # Server entry — reads PORT
│       └── build.mjs         # esbuild bundler config
│
├── lib/
│   ├── db/                   # Drizzle ORM
│   │   └── src/schema/       # brands.ts, categories.ts, listings.ts
│   ├── api-spec/             # OpenAPI spec + Orval codegen config
│   └── api-client-react/     # Auto-generated React Query hooks
│
├── pnpm-workspace.yaml
├── tsconfig.json             # Root project references
└── package.json
```

### App ↔ Staff Portal sync (localStorage)

The two frontend apps communicate via the browser's `localStorage`:

| Key | Written by | Read by | Purpose |
|-----|-----------|---------|---------|
| `"orders"` | `Checkout.tsx` | `getAllOrders()` in portal | Real buyer orders |
| `"order_overrides"` | `updateOrderStatus()` in portal | `MyOrders.tsx` | Status updates from staff — syncs immediately via `StorageEvent` |
| `"brand_mstaamal_account"` | `useAccount.ts` | — | Buyer profile + IBAN |
| `"staff_user"` | `auth.ts` | `AuthGuard` | Staff session |

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `SESSION_SECRET` | ✅ | Session encryption key (min 32 chars) |
| `PORT` | ✅ | HTTP port — set per artifact in .env |
| `BASE_PATH` | ✅ | URL base path — `/` for store, `/staff-portal/` for portal |
| `VITE_API_BASE_URL` | Frontend only | API server URL for client-side fetching |
| `NODE_ENV` | Optional | `development` or `production` |

---

## Database & Seed

### Schema (Drizzle ORM)

**`brands`**
```typescript
id        serial PRIMARY KEY
name      text NOT NULL
slug      text NOT NULL UNIQUE
logo_url  text
```

**`categories`**
```typescript
id       serial PRIMARY KEY
name     text NOT NULL
slug     text NOT NULL UNIQUE
name_ar  text NOT NULL          // Arabic label shown in the store
```

**`listings`**
```typescript
id           serial PRIMARY KEY
title        text NOT NULL
description  text NOT NULL
price        numeric(10,2) NOT NULL
condition    text NOT NULL        // 'excellent' | 'good' | 'fair'
size         text
brand_id     integer → brands.id
category_id  integer → categories.id
images       text[]              // array of image URLs
seller_name  text NOT NULL
seller_phone text
city         text NOT NULL
washed       boolean DEFAULT false
created_at   timestamp DEFAULT now()
```

### Push schema to database

```bash
pnpm --filter @workspace/db run db:push
```

### Seed example data

```bash
# Add a brand
curl -X POST http://localhost:3001/api/brands \
  -H "Content-Type: application/json" \
  -d '{"name": "Gucci", "slug": "gucci"}'

# Add a category
curl -X POST http://localhost:3001/api/categories \
  -H "Content-Type: application/json" \
  -d '{"name": "Bags", "slug": "bags", "nameAr": "حقائب"}'

# Add a listing
curl -X POST http://localhost:3001/api/listings \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Gucci GG Marmont Bag",
    "description": "Excellent condition, used twice",
    "price": "2800",
    "condition": "excellent",
    "brandId": 1,
    "categoryId": 1,
    "images": [],
    "sellerName": "Nour",
    "sellerPhone": "0501234567",
    "city": "Riyadh",
    "washed": false
  }'
```

### Mock orders (staff portal only)

The 8 mock orders in the staff portal are hardcoded — no database needed:

```
artifacts/staff-portal/src/lib/data.ts → MOCK_ORDERS[]
```

They cover all 5 order statuses: `pending`, `processing`, `shipped`, `delivered`, `cancelled`.

---

## API Documentation

Base URL: `http://localhost:3001/api`

All responses are JSON. Errors return `{ "error": "message" }`.

---

### Health

#### `GET /api/healthz`

Returns server status.

**Response `200`**
```json
{ "status": "ok" }
```

---

### Brands

#### `GET /api/brands`

Returns all brands, sorted alphabetically by name.

**Response `200`**
```json
[
  { "id": 1, "name": "Gucci", "slug": "gucci", "logoUrl": null },
  { "id": 2, "name": "Nike", "slug": "nike", "logoUrl": "https://..." }
]
```

---

### Categories

#### `GET /api/categories`

Returns all categories, sorted alphabetically.

**Response `200`**
```json
[
  { "id": 1, "name": "Bags", "slug": "bags", "nameAr": "حقائب" },
  { "id": 2, "name": "Shoes", "slug": "shoes", "nameAr": "أحذية" }
]
```

---

### Listings

#### `GET /api/listings`

Returns all listings with brand and category data joined. Supports filtering and sorting via query params.

**Query Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `brandId` | number | Filter by brand ID |
| `categoryId` | number | Filter by category ID |
| `condition` | string | Filter by condition: `excellent`, `good`, `fair` |
| `minPrice` | number | Minimum price filter |
| `maxPrice` | number | Maximum price filter |
| `search` | string | Case-insensitive title search |
| `sortBy` | string | `price_asc`, `price_desc`, or omit for newest first |

**Example**
```
GET /api/listings?brandId=1&condition=excellent&sortBy=price_asc
```

**Response `200`**
```json
[
  {
    "id": 1,
    "title": "Gucci GG Marmont Bag",
    "description": "Excellent condition, used twice",
    "price": 2800,
    "condition": "excellent",
    "size": null,
    "brandId": 1,
    "brand": {
      "id": 1,
      "name": "Gucci",
      "slug": "gucci",
      "logoUrl": null
    },
    "categoryId": 1,
    "category": {
      "id": 1,
      "name": "Bags",
      "slug": "bags",
      "nameAr": "حقائب"
    },
    "images": [],
    "sellerName": "Nour",
    "sellerPhone": "0501234567",
    "city": "Riyadh",
    "washed": false,
    "createdAt": "2025-01-01T12:00:00.000Z"
  }
]
```

---

#### `GET /api/listings/:id`

Returns a single listing by ID, with brand and category joined.

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | number | Listing ID |

**Response `200`** — same shape as a single object from `GET /api/listings`

**Response `404`**
```json
{ "error": "Listing not found" }
```

**Response `400`** (invalid ID)
```json
{ "error": "Invalid ID" }
```

---

#### `POST /api/listings`

Creates a new listing.

**Request Body**
```json
{
  "title": "string (required)",
  "description": "string (required)",
  "price": "string — numeric (required)",
  "condition": "excellent | good | fair (required)",
  "size": "string (optional)",
  "brandId": "number (required)",
  "categoryId": "number (required)",
  "images": "string[] (required, can be empty [])",
  "sellerName": "string (required)",
  "sellerPhone": "string (optional)",
  "city": "string (required)",
  "washed": "boolean (optional, default false)"
}
```

**Response `201`**
```json
{ "id": 42, "title": "...", ... }
```

---

### Order Data Model (localStorage)

Orders created in the store app are stored in `localStorage["orders"]` and read by the staff portal. The shape is:

```typescript
interface Order {
  id: string              // "ORD-" + Date.now()
  listingId: string
  listingTitle: string
  listingBrand: string
  price: number
  shipping: number        // always 20
  commission: number      // price × 0.05
  total: number           // price + shipping + commission
  paymentMethod: "apple" | "card" | "mada"
  buyerName: string
  buyerPhone: string
  buyerCity: string
  buyerDistrict: string
  buyerStreet: string
  buyerBuilding: string
  buyerIBAN?: string      // SA + 22 digits
  sellerName: string
  sellerPhone: string
  sellerCity: string
  sellerIBAN?: string     // SA + 22 digits
  trackingNumber: string
  status: "pending" | "processing" | "shipped" | "delivered" | "cancelled"
  createdAt: string       // ISO 8601
  updatedAt: string
  shippingCompany: string // "Aramex" | "SMSA"
  eta: string             // ISO 8601
  notes?: string
}
```

---

## Deployment

### Production build

```bash
# Build all apps
pnpm run build

# Output locations:
# artifacts/luxury-market/dist/public/
# artifacts/staff-portal/dist/public/
# artifacts/api-server/dist/index.mjs
```

### Deploy on Replit

The project is configured for [Replit](https://replit.com) with auto-managed workflows:

1. Open the project on Replit
2. All three workflows start automatically:
   - `artifacts/api-server: API Server`
   - `artifacts/luxury-market: web`
   - `artifacts/staff-portal: web`
3. Click **Deploy** in Replit to publish to a `.replit.app` domain

### Deploy API Server (standalone)

```bash
cd artifacts/api-server
NODE_ENV=production \
DATABASE_URL=postgresql://... \
SESSION_SECRET=... \
PORT=3001 \
node --enable-source-maps dist/index.mjs
```

### Deploy frontends (standalone)

Both Vite apps build to static files. Serve them with any static file server (Nginx, Caddy, Vercel, Netlify):

```bash
# Build store app
PORT=5173 BASE_PATH=/ pnpm --filter @workspace/luxury-market run build
# Static files → artifacts/luxury-market/dist/public/

# Build staff portal
PORT=5174 BASE_PATH=/staff-portal/ pnpm --filter @workspace/staff-portal run build
# Static files → artifacts/staff-portal/dist/public/
```

**Nginx example config:**
```nginx
server {
    listen 80;

    # Store app
    location / {
        root /var/www/luxury-market/dist/public;
        try_files $uri $uri/ /index.html;
    }

    # Staff portal
    location /staff-portal/ {
        alias /var/www/staff-portal/dist/public/;
        try_files $uri $uri/ /staff-portal/index.html;
    }

    # API
    location /api/ {
        proxy_pass http://localhost:3001;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Environment variables in production

> ⚠️ Never commit `.env` files. Use your hosting platform's secret manager:
> - **Replit:** Secrets tab in the sidebar
> - **Vercel / Netlify:** Environment variables in project settings
> - **VPS:** `export VAR=value` or a systemd EnvironmentFile

---

## Tech Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Monorepo | pnpm workspaces | v10 |
| Frontend | React + Vite + TypeScript | React 19, Vite 7, TS 5.9 |
| Styling | Tailwind CSS | v4 |
| Routing | Wouter | v3.3.5 |
| Server State | TanStack Query | v5 |
| Charts | Recharts | v2.15 |
| Icons | Lucide React | latest |
| Animations | Framer Motion | v12 |
| Backend | Express | v5 |
| ORM | Drizzle ORM | v0.45 |
| Database | PostgreSQL | 16 / 17 |
| Validation | Zod | v3.25 |
| Build | esbuild | v0.27 |
| Node.js | — | v24 |

---

## Important Technical Notes

- **Wouter navigation:** Always use `window.history.back()` — `navigate(-1)` is not supported and causes a blank screen
- **BASE_URL in code:** Use `import.meta.env.BASE_URL` for internal links — never hardcode `/api/...` root-relative paths
- **StorageEvent:** `updateOrderStatus()` dispatches a `StorageEvent` so the store app reflects changes immediately without a page reload
- **`listing.brand`** is an object `{ id, name, slug, logoUrl }` — always use `listing.brand.name`, not `listing.brand`
- **PORT** is always read from `process.env.PORT` — never hardcode port numbers in Vite or Express config

---

## License

MIT
