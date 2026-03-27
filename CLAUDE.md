# CLAUDE.md - Centrika Banking Platform

## Project Overview

Centrika Neobank is Rwanda's first 100% mobile neobank. This is a monorepo containing three applications: an Express.js API server, a React Native (Expo) mobile app, and a Next.js admin backoffice dashboard.

**Domain**: Fintech / Neobanking (regulated by BNR - National Bank of Rwanda)

## Repository Structure

```
centrika-banking-platform/
├── server/              # Express.js backend API (Node.js)
│   ├── routes/          # API route handlers (.ts and .js)
│   ├── services/        # Business logic services
│   ├── middleware/       # Auth, rate limiting, validation
│   ├── drizzle.config.js
│   └── index.js         # Main server entry point
├── mobile/              # React Native (Expo ~49) mobile app
│   └── src/
│       ├── screens/     # App screens
│       ├── components/  # Reusable components
│       ├── services/    # API clients and utilities
│       ├── navigation/  # React Navigation config
│       ├── contexts/    # React Context state management
│       ├── constants/   # App constants
│       ├── theme/       # Centrika branding (#1A73E8 primary)
│       └── utils/       # Helpers (i18n, validation)
├── backoffice/          # Next.js 14 admin dashboard
│   ├── pages/           # Next.js pages (dashboard, users, kyc-review, etc.)
│   ├── components/      # Chakra UI components
│   └── utils/           # Helper functions
├── shared/              # Shared code across apps
│   ├── schema.ts        # Drizzle ORM database schema (source of truth)
│   └── types.ts         # Shared TypeScript types
├── Dockerfile           # Multi-stage Docker build (Alpine, port 8000)
├── Procfile             # Heroku deployment
├── vercel.json          # Vercel deployment
└── railway.json         # Railway deployment
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Express.js 4.18, Node.js >=18 |
| Database | PostgreSQL (Neon serverless) via Drizzle ORM |
| Mobile | React Native 0.72, Expo ~49, React Navigation v6 |
| Backoffice | Next.js 14, Chakra UI 2.8, Recharts |
| Auth | JWT (jsonwebtoken), bcryptjs |
| Security | Helmet, express-rate-limit, express-validator |
| Cloud | AWS (S3, Textract, Rekognition) for KYC |
| Payments | MoMo Rwanda integration |

## Common Commands

### Server
```bash
cd server && npm install
npm run dev          # Start dev server (port 8000)
npm start            # Production start
```

### Mobile
```bash
cd mobile && npm install
npx expo start       # Start Expo dev server
npx expo start --ios # iOS simulator
npx expo start --android # Android emulator
```

### Backoffice
```bash
cd backoffice && npm install
npm run dev          # Start Next.js dev server (port 3000)
npm run build        # Production build
npm run lint         # ESLint
npm run type-check   # TypeScript type checking
```

### Database
```bash
npx drizzle-kit push   # Push schema changes to database
npx drizzle-kit studio # Open Drizzle Studio GUI
```

## Database Schema

The single source of truth for the database is `shared/schema.ts` using Drizzle ORM. Key tables:

- **users** - User accounts with KYC status
- **wallets** - User wallets with balances
- **transactions** - Financial transactions
- **cards** - Virtual/physical card management
- **kycDocuments** - KYC verification documents
- **adminUsers** - Backoffice admin accounts
- **auditLogs** - Audit trail
- **notifications** - Push/email notifications

When modifying the schema, always update `shared/schema.ts` and run `npx drizzle-kit push`.

## API Routes

Routes live in `server/routes/`. There are both TypeScript (`.ts`) and JavaScript (`.js`) versions — the `.js` "simple" variants are simplified implementations used for certain deployments.

| Route File | Purpose |
|-----------|---------|
| `auth.ts` / `auth-simple.js` | Registration, login, OTP verification |
| `users.ts` | User profiles |
| `kyc.ts` / `kyc-simple.js` | KYC document upload and verification |
| `transactions.ts` / `transactions-simple.js` | Transfers, transaction history |
| `cards.ts` / `cards-simple.js` | Virtual/physical card management |
| `momo.ts` / `momo-simple.js` | MoMo Rwanda mobile money |
| `admin.ts` / `admin-simple.js` | Admin operations |
| `payments.ts` | Payment processing |

## Authentication

- **User auth**: JWT tokens via `authMiddleware` in `server/middleware/auth.ts`
- **Admin auth**: Separate JWT flow via `adminAuthMiddleware`
- **Optional auth**: `optionalAuthMiddleware` for endpoints that work with or without auth
- Passwords hashed with bcryptjs
- Rate limiting: 100 requests per 15 minutes

## Key Environment Variables

```
DATABASE_URL          # PostgreSQL connection string (Neon)
JWT_SECRET            # JWT signing secret
NODE_ENV              # production | development
PORT                  # Server port (default: 8000)
API_URL               # Backend API URL for frontends
ALLOWED_ORIGINS       # CORS whitelist
AWS_REGION            # AWS region for KYC services
AWS_ACCESS_KEY_ID     # AWS credentials
AWS_SECRET_ACCESS_KEY # AWS credentials
S3_BUCKET_NAME        # KYC document storage
MOMO_API_URL          # MoMo Rwanda API endpoint
MOMO_COLLECTION_USER_ID
MOMO_COLLECTION_API_KEY
```

## Compliance & Regulatory Constraints

This is a **regulated fintech application**. Key constraints:

- **BNR Tier II limits**: Max 1,000,000 RWF per transaction, 2,000,000 RWF balance limit
- **KYC required**: Users must complete identity verification (AWS Textract + Rekognition)
- **BNR J+1 reporting**: Automated daily compliance reports to the National Bank of Rwanda
- **Audit trail**: All admin and financial operations are logged in `auditLogs`

**Do not** modify transaction limits, KYC flows, or reporting logic without understanding regulatory implications.

## Code Conventions

- **Mixed language**: Codebase uses both TypeScript and JavaScript. Follow the language of the file you're editing.
- **No strict TypeScript**: Backoffice has `strict: false` in tsconfig.
- **Mobile path aliases**: Use `@components`, `@screens`, `@services`, etc. (configured in `mobile/babel.config.js`).
- **Backoffice UI**: Use Chakra UI components and Emotion for styling.
- **No test framework**: Tests are not yet set up — avoid introducing test dependencies without discussion.
- **No formatter config**: No Prettier or shared formatter configured.
- **No git hooks**: No Husky or pre-commit hooks.

## Deployment

Multiple deployment targets are configured:

- **Docker**: Multi-stage build, runs as non-root `centrika` user, port 8000
- **Vercel**: `vercel.json` with `deploy-server.js` entry
- **Railway**: `railway.json` with NIXPACKS builder
- **Heroku**: `Procfile` → `node server/simple-server.js`

Server health check endpoints: `GET /health` and `GET /`

## Security Notes

- Never commit `.env` files or secrets to the repository
- CORS is configured with explicit origin whitelisting
- Helmet.js sets security headers (CSP, X-Frame-Options, etc.)
- Rate limiting is applied globally
- Admin routes require separate admin JWT authentication
- KYC documents are stored in S3, not locally
