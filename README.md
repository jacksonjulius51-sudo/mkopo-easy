# Mkopo Easy

Tanzania digital lending platform. Loan requests of TZS 10,000–100,000 are funded from the operator's own business capital.

## Setup
- Node.js 20+ and PostgreSQL
- Set `DATABASE_URL`, `JWT_SECRET` (32+ random characters), `ADMIN_PHONE`, `ADMIN_PASSWORD`
- Run `npm install && npm start`
- Open http://localhost:3000

## Features in this first foundation
Responsive public site, phone registration/login, loan application API, customer loan list, admin review APIs, PostgreSQL schema, health endpoint.

Mobile-money collections/disbursements, secure identity-document storage, and production Android packaging are not yet integrated. Never commit credentials or customer documents. Real-money payment integrations require approved provider access and verified callbacks.
