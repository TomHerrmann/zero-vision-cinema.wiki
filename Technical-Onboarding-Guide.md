# Zero Vision Cinema — Technical Onboarding Guide
### For Project Managers | June 2026

---

## SECTION 1: THE STACK & COMPONENT MAPPING

This application is a **single, unified codebase** — there is no "frontend app" and "backend app" living separately. Everything lives in one Next.js repository deployed on Vercel. Here is every major technology in use and what it does.

---

### 1.1 The Application Framework

**Next.js 15**
This is the engine the entire site runs on. Think of it as the building itself — everything else is a room inside it. Next.js handles routing (what URL shows what page), server-side rendering (building pages on the [Server](ZVC-Casual-Tech-Dictionary#client-vs-server) before sending them to a user's [Browser/Client](ZVC-Casual-Tech-Dictionary#client-vs-server)), and [API Endpoints](ZVC-Casual-Tech-Dictionary#api-endpoint) (the hidden backend routes that talk to Stripe, send emails, etc.).

**Payload CMS 3**
This is our Content Management System — the "admin brain" of the application. It provides the admin dashboard at `/admin` where content editors can create events, manage media, and view orders. Crucially, Payload is embedded *directly inside* our Next.js app — it's not a separate service. It manages and enforces our data [schemas](ZVC-Casual-Tech-Dictionary#schema) (what fields an Event has, what fields an Order has, etc.) and provides the database query layer. When our backend needs data internally without making a web request, it queries Payload's [Local API](ZVC-Casual-Tech-Dictionary#local-api).

---

### 1.2 The Database

**Vercel Postgres** via `@payloadcms/db-vercel-postgres`
This is our relational SQL [database](ZVC-Casual-Tech-Dictionary#database) — the single source of truth for all structured data (events, orders, users, locations, articles). It's hosted on Vercel's infrastructure, co-located with our app deployment. Payload CMS is the only thing that reads and writes to it; no code talks to the database directly, only through Payload's query layer (e.g., `payload.find(...)`, `payload.create(...)`).

---

### 1.3 File & Asset Storage

**Vercel Blob Storage** via `@payloadcms/storage-vercel-blob`
This is our cloud file storage, equivalent to Amazon S3. When an admin uploads an event poster image in the Payload admin panel, the file gets stored here automatically. Files are served from a public Vercel [Blob Store](ZVC-Casual-Tech-Dictionary#blob-store) CDN URL. The `media` collection in Payload tracks the metadata (filename, alt text) while the actual binary file lives in Blob Storage.

---

### 1.4 The Payment Gateway

**Stripe** via `stripe`, `@stripe/stripe-js`, `@stripe/react-stripe-js`, and `@payloadcms/plugin-stripe`
Stripe handles all money movement. Our specific integration uses **Stripe Payment Links** — not an embedded checkout form on our site. When an admin creates an event with a price in the Payload dashboard, our code automatically utilizes the Stripe [SDK](ZVC-Casual-Tech-Dictionary#sdk) behind the scenes to generate a Stripe Product, a Stripe Price, and a hosted Stripe Payment Link. The "Get Tickets" button on the site is simply a link to that Stripe-hosted page.

---

### 1.5 Transactional Email (Ticket Confirmations & Contact Forms)

**Resend** via `resend` and `@payloadcms/email-resend`
Resend is our email delivery service. It has two roles: (1) Payload uses it internally to send system emails (admin password resets, etc.), and (2) our [webhook](ZVC-Casual-Tech-Dictionary#webhook) handler uses the Resend [SDK](ZVC-Casual-Tech-Dictionary#sdk) directly to send the ticket confirmation email to customers after purchase. The "from" address is `info@zerovisioncinema.com`.

**React Email** via `@react-email/components`
This is the library used to build the ticket email itself. It lets us write the email template as a React component with inline styles, then Resend renders it to HTML before sending. The email template lives at `emails/TicketEmail.tsx`. Read more about it in the [React Email](ZVC-Casual-Tech-Dictionary#react-email) dictionary entry.