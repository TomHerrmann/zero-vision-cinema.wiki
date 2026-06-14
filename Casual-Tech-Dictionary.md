# The ZVC Casual Tech Dictionary
### *A Friendly Guide to Software Jargon for New PMs*

Hey! Welcome to the technical side of the curtain. As a PM, you don't need to write code, but you do need to talk to engineers without feeling like you're using Google Translate. 

Think of this dictionary as your cheat sheet. We’ve broken down our exact stack into plain, friendly English using real ZVC scenarios. Keep this open in a side window whenever you are reviewing project requirements!

---

## 1. THE ARCHITECTURE (The Physical Setup)

### <a name="single-codebase"></a>The Single Codebase
* **The Textbook Definition:** A monolithic or unified application architecture where frontend, backend, and CMS are co-located in a single repository.
* **The ZVC Breakdown:** Imagine if our movie theater, the ticket box office, the manager's back office, and the projector room were all inside one single building instead of scattered across town. That's our Next.js codebase. Everything lives under one roof, which makes it super easy for us to deploy and update.

### <a name="client-vs-server"></a>Client vs. Server
* **The Textbook Definition:** A distributed application structure that partitions tasks or workloads between service providers (servers) and service requesters (clients).
* **The ZVC Breakdown:** Think of the **Client** as a moviegoer sitting in our theater seats, looking at the screen. Their web browser (Chrome or Safari on their phone) is the Client. The **Server** is the hidden projection room and concession stand staff in the back. When the moviegoer wants popcorn, they make a request. The Server cooks the popcorn in the back room and hands it out. The Client displays things to the user; the Server handles the heavy processing logic in the background.

### <a name="payload-cms"></a>Payload CMS
* **The Textbook Definition:** A headless, code-first Content Management System used to model data and provide an administrative control panel.
* **The ZVC Breakdown:** This is the administrative backend dashboard (located at `/admin`) where you or the marketing team log in to set up a screening. Instead of editing code to announce a screening of *Wet Hot American Summer*, you just type *"Wet Hot American Summer"* into a text box, type `10.00` in the price box, upload the poster, and hit save. Payload handles all the heavy lifting of saving that data.

### <a name="database"></a>Database (Vercel Postgres)
* **The Textbook Definition:** A relational database management system using structured query language (SQL).
* **The ZVC Breakdown:** Think of this as a massive, ultra-secure, lightning-fast Excel spreadsheet that *only* holds raw text and numbers. For ZVC, this spreadsheet has tabs for `Events`, `Orders`, and `Locations`. When a row is added to the `Orders` tab after someone buys a ticket to *Friday the 13th*, it looks like: `Order #9021 | Movie: Friday the 13th | Quantity: 2 | Total: $20.00`. It is the single source of absolute truth for our business data.

### <a name="blob-store"></a>Blob Store (Vercel Blob Storage)
* **The Textbook Definition:** Cloud-based object storage for unstructured binary large objects (BLOBs) like images and media files.
* **The ZVC Breakdown:** Because our database spreadsheet (above) is only good at saving text and numbers, it physically cannot hold a high-resolution poster image for *The Toxic Avenger*. Instead, we drop that `.png` file into our **Blob Store** (which is basically a giant digital storage locker in the cloud). The Blob Store gives us a web link for that image (like `https://blob.zvc.com/toxic-avenger.png`), and we drop that *text link* back into our database.

---

## 2. THE PIPELINES (How Things Move)

### <a name="http-requests"></a>HTTP Requests (GET vs. POST)
* **The Textbook Definition:** Hypertext Transfer Protocol methods used to facilitate communication between a client and a server.
* **The ZVC Breakdown:** HTTP is just the protocol or language computers use to pass notes to each other over the internet. There are two primary types of notes you need to care about as a PM:
    * **GET Requests:** This is a computer asking to *receive* information. When a user opens their browser to check what is playing at ZVC, their browser sends a `GET` request to our server saying, *"Please give me the upcoming movie list."*
    * **POST Requests:** This is a computer trying to *send or save* new data. When a user fills out our newsletter box and clicks submit, the site sends a `POST` request to MailerLite saying, *"Hey, take this brand new email address and add it to your database row."*

