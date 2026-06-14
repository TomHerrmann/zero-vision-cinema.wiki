# Zero Vision Cinema — Technical Onboarding Guide
### For Project Managers | June 2026

---

## SECTION 1: THE STACK & COMPONENT MAPPING

This application is a **single, unified codebase** — there is no "frontend app" and "backend app" living separately. Everything lives in one Next.js repository deployed on Vercel. Here is every major technology in use and what it does.

---

### 1.1 The Application Framework

**Next.js 15**
This is the engine the entire site runs on. Think of it as the building itself — everything else is a room inside it. Next.js handles routing (what URL shows what page), server-side rendering (building pages on the [[ZVC-Casual-Tech-Dictionary#client-vs-server|Server]] before sending them to a user's [[ZVC-Casual-Tech-Dictionary#client-vs-server|Browser/Client]]), and [[ZVC-Casual-Tech-Dictionary#api-endpoint|API Endpoints]] (the hidden backend routes that talk to Stripe, send emails, etc.).

**Payload CMS 3**
This is our Content Management System — the "admin brain" of the application. It provides the admin dashboard at `/admin` where content editors can create events, manage media, and view orders. Crucially, Payload is embedded *directly inside* our Next.js app — it's not a separate service. It manages and enforces our data [[ZVC-Casual-Tech-Dictionary#schema|schemas]] (what fields an Event has, what fields an Order has, etc.) and provides the database query layer. When our backend needs data internally without making a web request, it queries Payload's [[ZVC-Casual-Tech-Dictionary#local-api|Local API]].

---

### 1.2 The Database

**Vercel Postgres** via `@payloadcms/db-vercel-postgres`
This is our relational SQL [[ZVC-Casual-Tech-Dictionary#database|database]] — the single source of truth for all structured data (events, orders, users, locations, articles). It's hosted on Vercel's infrastructure, co-located with our app deployment. Payload CMS is the only thing that reads and writes to it; no code talks to the database directly, only through Payload's query layer (e.g., `payload.find(...)`, `payload.create(...)`).

---

### 1.3 File & Asset Storage

**Vercel Blob Storage** via `@payloadcms/storage-vercel-blob`
This is our cloud file storage, equivalent to Amazon S3. When an admin uploads an event poster image in the Payload admin panel, the file gets stored here automatically. Files are served from a public Vercel [[ZVC-Casual-Tech-Dictionary#blob-store|Blob Store]] CDN URL. The `media` collection in Payload tracks the metadata (filename, alt text) while the actual binary file lives in Blob Storage.

---

### 1.4 The Payment Gateway

**Stripe** via `stripe`, `@stripe/stripe-js`, `@stripe/react-stripe-js`, and `@payloadcms/plugin-stripe`
Stripe handles all money movement. Our specific integration uses **Stripe Payment Links** — not an embedded checkout form on our site. When an admin creates an event with a price in the Payload dashboard, our code automatically utilizes the Stripe [[ZVC-Casual-Tech-Dictionary#sdk|SDK]] behind the scenes to generate a Stripe Product, a Stripe Price, and a hosted Stripe Payment Link. The "Get Tickets" button on the site is simply a link to that Stripe-hosted page.

---

### 1.5 Transactional Email (Ticket Confirmations & Contact Forms)

**Resend** via `resend` and `@payloadcms/email-resend`
Resend is our email delivery service. It has two roles: (1) Payload uses it internally to send system emails (admin password resets, etc.), and (2) our [[ZVC-Casual-Tech-Dictionary#webhook|webhook]] handler uses the Resend [[ZVC-Casual-Tech-Dictionary#sdk|SDK]] directly to send the ticket confirmation email to customers after purchase. The "from" address is `info@zerovisioncinema.com`.

**React Email** via `@react-email/components`
This is the library used to build the ticket email itself. It lets us write the email template as a React component with inline styles, then Resend renders it to HTML before sending. The email template lives at `emails/TicketEmail.tsx`. Read more about it in the [[ZVC-Casual-Tech-Dictionary#react-email|React Email dictionary entry]].

---

### 1.6 Newsletter / Mailing List

**MailerLite** via `@mailerlite/mailerlite-nodejs`
MailerLite is our newsletter platform. When a user submits the newsletter signup form on the homepage, our API route fires an [[ZVC-Casual-Tech-Dictionary#http-requests|HTTP POST Request]] calling MailerLite's API to add them to a specific subscriber group. This is completely separate from Resend — Resend is for transactional emails (one-off confirmations), MailerLite is for broadcast emails (newsletters to all subscribers).

---

### 1.7 Observability & Error Logging

**BetterStack / Logtail** via `@logtail/node`
This is our error monitoring and logging service. Throughout the backend — especially in the Stripe webhook handler and event creation hooks — the code calls `logtail.error(...)` or `logtail.info(...)` to record what happened. If a ticket confirmation email fails to send, or a webhook receives bad data, that error is captured in BetterStack's dashboard for the engineering team to review.

---

### 1.8 The UI Component System

**shadcn/ui + Radix UI + Tailwind CSS v4**
shadcn/ui is our design system — it provides the base components (buttons, cards, inputs, modals) that live in `components/ui/`. These are built on top of Radix UI (accessible, unstyled primitives) and styled with Tailwind CSS utility classes. Tailwind v4 is configured with CSS variables for our color palette (the dark stone/yellow-cream cinema aesthetic defined in `app/(frontend)/globals.css`).

**Vercel Analytics & Speed Insights**
These are lightweight scripts added to every page that send performance and visitor data to the Vercel dashboard. No configuration needed — they report automatically.

---

### 1.9 How These Components Talk to Each Other

**1. Main Client Traffic**
`USER BROWSER` ──► (Visits Site) ──► `NEXT.JS APP (Vercel)`

**2. Content & Data Fetching (The Core)**
`NEXT.JS APP` ──► `PAYLOAD CMS (Admin Panel Layer)`
* `PAYLOAD CMS` ──► (Queries text, titles, orders) ──► `VERCEL POSTGRES DATABASE`
* `PAYLOAD CMS` ──► (Fetches movie poster images) ──► `VERCEL BLOB STORAGE`

**3. The Ticket Transaction Loop ($10 Ticket Flow)**
* `USER` ──► (Clicks "Get Tickets" Button) ──► `STRIPE PAYMENT LINKS (Hosted Off-Site)`
* `STRIPE` ──► (Processes $10 Charge Successfully) ──► (Triggers Asynchronous Event)
* `STRIPE SERVER` ──► (Sends [[ZVC-Casual-Tech-Dictionary#http-requests|HTTP POST Webhook]]) ──► `/api/stripe/webhook (Our Next.js Server)`

**4. The Post-Payment Webhook Cascade**
Once the `/api/stripe/webhook` endpoint validates the secure signature, it handles three things simultaneously:
* **Updates Inventory:** Pings `PAYLOAD CMS` ──► Increments `ticketsSold` on the `Events` database collection (e.g., *28 Days Later*, *Pulse*).
* **Writes Order History:** Pings `PAYLOAD CMS` ──► Generates a brand new record inside the `Orders` database table.
* **Dispatches Receipt:** Invokes `RESEND EMAIL API` ──► Compiles the `TicketEmail.tsx` file layout ──► Drives the email directly into the customer's inbox.

**5. Secondary Automated API Pipelines**
* **Newsletter Signups:** Homepage Form Submit ──► `/api/subscribe` Route ──► `MAILERLITE API` (Adds user to subscriber group).
* **Contact Forms:** Customer Form Submit ──► `/api/contact` Route ──► `RESEND API` (Forwards message to info box).
* **Event Creation Hooks:** Admin Saves New Event in `/admin` ──► `PAYLOAD CMS` Life Cycle Hook ──► `STRIPE API` (Instantly generates corresponding Stripe Product, Price ID, and custom Payment Link string).

---

## SECTION 2: END-TO-END TICKET PURCHASE LIFECYCLE

Here is the precise, step-by-step flow of what happens from event display through email delivery.

---

### Step 1: Admin Creates an Event — Stripe Integration Fires

**File:** `collections/Events.ts`

When an admin saves a new paid event (for example, a screening of *Wet Hot American Summer*) in the Payload dashboard (`/admin`), a `beforeChange` [[ZVC-Casual-Tech-Dictionary#lifecycle-hooks|lifecycle hook]] fires. This hook:

1. Fetches the event's image URL from Vercel Blob Storage.
2. Fetches the associated `Location` document from Postgres.
3. **Calls Stripe's API** to create a new `Product` (with the event name, description, and image), a new `Price` (the standard ticket price of $10, which passes to Stripe as 1000 cents), and a `Payment Link` (the hosted checkout URL, with adjustable quantity up to the ticket limit).
4. Saves the auto-generated `paymentLink` URL, `productId`, and `priceId` back onto the Event record in Postgres.

From this point on, the event record in Postgres contains a `paymentLink` field pointing to Stripe's hosted checkout page.

---

### Step 2: User Views Events on the Frontend

**Files:** `app/(frontend)/page.tsx`, `utils/getEvents.ts`, `components/events-section/events-section.tsx`, `components/event-card/event-card.tsx`

1. The homepage (`/`) or events page (`/events`) loads as a Next.js Server Component.
2. It calls `getUpcomingEvents()` in `utils/getEvents.ts`, which queries Payload for all `published` events with a datetime in the future.
3. The results are passed to `EventsSection` → `EventCard`, which renders each event's poster, date, location, and price.
4. If an event has a `paymentLink` and a `price > 0`, a **"Get Tickets"** button appears, linking directly to the Stripe-hosted payment page.
5. Pages revalidate every 5 minutes (`export const revalidate = 300`), so content updates in the CMS appear on the live site within 5 minutes.

> **Note:** There is also a hardcoded "static event" injected in `utils/getEvents.ts` for the ZVC 1 Year Anniversary Show. This is a temporary workaround — a manually defined event object with a hardcoded Eventbrite link. It does not go through our normal Stripe flow.

---

### Step 3: User Checks Out on Stripe's Hosted Page

The user clicks "Get Tickets" and is taken to Stripe's hosted payment link. **This is entirely on Stripe's servers** — our code is not involved at this step. The user enters their name, email, and payment info, and selects their quantity (1–5 tickets). Stripe processes the payment ($10 per ticket).

---

### Step 4: Stripe Sends a Webhook to Our Server

**File:** `app/api/stripe/webhook/route.tsx`

After a successful payment, Stripe sends an [[ZVC-Casual-Tech-Dictionary#http-requests|HTTP POST Request]] to our [[ZVC-Casual-Tech-Dictionary#webhook|webhook]] endpoint at `/api/stripe/webhook`. This is our asynchronous confirmation mechanism — Stripe is calling us to say "the payment went through."

The handler:
1. **Verifies** the request actually came from Stripe by checking a cryptographic signature (`stripe-signature` header + `STRIPE_WEBHOOK_SECRET` [[ZVC-Casual-Tech-Dictionary#environment-variables|Environment Variable]]). This prevents anyone else from faking a payment.
2. **Checks for duplicate** — if an order with this `checkoutSessionId` already exists in Postgres, it bails out immediately.
3. Looks up `customer` information from the session data or creates a new Stripe Customer record.
4. Retrieves line items and the `paymentIntent` to get the `receiptUrl`.

---

### Step 5: Database Is Updated

**File:** `app/api/stripe/webhook/route.tsx`

Still inside the webhook handler:

1. Looks up the Payload `events` collection by matching `productId` from the Stripe line item.
2. **Increments `ticketsSold`** on the Event record by the quantity purchased (`payload.update`). This updates our ticket sales [[ZVC-Casual-Tech-Dictionary#state|state]] so we can accurately track when an upcoming screening of *28 Days Later* or *Friday the 13th* is officially sold out.
3. **Creates a new `Order` record** in Postgres via `payload.create`, capturing: `checkoutSessionId`, `customerId`, `amountPaid`, `transactionDate`, `receiptUrl`, `quantity`, `price` ($10), and a relationship pointer to the event.

---

### Step 6: Ticket Confirmation Email Is Sent

**Files:** `app/api/stripe/webhook/route.tsx`, `emails/TicketEmail.tsx`

Immediately after the Order is written to the database:

1. The webhook handler retrieves the customer's email address from the Stripe session data.
2. It fetches the event's image from the `media` collection in Payload to get the filename.
3. It calls `resend.emails.send(...)` with the `TicketEmail` React component as the `react` prop.
4. Resend renders the component to HTML and delivers the email to the customer.

The email includes: event name, event poster image, date/time, location, quantity purchased, total paid, and links to Instagram, Partiful, Discord, and the mailing list.

> **Current known issue:** The image URL in the email is constructed as `` `${process.env.VERCEL_BLOB_URL}${eventImage.filename}` ``. If `VERCEL_BLOB_URL` is missing or the filename construction is wrong, the image will be broken in the email. The event poster image is served directly from Vercel Blob Storage.

---

### Step 7: Media Assets Referenced

All event images are uploaded via the Payload admin into the `media` collection (`collections/Media.ts`), which automatically stores them in **Vercel Blob Storage**. The Payload record stores the filename; the actual file is at `https://<blob-storage-domain>.public.blob.vercel-storage.com/<filename>`. There are no QR codes or scannable digital tickets — the email itself (or a screenshot of it) is presented at the door.

---

## SECTION 3: PRE-PROJECT SCOPING CODE CHECK

---

### Initiative A: Branding Update

| Asset Type | File Path | What Lives There |
|---|---|---|
| Global CSS variables (colors, fonts, spacing) | `app/(frontend)/globals.css` | All color tokens (the dark stone/yellow palette), font declarations, base resets, dark mode config |
| Tailwind configuration | `tailwind.config.ts` | Color palette mapped to CSS variables, border radius tokens, animation keyframes |
| Root layout wrapper (nav + footer on every page) | `app/(frontend)/layout.tsx` | Font loading, metadata, wraps every page in Nav + Footer + ThemeProvider |
| Navigation bar | `components/nav/nav.tsx`, `components/nav/mobile-nav.tsx` | Desktop and mobile nav components |
| Footer | `components/footer/footer.tsx` | Footer component |
| Reusable UI components (buttons, cards, inputs) | `components/ui/` | All base design system components — Button, Card, Input, Select, etc. |
| Site-wide constants (site URL, email, social links) | `app/contsants/constants.ts` | All hardcoded strings: brand name, URLs, addresses, email addresses |
| Email template (ticket confirmation) | `emails/TicketEmail.tsx` | The full HTML email layout with inline styles at the bottom of the file |
| Email header image | Hardcoded in `emails/TicketEmail.tsx` line 167 | Served directly from Vercel Blob Storage URL |
| Custom fonts | `app/fonts/` | Local `.woff2` font files (Acid TM, Bootzy, Bootzy Condensed) |

**Scope note:** A color/font rebrand would touch `globals.css` (CSS variables) and `tailwind.config.ts`. Logo/header changes in email would touch `TicketEmail.tsx`. Navigation changes are isolated to `components/nav/`.

---

### Initiative B: Dynamic Redirect Links

| Asset Type | File Path | What Lives There |
|---|---|---|
| Current "links page" (linktree-style) | `app/(frontend)/links/page.tsx` | Statically defined social links + dynamically fetched event payment links, all rendered as a list of buttons |
| Middleware (auth for attendee API only) | `middleware.ts` | Currently only intercepts `/api/attendees/:eventid*` — this is where catch-all redirect logic would be added |
| Events data schema | `collections/Events.ts` | The `paymentLink` field on an event is the redirect destination |
| Locations schema | `collections/Locations.ts` | Has a `url` field for venue websites |
| Articles schema | `collections/Articles.ts` | Has a `slug` field used for `/reviews/[movie-slug]` and `/editorials/[title-slug]` routes |
| Existing dynamic article routes | `app/(frontend)/reviews/[movie-slug]/page.tsx`, `app/(frontend)/editorials/[title-slug]/page.tsx` | Pattern to follow for slug-based dynamic routing |

**Scope note:** If the goal is vanity URL redirects (e.g., `/tickets/event-name` → Stripe payment link), an engineer would add a new dynamic route segment like `app/(frontend)/[slug]/page.tsx` with a `redirect()` call, or add matching logic to `middleware.ts`. If a new CMS field is needed (e.g., a custom short URL on an Event), that field would be added to `collections/Events.ts`.

---

### Initiative C: Embedded Payments

| Asset Type | File Path | What Lives There |
|---|---|---|
| Current checkout entry point | `components/event-card/event-card.tsx` lines 155–168 | The "Get Tickets" button — currently a plain link pointing to the Stripe-hosted `paymentLink` URL |
| Stripe client-side utilities | `utils/stripeUtils.ts` | `getStripe()` (loads Stripe.js), and currency formatting helpers — already written but currently unused by the checkout flow |
| Stripe server-side client | `lib/stripe.ts` | Instantiates the Stripe Node SDK with the secret key |
| Webhook handler (receives post-payment confirmation) | `app/api/stripe/webhook/route.tsx` | The entire post-payment lifecycle — this would not change for embedded payments |
| Stripe plugin config | `payload.config.ts` line 66 | The `@payloadcms/plugin-stripe` registration |
| Event collection (stores Stripe IDs) | `collections/Events.ts` | `productId`, `priceId` fields are already stored on every event |

**Scope note:** The current architecture uses Stripe Payment Links (users leave our site). To embed checkout (users stay on our site using Stripe Elements or Payment Element), an engineer would: (1) Add an [[ZVC-Casual-Tech-Dictionary#api-endpoint|API Endpoint]] to create a Stripe Checkout Session server-side, (2) build a checkout form component using `@stripe/react-stripe-js` (already in `package.json`), (3) modify the "Get Tickets" button in `event-card.tsx` to open the form instead of navigating away. The webhook at `app/api/stripe/webhook/route.tsx` would remain unchanged — it already handles `checkout.session.completed` which Stripe fires for both Payment Links and Checkout Sessions.

---

### Initiative D: Ticket Image Bug

| Asset Type | File Path | What Lines |
|---|---|---|
| Ticket email template (where image renders) | `emails/TicketEmail.tsx` | Lines 272–283: the `<img>` tag that displays the event poster inside the email |
| Webhook — where image URL is constructed | `app/api/stripe/webhook/route.tsx` | Lines 225–245: fetches the media record, then builds the URL as `` `${process.env.VERCEL_BLOB_URL}${eventImage.filename}` `` |
| Media collection (stores filenames + metadata) | `collections/Media.ts` | Payload collection schema for uploaded files |
| Vercel Blob Storage config (where files actually live) | `payload.config.ts` line 61 | The `vercelBlobStorage` plugin registration |
| Email header image (hardcoded Blob URL — works) | `emails/TicketEmail.tsx` line 167 | Separate static banner image already using a full Blob URL that works |
| Event image in frontend (works correctly — for comparison) | `components/event-card/event-card.tsx` line 48 | Uses `image.url` directly from the Payload media object |

**Root cause of the bug:** The webhook retrieves the media document and then constructs the image URL manually using `process.env.VERCEL_BLOB_URL` + `eventImage.filename`. However, the Payload media object already has a fully-formed `url` property (as seen in `components/event-card/event-card.tsx` line 48 where `image.url` is used directly and works fine on the website). The engineer fix is to change `webhook/route.tsx` line 245 from `` `${process.env.VERCEL_BLOB_URL}${eventImage.filename}` `` to `eventImage.url` — a one-line change. An engineer should also verify the `VERCEL_BLOB_URL` [[ZVC-Casual-Tech-Dictionary#environment-variables|Environment Variable]] is correctly set in Vercel's project settings as a secondary check.

---

## Quick Reference: Key File Index

| What you're looking for | File |
|---|---|
| All technology configuration | `payload.config.ts` |
| Events data model + Stripe auto-creation logic | `collections/Events.ts` |
| Orders data model | `collections/Orders.ts` |
| Stripe webhook (the post-payment engine) | `app/api/stripe/webhook/route.tsx` |
| Ticket email template | `emails/TicketEmail.tsx` |
| Event data fetching (homepage + events page) | `utils/getEvents.ts` |
| Event card UI component | `components/event-card/event-card.tsx` |
| Global colors + typography | `app/(frontend)/globals.css` |
| Newsletter signup API | `app/api/subscribe/route.ts` |
| Contact form API | `app/api/contact/route.ts` |
| Site-wide text constants | `app/contsants/constants.ts` |
| Links/linktree page | `app/(frontend)/links/page.tsx` |
| Route middleware | `middleware.ts` |