# Faris Mounir

**Software Engineer** · Laravel, NestJS, React / Next.js, Flutter · Cairo, Egypt

I build SaaS products end to end: data model, API, web and mobile apps, billing, tests and deployment. Most of the code is in private repositories, so this page explains what each product does, what I built in it, and the hard parts. I'm happy to walk through any of it on a call.

## Selected work

### [Online MS](https://online-ms.io/en): safety and compliance platform
Multi-tenant SaaS that companies use to run their ISO and safety management: forms, documents, audits, actions and live compliance status. Built with the team at Smoothware.

**Live:** [website](https://online-ms.io/en) · [App Store](https://apps.apple.com/app/online-ms/id6835533452) · [Google Play](https://play.google.com/store/apps/details?id=io.onlinems.app)

- I built the mobile app for iOS and Android, from the first commit to both stores
- Work done without internet is queued on the phone in SQLite and sent in order later. Each change carries an idempotency key, so a retry never creates a duplicate
- When someone changed the same record on the web in the meantime, the app shows the conflict and the user decides
- Push notifications, two-factor login, fingerprint and Face ID unlock, and QR scanning

`Laravel` `React` `Inertia` `React Native` `Expo` `MySQL` `Redis`

### [Dialupy](https://dialupy.com): AI agents that make sales calls
An AI voice agent calls a list of leads, holds the conversation, books the meeting and writes the result to the CRM. Built with the team at Smoothware.

- I built large parts of it: the customer portal, outbound calling, and the Asterisk layer that connects phone lines to a real-time voice model
- Every customer's leads, calls and do-not-call list are isolated from the others
- Call flows, transcripts, call scoring and a prepaid wallet

`Laravel` `PostgreSQL` `Asterisk` `Real-time voice AI`

### [Smoothfunnels](https://smoothfunnels.ai): AI landing pages for agencies
Reads a company's website, writes landing pages in its own voice and look, and publishes them to WordPress. Built with the team at Smoothware.

- I work on the engine that generates and renders the pages, the scanner that reads a site's design, and the WordPress plugin
- Generated facts are checked against the source website before a page goes live

`Laravel` `React` `Inertia` `MariaDB` `Redis` `LLM APIs` `Stripe`

### [Itafa2na](https://itafa2na.tech): a home-finishing marketplace for Egypt
Connects homeowners, craftsmen and material merchants. I designed, built and run it alone: Flutter app, NestJS API, Next.js website in six languages, and admin.

**Live:** [website](https://itafa2na.tech/en) · [Google Play](https://play.google.com/store/apps/details?id=tech.itafa2na.app) (500+ downloads)

- Load-tested the live API, then found and fixed two race conditions: a coupon limited to 2 uses could be claimed 6 times by simultaneous requests, and a daily limit could be exceeded the same way
- Merchant offers reach the craftsman's screen in about 100 ms over WebSockets
- Notifications run through a PostgreSQL queue (`FOR UPDATE SKIP LOCKED`) with retries, so a failed push is not lost
- Database constraints stop one bank transfer from being credited twice, even when two requests arrive together
- An automated audit makes 54 attempts to read another user's data across a full deal
- The material calculator exists in TypeScript and Dart; one shared set of golden test cases keeps them in agreement

`Flutter` `NestJS` `Prisma` `PostgreSQL` `PostGIS` `Next.js`

### Website platform
One Laravel application that serves many customer websites, each on its own domain. I am its main developer at Smoothware.

- Tenant isolation by host, and a custom domain set up from the panel with one button
- Paid modules with Stripe: proration, 3-D Secure, promotion codes and failed-payment handling

`Laravel` `Filament` `Livewire` `MySQL` `Stripe`

### Also built
- **Café and gaming lounge system** (co-developed): the branch server works fully offline and syncs to the cloud through a transactional outbox
- **Chatbot platform:** one back end serves many websites, and each bot answers only from its own client's content

## Public code

- [restaurant_menus_qr](https://github.com/Faris-Elmasry/restaurant_menus_qr): bilingual digital menus and QR ordering for restaurants (NestJS, Next.js, Prisma, Stripe)
- [elmasry-tech](https://github.com/Faris-Elmasry/elmasry-tech): a bilingual studio website with its own admin (Next.js, Prisma)

## Stack

| | |
|---|---|
| **Backend** | PHP / Laravel, TypeScript / NestJS, REST APIs, WebSockets |
| **Frontend** | React, Next.js, Inertia, Livewire, Tailwind CSS |
| **Mobile** | Flutter, React Native (Expo) |
| **Data** | PostgreSQL, PostGIS, pgvector, MySQL, SQLite, Redis |
| **Delivery** | Docker, GitHub Actions, Linux |

## Contact

[LinkedIn](https://www.linkedin.com/in/faris-mounir-8b9084222)
