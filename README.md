# NaijaMarket Backend

A starter backend for a Nigeria-first marketplace using Node.js, Express, PostgreSQL and Prisma.

## Included
- Customer and seller registration, password hashing, JWT authentication
- Role-protected product creation and editing
- Public active-product catalogue
- Order creation with server-side product pricing and stock checks
- 5% platform commission calculation (500 basis points by default)
- Order history for the signed-in customer
- Security headers, request size limit, CORS and basic rate limiting

## Important scope and launch caveats
This is a runnable MVP backend scaffold, not a production launch. It does **not** yet include:
- Paystack initialization, signed webhook processing, payment verification or refunds
- Seller identity/KYC checks, bank-account onboarding or actual payouts
- Admin management endpoints, delivery integration, email/SMS verification or password reset
- Multi-seller checkout, tax/delivery pricing, disputes, returns or audit tooling

Do not accept live payments until those pieces, reconciliation, monitoring, backups and security review are complete. The 5% fee is calculated on item subtotal before any delivery fee or provider fees; the commercial policy must be confirmed before launch.

## Requirements
- Node.js 20+
- PostgreSQL 14+

## Run locally
1. Copy `.env.example` to `.env` and set `DATABASE_URL` and a random `JWT_SECRET` (at least 32 characters).
2. Create an empty PostgreSQL database named `naijamarket`.
3. Install dependencies: `npm install`
4. Generate Prisma client: `npm run db:generate`
5. For the very first empty database only, apply the starter schema with `npx prisma db push`.
   Before handling real customer data, switch to versioned Prisma migrations (`npx prisma migrate dev --name init` against a development database, commit the generated `prisma/migrations` folder, then use `npx prisma migrate deploy` for later production releases).
6. Start development server: `npm run dev`

API base URL: `http://localhost:4000`

## API endpoints

### Health
- `GET /health`

### Authentication
- `POST /api/auth/register`
  - Customer: `{ "name":"Ada", "email":"ada@example.com", "password":"a-long-password" }`
  - Seller: `{ "name":"Ada", "email":"ada@example.com", "password":"a-long-password", "accountType":"SELLER", "shopName":"Ada Stores" }`
- `POST /api/auth/login`
  - `{ "email":"ada@example.com", "password":"a-long-password" }`
  - Returns a short-lived bearer token. Store it securely on the client; do not put it in local storage in a browser production app.

### Products
- `GET /api/products`
- `GET /api/products?category=Electronics`
- `POST /api/products` (SELLER or ADMIN bearer token)
  - `priceKobo` is in kobo: ₦1,000 = `100000`.
- `PATCH /api/products/:id` (own product seller or ADMIN)

### Orders
- `POST /api/orders` (authenticated customer)
  - `{ "items":[{"productId":"PRODUCT_ID","quantity":1}], "shippingAddress":{"recipient":"Ada","phone":"08000000000","address":"12 Example Road","city":"Lagos","state":"Lagos"} }`
  - Product prices and stock are read from the database, not trusted from the client.
  - MVP currently allows one seller per order. Stock is reserved/decremented when the pending order is created; cancellation/expiry stock restoration must be implemented before production.
- `GET /api/orders/mine` (authenticated customer)

## Currency handling
Store money as integer kobo, never floating-point naira. Convert for display only.

## Before production
- Add tests and CI; use a managed PostgreSQL service with backups.
- Add refresh-token/session revocation and email/phone verification.
- Add admin bootstrap and least-privilege admin controls.
- Implement Paystack with server-only secret keys, signed webhook verification, idempotency, transaction verification and reconciliation.
- Decide seller settlement policy and validate Paystack subaccount requirements.
- Add transactional stock release for unpaid/expired/cancelled orders.
- Add privacy policy, terms, seller terms, refund/dispute policy and applicable Nigerian regulatory/tax review.

## Render deployment
The included `render.yaml` is a Render Blueprint for an early-stage MVP. It creates a managed PostgreSQL database and Node web service, connects them with the internal database URL, generates a JWT secret, and runs `prisma db push` as a pre-deploy schema sync. Render pre-deploy commands require a paid web-service plan. `db push` is acceptable only while the schema is still being established and before important production data exists; before ongoing production changes, generate and commit Prisma migrations and change the pre-deploy command to `npx prisma migrate deploy`.
