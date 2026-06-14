# 🛠️ Project Briefs

Welcome to your active project catalog! This directory contains high-level operational briefs for the four core initiatives you will manage for Zero Vision Cinema. 

Your objective for each project below is to take these business parameters, convert them into functional requirements, build the project tickets, and guide us (the engineering team) through execution.

---

## 🎨 PROJECT 1: Visual Identity Rollout (Branding Update)

### The Business Problem
Our current website is using a temporary layout that doesn't capture the raw, community-driven spirit of Zero Vision Cinema. We commissioned an official style guide from *Thank You Kindly Studio*, and the assets are 100% complete[cite: 2]. We need to strip out our old styling code and fully implement the final system across our entire application to establish a professional, cohesive digital presence[cite: 2].

### The Brand Requirements
*   **The Palette:** You must ensure the developers implement our verified HEX tokens: `Blackout` (`#1F1F1F`) for dark backgrounds, `Glow` (`#FFFDF6`) for light elements, and accent hits of `Retro Blue` (`#9EB7CC`), `Blue Light` (`#4A8CC6`), and `Cult Classic` red (`#7F0028`)[cite: 2].
*   **Typography:** Headlines must use the custom distressed typeface **Bootzy Condensed TM** (with `Arial Bold` configured as the fallback font)[cite: 2]. Body text must be set to **Crimson Text** (with `Times New Roman` as the fallback)[cite: 2].
*   **Scope Boundaries:** This project is strictly visual layout implementation. You do not need to alter any database structure or administrative dashboards. It is complete when the public frontend and global layouts reflect the style presentation document[cite: 2].

### PM Assignment: Requirements to Map
*   Draft a tracking ticket to update global CSS variables inside `app/(frontend)/globals.css` and font mapping in `tailwind.config.ts`.
*   Ensure engineers replace all instances of the old temporary header/footer logo files with the final approved eye graphic variants[cite: 2].

---

## 🔗 PROJECT 2: Dynamic Links (Payload CMS Collection)

### The Business Problem
Right now, our standard `/links` landing page displays a hardcoded list of upcoming movies and our primary social profiles. Whenever we want to run a one-off promotional path—like a dynamic short link to a director interview or a partner venue—we have to write a code update and redeploy the site. We need a way for non-technical team members to dynamically generate and organize vanity links straight from the Payload dashboard.

### The Content Requirements
You need to design a brand-new database structure (a Payload collection) named `Dynamic Links`. In your documentation, specify that an administrator adding a link via `/admin` must be able to fill out the following structural rules:
1.  **Text Field:** The display title of the link button.
2.  **HREF Field:** The target URL destination.
3.  **Expiration Date/Time Picker:** The exact date/time the link should automatically stop displaying on the frontend.
4.  **Priority Level Selector:** A dropdown menu containing **Low**, **Medium**, and **High** priority settings. This field must default automatically to **Medium**.

### Layout Behavior Rules
*   **Placement Matrix:** On the live `/links` domain page, the list layout must follow a strict vertical order: (1) Upcoming Event Film Cards (e.g., *$10 tickets for Bound or Bloody Axe Wound*), (2) Active **Dynamic Links** sorted automatically by priority level, and (3) Permanent Social Links.
*   **Lifespan:** The moment the current server clock passes the user's defined expiration timestamp, the link must automatically drop off the screen without manual intervention.

---

## 💳 PROJECT 3: Dedicated Checkout Engine (Embedded Payments)

### The Business Problem
We currently lose out on customer conversions because the "Get Tickets" button redirects users entirely off-site to a generic Stripe-hosted checkout page. We want a completely custom, mobile-friendly, on-domain buying process that keeps fans locked into the ZVC brand environment.

### The Feature Requirements
Instead of utilizing a pop-up modal, you will scope a dedicated, highly shareable mobile-first URL route structure (e.g., `/checkout/[event-slug]`). 
*   **The Content Layout:** This layout must act as a rich summary experience for the film. It must render high-fidelity details about the movie title (e.g., a screening card for *28 Days Later* or *Pan's Labyrinth*), the precise time, and venue location details.
*   **The Transaction Layer:** The page must render the **Stripe Payment Element UI** natively inline on our layout, securely collecting the flat $10 payment token. 
*   **PM Tracking Edge Case:** You must specify and track how the screen handles state changes, including loading animations while processing the card and inline error text fields if a transaction fails.

---

## 🐛 PROJECT 4: Email Client Media Drop (Ticket Image Bug)

### The Business Problem
When users buy a $10 ticket, our system automatically dispatches a beautiful HTML receipt via Resend. However, we have a critical visual bug: the event poster image displays perfectly fine on the web app and some mail clients (like desktop Gmail or Outlook), but renders as a broken image icon on other platforms, specifically the native Apple iOS Mail app.

### The Technical Profile
*   **The Core Analysis:** Our technical analysis reveals that this isn't an issue with all pictures. Certain asset uploads are failing to map correctly because our webhook handler (`app/api/stripe/webhook/route.tsx`) manually tries to build an image path string using a Vercel environment variable and a raw file name. 
*   **The Clue:** The main website frontend displays these images flawlessly on all devices because it pulls the pre-compiled, absolute URL object directly from the Payload media database storage wrapper.

### PM Assignment: Definition of Done
Your task is to track this triage ticket through to completion. This project cannot be marked "Done" just because code is changed. You must oversee a live integration test:
1.  Coordinate with engineering to trigger a $0 system simulation purchase for a test event (e.g., *Friday the 13th*).
2.  Physically verify the confirmation receipt across an array of real mobile devices, explicitly confirming that the poster graphic renders flawlessly on the native iOS Mail app.