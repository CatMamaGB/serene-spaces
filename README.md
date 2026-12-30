# Serene Spaces

Website and admin dashboard for a horse blanket cleaning and repair business in the northwest Chicago suburbs.

**Live site:** https://loveserenespaces.com

## What it does

**For customers**
- Service, pricing and service-area pages, plus a page for each town served
- Online pickup booking and a contact form, both rate limited

**For the business (sign-in required)**
- Service requests and contact inquiries in one dashboard
- Customer records
- Invoices: create, edit, download and email through Gmail
- Price list management
- Customer and invoice export

## Built with

- Next.js 15 (App Router), React 19 and TypeScript
- PostgreSQL with Prisma
- Auth.js, with Google sign-in and a hashed admin password
- Gmail API for email
- Tailwind CSS
- Google Analytics 4
- Hosted on Vercel

## Run it locally

You need Node.js and a PostgreSQL database.

```bash
npm install
npm run dev
```

Create a `.env.local` file first with at least:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `AUTH_SECRET` | Signs login sessions |
| `NEXTAUTH_URL` | `http://localhost:3000` for local work |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in and Gmail |
| `GMAIL_USER`, `GMAIL_REFRESH_TOKEN` | Sending email |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD_HASH` | Admin login (create the hash with `npm run hash-admin-password`) |

Never commit `.env` files.

## Author

Built by [Brianna Pirro](https://github.com/CatMamaGB).
