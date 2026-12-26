# Faris Elmasry

**Full-Stack Engineer** · Laravel, NestJS, React / Next.js, Flutter · Cairo, Egypt

I build business software end to end: data model, API, web and mobile apps, tests and deployment. Most of my work is in private repositories, so this page explains what I built, the hard parts, and what I measured. I'm happy to walk through any of it on a call.

## Selected work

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

### Café and gaming lounge system
Point of sale, timed rooms, stock and shifts. Co-developed.

- The branch server works fully offline and syncs to the cloud through a transactional outbox
- Money is stored in integer piastres; room pricing is checked against an independent calculation over 10,000 random sessions
- Cut the monthly report from 1,005 ms to 74 ms on one CPU core with a year of data, by storing daily summaries that rebuild themselves when a day changes

`NestJS` `SQLite` `Drizzle` `PostgreSQL` `React`

### Gym management system
Memberships, attendance, personal-training payouts, cash shifts and a member app.

- Tested on a year of simulated data (2,000 members, 113,000 check-ins): one check-in takes 13 ms
- Cut the member retention page from 305 ms to 52 ms
- Records every change automatically, with before and after values for sensitive ones

`NestJS` `Prisma` `PostgreSQL` `React` `Turborepo`

### Customer-service chatbot platform
Multi-tenant: one back end serves many client websites, and each bot answers only from its own client's content.

- Client-defined webhook tools are protected against server-side request forgery: HTTPS only, private address ranges blocked, redirects refused, checked again on every call
- Ships as a script tag, a WordPress plugin and messaging-channel integrations

`Next.js` `TypeScript` `PostgreSQL` `pgvector` `LLM APIs`

### Point of sale with instalments
Desktop cashier for retail and phone shops: instalment contracts, IMEI and warranty tracking, repairs, and a separate licensing service.

`Tauri` `NestJS` `TypeORM` `SQLite` `React`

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
