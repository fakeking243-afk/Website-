# Tamil Textile Mart — E-Commerce Platform

Production-ready textile e-commerce architecture (Next.js + TypeScript + PostgreSQL + Prisma).

> ⚠️ **Status**: Phase 1 of 15 (Project Setup + UI System). See `BUILD_PLAN.md` for full roadmap.
> No fake functionality is included. Every integration that needs real credentials (payment,
> storage, SMS/WhatsApp) is scaffolded with clear `TODO: ADD CREDENTIALS` markers — nothing is
> simulated as "working" until real keys are wired in.

## 1. Requirements
- Node.js 20+
- PostgreSQL 15+
- npm or pnpm

## 2. Installation
```bash
npm install
```

## 3. Environment Setup
```bash
cp .env.example .env
# fill in DATABASE_URL, AUTH_SECRET, payment/storage keys later
```

## 4. Database Setup
```bash
# create a local/hosted PostgreSQL database, then:
npx prisma migrate dev --name init
```

## 5. Prisma Migration
Schema lives in `prisma/schema.prisma`. After editing:
```bash
npx prisma migrate dev
npx prisma generate
```

## 6. Seed Database
```bash
npx prisma db seed
```
(seed script arrives in Phase 2 alongside the Prisma client wiring)

## 7. Development Server
```bash
npm run dev
```

## 8. Production Build
```bash
npm run build
npm start
```

## 9. Payment Configuration
Payment is abstracted behind `services/payment/` (added in Phase 8). Razorpay (or any
Indian gateway) keys go in `.env` — **never** in source code. Server verifies every
payment signature before marking an order as paid.

## 10. Deployment
- App: Vercel / any Node host supporting Next.js
- DB: managed PostgreSQL (Neon, Supabase, RDS, etc.)
- Images: S3-compatible bucket / Cloudinary
- Domain + SSL: custom domain with HTTPS enforced

## 11. Security Notes
- All secrets via environment variables only (`.env`, never committed)
- Passwords hashed with bcrypt/argon2
- JWT/session auth with httpOnly secure cookies
- Server-side payment + webhook signature verification
- Rate limiting on auth & checkout endpoints
- Input validation (zod) on every API route