### <a name="api-endpoint"></a>API Endpoint
* **The Textbook Definition:** A designated URL path on a server that allows different software applications to interact and exchange data.
* **The ZVC Breakdown:** Think of an API route like the drive-thru window at a fast-food joint. You pull up to a specific window (the URL path, like `/api/subscribe`), hand over some data (a user's email address), and the kitchen worker hands you back a success confirmation. Our app has hidden windows for subscribing to newsletters, handling contact forms, and capturing payments.

### <a name="local-api"></a>Local API
* **The Textbook Definition:** Executing programming operations directly within the server's local environment bypassing network layers.
* **The ZVC Breakdown:** Imagine you're a cook inside the ZVC concession stand kitchen, and you need a bag of popcorn kernels from the pantry right next to you. You don't pick up your phone, dial the theater's public phone number, and ask the front office to deliver it. You just turn around and grab it yourself. That's the **Local API**. When our backend code inside Next.js needs to look up data from Payload CMS, it doesn't send a slow web request out into the internet; it queries it directly inside the machine code instantly.

### <a name="webhook"></a>Webhook
* **The Textbook Definition:** An HTTP POST callback that triggers an asynchronous event-driven action between servers.
* **The ZVC Breakdown:** Imagine you go to the ZVC snack counter, order popcorn, but they are currently popping a fresh batch. Instead of making you stand at the counter asking *"Is it done yet? How about now?"* every five seconds, they hand you a little plastic buzzer. You go sit down, and the moment the popcorn is ready, the buzzer flashes. **A webhook is that buzzer.** When a customer buys a ticket to *I Saw The TV Glow*, they are doing it on Stripe’s servers, not ours. Our website sits back and waits. The exact millisecond Stripe processes the $10 charge, its server "buzzes" our website's webhook API route to say: *"Hey, the money for I Saw The TV Glow cleared! Go ahead and update the ticket count!"*

### <a name="sdk"></a>SDK (Software Development Kit)
* **The Textbook Definition:** A collection of software development tools, libraries, and documentation enclosed in one installable package.
* **The ZVC Breakdown:** Imagine you buy a piece of IKEA furniture to put in the ZVC lobby. IKEA doesn't just mail you raw planks of wood and expect you to melt your own metal screws. They give you a box containing pre-cut pieces, custom screws, a hex wrench, and an instruction booklet. **An SDK is that box.** Stripe and Resend don't make us write raw, complex networking code to talk to their networks. They hand us a pre-packaged toolkit (the Stripe SDK) that lets our engineers write one simple line of code to safely interact with their system.

### <a name="schema"></a>Schema
* **The Textbook Definition:** The configuration blueprint of a database structure or content model.
* **The ZVC Breakdown:** A schema is just a strict rulebook for what a piece of data is allowed to look like. For example, our `Events` schema states: An event *must* have a title (text), *must* have a date (timestamp), and *must* have a ticket price (number). If an admin tries to save a screening of *Akira* without choosing a calendar date, the schema blocks it and says: *"Nope, you broke the rules, try again."*

### <a name="environment-variables"></a>Environment Variables (`process.env`)
* **The Textbook Definition:** Dynamic-named values stored on a server that can affect the way running processes will behave on a computer.
* **The ZVC Breakdown:** Think of environment variables like a master lockbox kept in the manager's office back room. Inside this lockbox, we put top-secret keys—like our `STRIPE_WEBHOOK_SECRET` passwords or private email server connections. We never type these secret passwords directly into our code files (because if we push our code to GitHub, anyone could see our master keys). Instead, the code says, *"Go check the manager's secret lockbox (`process.env`) to read the password string right as the system boots up."*

---

## 3. THE FRONTEND & VISUALS (What People See)

### <a name="state"></a>State
* **The Textbook Definition:** An observable condition or data property of a user interface component at a specific point in time.
* **The ZVC Breakdown:** "State" is just a developer word for *"what does the screen look like at this exact split-second?"* Think of it like a row of seats in our pop-up theater for *The Shining*:
    * **State 1 (Available):** The seat is empty. On screen, it looks like an outline of a chair.
    * **State 2 (Selected):** You click it. The screen updates instantly to show the chair highlighted in yellow.
    * **State 3 (Sold Out):** Someone else bought it. The chair turns solid gray and becomes unclickable.
    As a PM, you always have to ask: *"What is the state of the screen if the user's card gets declined?"* or *"What is the state of the button if the movie is sold out?"*

### <a name="lifecycle-hooks"></a>Lifecycle Hooks
* **The Textbook Definition:** Automated code triggers executed immediately before or after specific operations (like database insertions).
* **The ZVC Breakdown:** Think of this as a checklist our app runs automatically when something happens. For instance, we have a `beforeChange` hook on our `Events` collection. The second an admin clicks "Save" on a new event for *Pulse*, the hook wakes up behind the scenes and says: *"Hold on, before you officially save this, let me run to Stripe's API real quick, set up a $10 ticket price link for Pulse, bring it back, and attach it to this file."*

### <a name="react-email"></a>React Email
* **The Textbook Definition:** A framework for modeling HTML email templates using reusable React components.
* **The ZVC Breakdown:** Building emails that look pretty in Gmail, Outlook, and Apple Mail is notoriously difficult because email apps use incredibly old layout rules. React Email is like a translation tool. It lets our engineers build a beautiful, modern ticket confirmation layout (complete with the *Eternal Sunshine* poster, event details, and social links), and then it automatically translates it into the old-school code that email providers can actually read without breaking.