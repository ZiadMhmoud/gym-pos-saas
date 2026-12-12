<div align="center">
  <h1>Signal — Gym Management & POS SaaS</h1>
  <p><strong>Multi-branch Gym Operations, QR Attendance, Member Wallets, Class Scheduling & Point of Sale Platform</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
    <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Prisma-7-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
    <img src="https://img.shields.io/badge/Redis-7-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
    <img src="https://img.shields.io/badge/Socket.IO-4-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
    <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
    <img src="https://img.shields.io/badge/Vitest-Tested-6E9F18?style=flat-square&logo=vitest&logoColor=white" alt="Vitest" />
  </p>
</div>

---

## Overview

**Signal** is a full-stack SaaS platform built for modern gyms and fitness clubs. It unifies front-desk check-in terminals, subscription & freeze management, member digital wallets, retail POS, trainer class bookings, multi-branch operations, and tenant licensing in a single type-safe Next.js + PostgreSQL architecture with real-time updates powered by Redis and a standalone Socket.IO microservice.

---

## Key Features

- **Member & Subscription Lifecycle**: Full member profiles with unique QR codes (`qrCode` & `qrSecret`), subscription plans, active/expired/cancelled/frozen statuses, and freeze duration tracking (`SubscriptionFreeze`).
- **QR Attendance Terminal (`app/(terminal)/attendance`)**: Fast check-in/check-out terminal with live capacity enforcement (`MAX_GYM_CAPACITY`).
- **Digital Member Wallets**: Built-in wallet balances supporting top-ups, POS purchases, subscription payments, and refunds with full transaction history.
- **Retail POS, Shifts & Coupons**: Categorized product inventory, checkout sales, percentage/fixed coupons, shift tracking, and multi-method payments (`CASH`, `CARD`, `WALLET`).
- **Classes & Bookings**: Trainer-assigned gym classes with capacity/status booking management (`CONFIRMED`, `ATTENDED`, `CANCELLED`).
- **Multi-Branch & SaaS Licensing**: Branch management, operating hours enforcement, override PIN support, and tenant license tiers (`BASIC`, `PRO`, `ENTERPRISE`).
- **Security & Observability**:
  - Role-based access control (`SUPER_ADMIN`, `ADMIN`, `CASHIER`, `TRAINER`)
  - TOTP Two-Factor Authentication (`otplib` + QR provisioning)
  - Comprehensive `AuditLog` tracking across logins, price changes, refunds, and entity mutations
  - Zod request validation, JWT (`jose`), and GitHub Actions CI & Test workflows (`.github/workflows`)
- **Real-Time Microservice (`socket-server/`)**: Standalone Node.js + Socket.IO + Redis (`ioredis`) service for live attendance and dashboard events.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4 |
| **Backend & Validation** | Next.js Route Handlers, Zod, `jose` (JWT), `otplib` (2FA), `bcryptjs`, Nodemailer |
| **Database & Caching** | PostgreSQL 16, Prisma 7 (`@prisma/adapter-pg`), Redis 7 (`ioredis`) |
| **Real-Time** | Socket.IO (`socket.io` + `socket.io-client`) |
| **DevOps & Quality** | Docker & Docker Compose, GitHub Actions, Vitest, Testing Library, ESLint, Prettier, Husky |

---

## Project Structure

```text
gym-pos-saas/
├── app/
│   ├── (auth)/               # Authentication & 2FA flows
│   ├── (dashboard)/          # Admin & cashier panels (classes, inventory, members, pos, settings, subscriptions)
│   ├── (terminal)/           # QR attendance check-in terminal
│   ├── members/              # Member portal views
│   └── api/                  # REST API routes (auth, attendance, branches, classes, coupons, cron, health, members, products, reports, sales, shifts, subscriptions, wallet)
├── prisma/
│   ├── schema.prisma         # PostgreSQL data model
│   └── seed.ts               # Database seed script
├── socket-server/            # Standalone Socket.IO + Redis real-time service
├── __tests__/                # Vitest unit & integration tests
├── .github/workflows/        # CI & automated test pipelines
├── Dockerfile                # Multi-stage production container (non-root nextjs user)
└── docker-compose.yml        # PostgreSQL 16 + Redis 7 + App orchestration
```

---

## Getting Started

### Option 1: Docker Compose (Recommended)

1. Clone the repository:
   ```bash
   git clone https://github.com/ZIADMMX/gym-pos-saas.git
   cd gym-pos-saas
   ```
2. Start PostgreSQL, Redis, and the Next.js app:
   ```bash
   docker compose up -d --build
   ```

### Option 2: Local Development

1. Install dependencies:
   ```bash
   npm install
   cd socket-server && npm install && cd ..
   ```
2. Configure environment variables:
   ```bash
   cp .env.example .env.local
   ```
3. Generate Prisma client and run migrations:
   ```bash
   npx prisma generate
   npx prisma migrate dev
   npx prisma db seed
   ```
4. Run the web app and socket server:
   ```bash
   npm run dev
   # In a separate terminal:
   cd socket-server && npm start
   ```

---

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Next.js development server |
| `npm run build` | Build production bundle |
| `npm start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm test` | Run Vitest test suite |
| `npm run test:ui` | Open Vitest UI |
