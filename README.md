# Dharitri

Dharitri is a cattle-care web app for owners who want to keep records of their cows, find a veterinarian, or browse care products and news. It uses Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, and Supabase Auth and Postgres.

## Explore the app

| Route | What you can do |
| --- | --- |
| `/vets` | Search veterinarians by name, city, or specialty and filter by specialization. |
| `/products`, `/news` | Browse the product catalog and read news from the Supabase-backed listings. |
| `/donate` | Choose an amount, view the payment QR code, and submit a transaction reference. The form records the donor’s submission. |
| `/auth`, `/dashboard` | Sign up or sign in with email and password, then manage the cows associated with your account. |
| `/my-cows` | Explore a searchable herd view populated with sample records. Use the dashboard for your own cow records. |
| `/admin/dashboard` | Access administration pages for products, news, veterinarians, users, and donations. Middleware checks the signed-in user’s `profiles.role` for `admin`. |

The [language context](src/context/LanguageContext.tsx) registers English, Hindi, Marathi, Gujarati, Odia, and Bengali.

## Run locally

You’ll need npm, a Node.js version compatible with Next.js 14.0.4 (minimum 18.17), and a Supabase project.

```sh
git clone https://github.com/yedmahos/dharitri.git
cd dharitri
npm ci
```

Create `.env.local` in the repository root with the connection details for your Supabase project:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_ANON_KEY
```

The separate [server-side admin client](src/lib/admin-supabase.ts) reads `SUPABASE_SERVICE_ROLE_KEY`. If you use that helper, supply the key through the server environment and keep it out of browser code and version control.

Point the app at a database with the Dharitri schema. For a fresh database, review the [SQL migrations](supabase/migrations) first. They define profiles, cows, milk production, products, news, vets, and donations, alongside access policies and sample data. Several files share a migration version prefix, and two define the products table. Reconcile those entries before applying the history to a new project.

```sh
npm run dev
```

Open [localhost:3000](http://localhost:3000). To check the database connection, visit `/vets` and search for a veterinarian you have added. To check authentication and cow records, sign in at `/auth`, add a cow from the dashboard, and refresh the page.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server. |
| `npm run lint` | Run the Next.js lint command. |
| `npm run build` | Create a production build. |
| `npm start` | Serve the production build after it completes. |

## Where to make changes

- [src/app](src/app) contains the page routes, layouts, and admin cow API route.
- [src/components](src/components) contains the cow forms, directories’ supporting UI, donation flow, and admin management components.
- [src/middleware.ts](src/middleware.ts) handles session and role checks for protected routes.
- [src/translations](src/translations) contains the language dictionaries.
- [supabase/migrations](supabase/migrations) contains the database definitions and seed SQL.
