**English** · [Português](README.pt-BR.md)

# Salvy

**A phone-line ordering app that keeps working when the carrier API fails: failed requests are queued, retried in the background, and the user is notified by email.**

![Status: completed](https://img.shields.io/badge/status-completed-16a34a)
![Challenge: Salvy hiring process (2024)](https://img.shields.io/badge/challenge-Salvy%20hiring%20process%20%C2%B7%202024-2563eb)

## Goal

This was a technical challenge for **Salvy's hiring process** (May 2024). The brief asked for a Node.js backend, a Next.js frontend, TypeScript throughout and unit tests.

The interesting part was the external carrier API (the "TOM API"), which fails some of the time. The app had to give the user an immediate answer either way and make sure no requested line stays uncreated forever.

## What it does

1. The user fills in a short form (email, area code/DDD and plan: WhatsApp, 1 GB, 3 GB or 5 GB) and `POST /lines` calls the TOM API with a generated `idempotencyKey`.
2. **If the call succeeds**, the line is saved with its phone number and the UI shows the new number right away.
3. **If it fails**, the line is saved as `pending` and the UI says the number will arrive by email.
4. A `node-cron` job runs **every minute**, retries all pending lines with the **same idempotency key**, marks them as created, and emails the user through Nodemailer (MailHog locally).
5. After a retry round creates lines, the backend emits a `newPendingLines` Socket.IO event, and the frontend shows a "new lines available" button to refresh the list.
6. `GET /lines` only returns lines that are no longer pending.

## Architecture

The key decisions are written up in the [ADR](./ADR%20-%20Projeto%20Salvy.md). In short: because the TOM API is unreliable, a failed request is **not** an error for the user. It is saved as pending with its idempotency key and retried by a background routine until it succeeds, so retries can't create duplicate lines. **Email** is the main way to tell the user their line is ready. Real-time notifications were kept out of scope, because they'd cost traffic for a client that may not be open; only a light socket event tells an open page to refresh.

```
Next.js (MUI, Formik) ──HTTP──▶ Express API :5050 ──▶ TOM API (unreliable)
        ▲                        ├── routes → controllers → services → models
        │                        └── cron job (every minute): retry pending lines
        └──── Socket.IO "newPendingLines"        │
                                                 ├──▶ MongoDB (lines, pending flag)
                                                 └──▶ MailHog (confirmation email)
```

## What I learned

- Designing around an **unreliable dependency**: an immediate answer for the user, durable state for the failure case, and a retry loop that eventually completes the work.
- **Idempotency keys**: generating the key once per request and reusing it on every retry so the provider can't create the same line twice.
- Writing an **ADR** before coding: context, decision drivers, what's out of scope and an implementation plan.
- Background jobs with **node-cron**, transactional email with **Nodemailer** + MailHog, and push updates with **Socket.IO**.
- Validating input on both sides: **Joi** in the API and **Yup** + **Formik** in the form.
- Unit tests with **Jest** and **Supertest** in the backend, and **React Testing Library** for the frontend components.

## Looking back

- The retry job lives inside the API process and retries every pending line every minute, with no backoff and no limit. A real queue with backoff would be safer. The limits of in-process background work are something I'm studying now in [DocExtract](https://github.com/juniopereirab/docextract).
- On the frontend, `createLine` catches errors and returns `undefined`, and the page then reads `response.pending`, so a network error breaks the submit flow instead of showing a message.
- The backend tests connect to a hardcoded remote MongoDB cluster instead of a local or in-memory one, so they depend on the network and on that cluster being available.

## Stack

- **Backend:** Node.js, TypeScript, Express, Mongoose (MongoDB), Joi, node-cron, Nodemailer, Socket.IO, axios, Jest, Supertest
- **Frontend:** Next.js 14, React 18, TypeScript, MUI, Formik, Yup, socket.io-client, Jest, React Testing Library
- **Infra:** Docker Compose, MongoDB, MailHog

## Run locally

Docker Compose starts four services: MailHog, MongoDB, the backend and the frontend.

```bash
mkdir -p frontend/.next    # the frontend Dockerfile copies this folder, which isn't committed
docker-compose up --build
```

- Frontend: http://localhost:3000
- Backend: http://localhost:5050
- MailHog (sent emails): http://localhost:8025

The real TOM API URL was replaced with the placeholder `API_EXTERNA` in `backend/src/Services/line.service.ts` and `backend/src/Jobs/line.jobs.ts`, and the API key comes from `TOM_API_TOKEN` in `backend/.env`. Without them every request takes the failure path, so new lines stay pending and the retry job logs its attempts every minute.

Tests:

```bash
(cd backend && npm install && npm test)   # Jest in watch mode
(cd frontend && npm install && npm test)
```
