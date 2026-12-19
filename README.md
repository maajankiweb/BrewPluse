# BrewPluse — Cafe & Restaurant Operating System

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Firebase-Firestore_%26_Auth-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Capacitor](https://img.shields.io/badge/Capacitor-8-119EFF?logo=capacitor&logoColor=white)](https://capacitorjs.com/)

**Live site:** [brewpluse.com](https://brewpluse.com)

BrewPluse is a full-stack cafe/restaurant management platform: a marketing site and SEO landing pages in front, and behind login a per-store dashboard covering POS counter billing, QR table ordering, a kitchen display system (KDS), tables, menu, inventory, staff, customers, coupons and hardware ordering. A Capacitor Android project wraps the experience for mobile. The codebase contains 120+ page routes and 50 API route handlers.

## Highlights

- **POS counter billing** (`/dashboard/[storeSlug]/pos`) — item search, dine-in/takeaway/delivery modes, table or customer tagging, cash/card/UPI tender, and thermal receipt/KOT printing support (58mm/80mm ESC/POS code in `src/lib/thermalPrinter.ts`).
- **QR table ordering** — public customer menu at `/m/[storeSlug]` and tokenised table routes (`/t/[token]`, `/t/[token]/menu`), with guest sessions, table tokens, pay-online or pay-later flows, dynamic UPI QR and request-bill API routes.
- **Kitchen Display System** (`/dashboard/[storeSlug]/kds`, `/kitchen`) — live order board moving tickets through placed → accepted → preparing → ready → served states (`src/lib/orderStateMachine.ts`).
- **Store operations dashboard** — orders and live orders, menu management, inventory, tables with printable QR stickers/sheets, staff, customers, coupons, billing/usage, TV menu, social/NFC links, Google-review settings, printer/UPI/security settings and support pages.
- **Payments** — Razorpay order creation, signature verification and webhook routes for table payments, setup fees and hardware orders, plus platform-billing settlement endpoints and a hardware store (QR stands, NFC cards) with cart.
- **Auth & onboarding** — email/password and Google sign-in routes, OTP send/verify onboarding, forgot-password flow, staff token signing, rate limiting and audit logging utilities.
- **AI-assisted features** — menu digitisation and assistant endpoints (Gemini/NVIDIA Nemotron route under `src/app/api/ai/`), and a "Brewie" dashboard section.
- **Demo mode** — a parallel `/demo/*` route tree mirrors the dashboard (POS, KDS, menu, tables, inventory…) so the product can be explored without a real store; demo/seed data comes from `scripts/seed-demo-cafe.mjs`.
- **Marketing & SEO surface** — feature, pricing, comparison, FAQ, blog and many use-case landing pages (cafe POS, QR ordering, restaurant billing, inventory, staff management…), with `sitemap.ts`, `robots.ts` and `llms.txt`.
- **Android app** — Capacitor 8 project under `android/` with `mobile:sync` / `mobile:build` scripts.

## Tech stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 15 (App Router, standalone output), React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS 3, Lucide icons, GSAP |
| Database | MongoDB via Mongoose (stores, orders, tables, payments…) |
| Realtime / auth | Firebase Firestore + Firebase Auth (client and Admin SDK) |
| Payments | Razorpay (orders, verification, webhooks), UPI QR |
| Mobile | Capacitor 8 (Android) |
| Email / OTP | Nodemailer (SMTP) |
| Validation | Zod |
| Tests | Node test files under `tests/` (ordering, kitchen, payments, Firestore rules…) |

## Project structure

```text
BrewPluse/
├── android/                  # Capacitor Android project
├── docs/                     # Specs, decisions and audit notes
├── public/                   # Logos, feature/hardware images, llms.txt
├── scripts/                  # Demo-cafe seeding, APK build helper
├── src/
│   ├── app/
│   │   ├── page.tsx          # Marketing homepage
│   │   ├── features/ pricing/ faq/ blog/ …   # Landing/SEO pages
│   │   ├── dashboard/[storeSlug]/            # Owner dashboard (POS, KDS,
│   │   │                                     # menu, tables, staff, …)
│   │   ├── demo/             # Mirrored demo dashboard
│   │   ├── m/[storeSlug]/    # Public customer QR menu
│   │   ├── t/[token]/        # Tokenised table ordering
│   │   ├── kitchen/ hub/ status/             # Kitchen, hub, status pages
│   │   ├── login/ signup/ setup/             # Auth and onboarding
│   │   └── api/              # 50 route handlers: orders, payments,
│   │                         # tables, auth, OTP, hardware, admin, AI…
│   ├── components/           # Navbar, dashboard/demo/hardware components
│   ├── lib/                  # Mongoose models, Firebase, Razorpay,
│   │                         # auth, OTP, printer, rate-limit utilities
│   └── middleware.ts
├── tests/                    # Phase and rules tests
├── capacitor.config.ts
├── firebase.json             # Firestore rules/indexes, emulators
├── firestore.rules
├── .env.example
└── package.json
```

## Getting started

Prerequisites: Node.js 18+ and npm, a MongoDB database (local or Atlas), and — for the full feature set — Firebase and Razorpay accounts.

```bash
git clone https://github.com/maajankiweb/BrewPluse.git
cd BrewPluse
npm install
cp .env.example .env.local   # then fill in your own values
npm run dev                  # http://localhost:3000
```

Useful scripts:

```bash
npm run build        # production build (standalone output)
npm run start        # serve on port 3000
npm run seed:demo    # seed a demo cafe (scripts/seed-demo-cafe.mjs)
npm run test:rules   # Firestore rules tests via Firebase emulator
npm run mobile:sync  # sync web assets into the Android project
```

The `/demo` routes let you explore the dashboard UI without creating a real store; treat everything there as sample data.

## Environment variables

Copy `.env.example` to `.env.local` and replace every value with your own. The template covers:

```env
# Database
MONGODB_URI=

# Auth and guest/table sessions
AUTH_SECRET=
GUEST_SESSION_SECRET=
TABLE_TOKEN_BYTES=
PENDING_PAYMENT_TTL_MINUTES=
MAX_ORDER_VALUE_INR=

# Email OTP (SMTP)
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
EMAIL_FROM=

# Runtime
NODE_ENV=
PORT=

# Firebase web config
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=

# Razorpay
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
RAZORPAY_WEBHOOK_SECRET=
NEXT_PUBLIC_RAZORPAY_KEY_ID=
```

Additional integrations referenced in code/docs (Firebase Admin service account, AI provider keys) must also be supplied through environment variables on the host. Never commit a filled-in `.env.local`, and rotate any credential that has ever appeared in a template, seed script or commit.

## Deployment

`next.config.js` uses Next.js **standalone output**, so the app can run on any Node host or container:

```bash
npm install
npm run build
npm run start
```

Firestore rules/indexes deploy with the Firebase CLI using `firebase.json` / `firestore.rules`. The production marketing site and app are served at [brewpluse.com](https://brewpluse.com); configure MongoDB, Firebase, Razorpay webhooks and SMTP on the host before enabling live ordering or payments. For Android, build the web app, run `npm run mobile:sync`, then open `android/` in Android Studio.

## Notes and disclaimer

- Demo routes, seeded cafes, testimonials and marketing copy in this repository are sample/placeholder content — they are not evidence of real customers, revenue or savings. Pricing claims on landing pages are marketing copy; confirm current plans on the live site.
- Payment, tax/GST, invoicing and refund behaviour must be configured and verified for your own business and jurisdiction before taking real orders. Test Razorpay in test mode first, and validate printed bills/KOTs on your actual printer hardware.
- QR table ordering depends on correct table-token, session and payment-webhook configuration; review `firestore.rules` and the auth/session code before exposing a store publicly.

## Contributing

Issues and pull requests are welcome. Keep changes scoped, add or update tests under `tests/` for ordering/payment logic, and never commit real store data, customer details or credentials.

## Author

Built and maintained by **MaaJanki Web Tech** — [maajankiwebtech.com](https://maajankiwebtech.com)
