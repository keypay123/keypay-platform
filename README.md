# KeyPay backend starter

This is an early development scaffold for the KeyPay project. It is **not a live payment gateway**.

## What is included

- Merchant registration and login
- Password hashing
- Signed login tokens
- A basic merchant profile endpoint
- A placeholder transactions endpoint
- A checkout simulation endpoint that does not charge money

## Run locally

Requires Node.js 20 or later.

1. Copy `.env.example` to `.env`.
2. Set `JWT_SECRET` to a long, random secret.
3. Install dependencies with `npm install`.
4. Start with `npm start`.

## Important payment and security limitations

- This project does not process card payments or Cash App Pay.
- It does not connect to an acquiring bank, processor, or payment facilitator.
- It does not support live settlement, refunds, disputes, or merchant underwriting.
- Do not enter, collect, or store card numbers, CVVs, bank credentials, or Cash App credentials.
- Do not deploy this as a production payment service.
- Before live payments, obtain a written agreement with an appropriately authorised payment partner and get legal, compliance, security, and PCI advice for the intended funds flow and merchant model.
- A Chime-issued Visa debit card, if accepted, would ordinarily be handled through the partner's supported Visa card processing. It is not a separate payment rail.

This starter is for learning and early software structure only.
