Welcome to the zero-vision-cinema wiki!
# Zero Vision Cinema — Technical Onboarding Guide
### For Project Managers | June 2026

---

## SECTION 1: THE STACK & COMPONENT MAPPING

This application is a **single, unified codebase** — there is no "frontend app" and "backend app" living separately[cite: 1]. Everything lives in one Next.js repository deployed on Vercel[cite: 1]. Here is every major technology in use and what it does[cite: 1].

---

### 1.1 The Application Framework

**Next.js 15**
This is the engine the entire site runs on[cite: 1]. Think of it as the building itself — everything else is a room inside it[cite: 1]. Next.js handles routing (what URL shows what page), server-side rendering (building pages on the server before sending them to a user's browser), and [API Endpoints](#api-endpoint) (the hidden backend routes that talk to Stripe, send emails, etc.)[cite: 1].

**Payload CMS 3**
This is our Content Management System — the "admin brain" of the application[cite: 1]. It provides the admin dashboard at `/admin` where content editors can create events, manage media, and view orders[cite: 1]. Crucially, Payload is embedded *directly inside* our Next.js app — it's not a separate service[cite: 1]. It manages and enforces our data [schemas](#schema) (what fields an Event has, what fields an Order has, etc.) and provides the database query layer[cite: 1].

---

### 1.2 The Database

**Vercel Postgres** via `@payloadcms/db-vercel-postgres`
This is our relational SQL [database](#database) — the single source of truth for all structured data (events, orders, users, locations, articles)[cite: 1]. It's hosted on Vercel's infrastructure, co-located with our app deployment[cite: 1]. Payload CMS is the only thing that reads and writes to it; no code talks to the database directly, only through Payload's query layer (e.g., `payload.find(...)`, `payload.create(...)`)[cite: 1].

---

### 1.3 File & Asset Storage

**Vercel Blob Storage** via `@payloadcms/storage-vercel-blob`
This is our cloud file storage, equivalent to Amazon S3[cite: 1]. When an admin uploads an event poster image in the Payload admin panel, the file gets stored here automatically[cite: 1]. Files are served from a public Vercel [Blob Store](#blob-store) CDN URL[cite: 1]. The `media` collection in Payload tracks the metadata (filename, alt text) while the actual binary file lives in Blob Storage[cite: 1].

---

### 1.4 The Payment Gateway

**Stripe** via `stripe`, `@stripe/stripe-js`, `@stripe/react-stripe-js`, and `@payloadcms/plugin-stripe`
Stripe handles all money movement[cite: 1]. Our specific integration uses **Stripe Payment Links** — not an embedded checkout form on our site[cite: 1]. When an admin creates an event with a price in the Payload dashboard, our code automatically creates a Stripe Product, a Stripe Price, and a hosted Stripe Payment Link behind the scenes[cite: 1]. The "Get Tickets" button on the site is simply a link to that Stripe-hosted page[cite: 1].

---

### 1.5 Transactional Email (Ticket Confirmations & Contact Forms)

**Resend** via `resend` and `@payloadcms/email-resend`
Resend is our email delivery service[cite: 1]. It has two roles: (1) Payload uses it internally to send system emails (admin password resets, etc.), and (2) our [webhook](#webhook) handler uses the Resend SDK directly to send the ticket confirmation email to customers after purchase[cite: 1]. The "from" address is `info@zerovisioncinema.com`[cite: 1].

**React Email** via `@react-email/components`
This is the library used to build the ticket email itself[cite: 1]. It lets us write the email template as a React component with inline styles, then Resend renders it to HTML before sending[cite: 1]. The email template lives at `emails/TicketEmail.tsx`[cite: 1]. Read more about it in the [React Email](#react-email) dictionary entry.

---

### 1.6 Newsletter / Mailing List

**MailerLite** via `@mailerlite/mailerlite-nodejs`
MailerLite is our newsletter platform[cite: 1]. When a user submits the newsletter signup form on the homepage, our API route calls MailerLite's API to add them to a specific subscriber group[cite: 1]. This is completely separate from Resend — Resend is for transactional emails (one-off confirmations), MailerLite is for broadcast emails (newsletters to all subscribers)[cite: 1].

---

### 1.7 Observability & Error Logging

**BetterStack / Logtail** via `@logtail/node`
This is our error monitoring and logging service[cite: 1]. Throughout the backend — especially in the Stripe webhook handler and event creation hooks — the code calls `logtail.error(...)` or `logtail.info(...)` to record what happened[cite: 1]. If a ticket confirmation email fails to send, or a webhook receives bad data, that error is captured in BetterStack's dashboard for the engineering team to review[cite: 1].

---

### 1.8 The UI Component System

**shadcn/ui + Radix UI + Tailwind CSS v4**
shadcn/ui is our design system — it provides the base components (buttons, cards, inputs, modals) that live in `components/ui/`[cite: 1]. These are built on top of Radix UI (accessible, unstyled primitives) and styled with Tailwind CSS utility classes[cite: 1]. Tailwind v4 is configured with CSS variables for our color palette (the dark stone/yellow-cream cinema aesthetic defined in `app/(frontend)/globals.css`)[cite: 1].

**Vercel Analytics & Speed Insights**
These are lightweight scripts added to every page that send performance and visitor data to the Vercel dashboard[cite: 1]. No configuration needed — they report automatically[cite: 1].

---

### 1.9 How These Components Talk to Each Other