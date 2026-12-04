# VisionPrints — Vercel-ready ecommerce project

Professional-tech design with a black, white and grey palette. Built with Next.js App Router, Prisma/PostgreSQL, Supabase Auth and Stripe Checkout in NZD.

## Included features
- Responsive homepage and product catalogue with search/category filtering
- Product detail pages, stock display and custom personalisation fields
- Browser shopping cart with quantity edits and removal
- Server-side validation of product availability, prices and coupon codes
- Stripe Checkout in NZD, with NZ/AU shipping address collection
- Signed Stripe webhook confirms payment before an order is marked PAID
- Stock decremented in a database transaction after verified payment
- Customer order lookup using order reference plus checkout email
- Admin login via Supabase Auth and trusted `app_metadata.role = "admin"`
- Admin product create/edit/hide/delete (products with order history cannot be deleted)
- Admin order production stages
- Coupon creation and activation/deactivation
- Basic dashboard revenue/order/product metrics
- Vercel deployment configuration is standard Next.js; no domain required

## Run locally
1. Install Node.js 20 or newer.
2. Create a Supabase project. Copy its PostgreSQL connection string, Project URL and anon key.
3. Copy `.env.example` to `.env.local` and fill in all values.
4. Run `npm install`.
5. Run `npx prisma generate` then `npx prisma db push`.
6. Run `npm run db:seed` to add sample products.
7. Run `npm run dev`, then open `http://localhost:3000`.

## Supabase admin account
Create the admin user in Supabase Authentication. Then, using a trusted server-side Supabase Admin API process (never browser code), set the user's `app_metadata` to include:
`{ "role": "admin" }`
Do not put the Supabase service-role key in this project’s client-side environment. The admin dashboard checks this trusted claim on the server.

The login page uses Supabase email/password authentication. Enable email/password in Supabase Auth. Configure redirect/site URLs for localhost and your Vercel URL.

## Stripe test setup
1. Create/use a Stripe account in test mode and put the test secret key in `STRIPE_SECRET_KEY`.
2. Configure a webhook endpoint:
   `https://YOUR-VERCEL-URL/api/stripe-webhook`
3. Subscribe to `checkout.session.completed` and `checkout.session.expired`.
4. Put the webhook signing secret in `STRIPE_WEBHOOK_SECRET`.
5. Set `NEXT_PUBLIC_SITE_URL` to your current localhost or Vercel URL.
6. Test using Stripe test card details from Stripe's official documentation.

Do not use live payment keys until the Stripe account owner has completed Stripe's business and identity requirements. Never expose secret keys in `NEXT_PUBLIC_` variables.

## Deploy to Vercel
1. Push this project to a GitHub repository.
2. In Vercel, choose Add New → Project and import the repository.
3. Add every variable from `.env.example` in Vercel Project Settings → Environment Variables.
4. Deploy. The project uses standard Next.js build output.
5. Run Prisma schema deployment (`npx prisma db push`) against the production database before opening the store. For a mature production workflow, convert schema changes to reviewed Prisma migrations.
6. Add the Stripe webhook endpoint for the Vercel deployment and update `NEXT_PUBLIC_SITE_URL`.
7. Add the Vercel URL to Supabase Auth allowed redirect URLs. A custom domain is not needed yet.

## Important production work still required
This is a substantial functional starter, not a certified production system. Before accepting public orders:
- Implement stock reservations/expiry for concurrent checkouts. Current checkout checks stock, but does not reserve it until Stripe confirms payment; simultaneous customers could attempt to buy the final unit. The webhook fails safely rather than allowing negative stock, but that exceptional payment requires reconciliation/refund.
- Add automated integration tests and load/security testing, rate limiting, bot protection and monitoring.
- Configure email receipts and transactional order notifications (no email provider is wired yet).
- Add customer accounts if desired; order lookup currently requires email plus order reference.
- Add shipping pricing, GST/tax configuration, returns/refunds workflow and legal pages.
- Configure Supabase Storage and a controlled image-upload workflow; product images currently use image URLs.
- Add idempotent refund handling and staff audit logs.
- Review privacy, terms, shipping and returns policies for your business and jurisdiction.

No external accounts are connected by this code. The integrations become operational after you configure your own Supabase and Stripe credentials and test the deployment.
