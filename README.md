# Rajmudra

The website of Rajmudra Media LLP, a company in Nagpur that builds digital infrastructure and runs a multimedia agency. Live at [rajmudramedia.com](https://rajmudramedia.com).

One Next.js app holds four areas:

| Area | Address | Code |
|---|---|---|
| Public site, blog, academy and payments | `/` | `app/(public)` |
| Member area | `/members` | `app/(members)` |
| Admin console | `/admin` | `app/(admin)`, `app/(admin-bare)` |
| Server endpoints | `/api` | `app/api` |

It uses Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Supabase.

## Run it

You need Node.js and npm.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open <http://localhost:3000>. The public pages work with empty settings.

Before you open a pull request:

```bash
npm run lint
npx tsc --noEmit
npm run build
```

There are no automated tests. [loadtest/README.md](loadtest/README.md) explains the load tests, which run against a local build only.

## Settings

[`.env.example`](.env.example) lists the settings with a comment for each. Fill in only what you need, in `.env.local`:

| To use | Set |
|---|---|
| Saved leads and payments | `SUPABASE_URL`, `SUPABASE_SECRET_KEY` |
| Member accounts, and blog posts from the database | `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` |
| Google sign-in on our own domain | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` |
| Emails to leads and customers | `RESEND_API_KEY`, `RESEND_FROM` |
| The payment page | the `ZOHO_PAY_*` and `NEXT_PUBLIC_ZOHO_PAY_*` settings |
| Analytics | the settings for Google, Meta, Clarity and PostHog |

These are used in the code but are not in `.env.example`:

| To use | Set |
|---|---|
| The admin login at `/admin/login` | `ADMIN_CONSOLE_EMAIL`, `ADMIN_CONSOLE_PASSWORD_HASH`, `ADMIN_CONSOLE_SECRET` (32 characters or more) |
| Emails to the team for new leads | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `LEAD_TO` |
| Payment details on invoices | `INVOICE_BANK_DETAILS`, `INVOICE_UPI_ID` |
| Signed invoice links | `INVOICE_LINK_SECRET` (falls back to `ADMIN_CONSOLE_SECRET`) |

`node scripts/hash-admin-password.mjs "<password>"` prints the password hash and a suggested secret.

Meta Pixel and Google Tag Manager fall back to the live accounts when their settings are empty.

Never commit `.env.local`.

### Database

The tables are in `supabase/migrations`. Run the files in number order in the Supabase SQL Editor. [docs/members-setup.md](docs/members-setup.md) covers the full setup of member accounts, sign-in and the blog editor.

## Deploy

The site runs on Vercel. For a release:

1. Run any new migration in Supabase first.
2. Add new settings in the Vercel project.
3. Merge the pull request into `main`.

`npm run build` is the build command.

## Where content lives

| Content | Place |
|---|---|
| Text of the main and service pages | `lib/pages` |
| Company details and links | `lib/site.ts`, `lib/site-links.ts` |
| Case studies | `lib/case-studies-clients.ts`, `lib/case-studies-products.ts` |
| Jobs | `lib/jobs.ts` |
| Academy programs | `lib/academy.ts` |
| Blog posts | written at `/admin/blog`, or in `lib/blog-posts.ts` |
| Email texts | `lib/email` |
| Images | `public` |

Read [docs/page-guide.md](docs/page-guide.md) before you write or change a page. It has the approved facts, prices and wording. [docs/revamp-brief.md](docs/revamp-brief.md) has the decisions behind the current site.
