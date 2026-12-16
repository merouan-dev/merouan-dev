**Backend developer — Django, PostgreSQL, automated tests. TypeScript/Next.js shipped in public.**
Ouarzazate, Morocco · Open to backend developer roles and remote work · [LinkedIn](https://www.linkedin.com/in/marouan-eerachdi-b40842197/)

I build backends that have to stay correct: money that must not drift, stock must not go
negative, and an interface that must not lie about what the API actually does. I came to
this from five years of technical SEO, where the feedback loop is measured rather than
guessed.

---

## Selected work

- [**`expense-tracker`**](https://github.com/merouan-dev/expense-tracker) — Next.js 16, Prisma, SQLite, TypeScript · [live demo](https://suivi-depenses-drab.vercel.app)
  Bcrypt auth with httpOnly JWT cookies; per-user scoping enforced inside every query so one
  account cannot reach another's rows; amounts stored as integer cents instead of floats; Zod
  at the boundary; dashboard charts and CSV export.
- [**`morocco-weather-map`**](https://github.com/merouan-dev/morocco-weather-map) — Next.js 16, strict TypeScript, Tailwind, React Query, Zustand · [live demo](https://morocco-weather-map.vercel.app/)
  Server state kept apart from persisted UI state, so a refetch never overwrites what the
  user chose; WMO weather codes mapped in their own presentation layer; an Arabic-first RTL
  interface over a map of 20 Moroccan cities.
- **`my-fx-api`** *(private for now)* — Rust, Axum, SQLx, SQLite
  Scheduled upstream fetch persisted to SQLite, an in-memory read path in front of it, a
  provider trait so a failing source can be swapped without touching the handlers, and unit
  tests for cache, storage, and handlers.

## Currently building (December 2026)

A public **Django + PostgreSQL** service, so the backend work I do professionally has public
evidence behind it:

- Inventory movements written through atomic, row-locked transactions
- A test suite covering permission boundaries and concurrent writes
- A clean install that works from the README alone

## How I work

- **Model the domain before the endpoint.** An item tracked by serial number is not the
  same object as one tracked by quantity; merging them creates bugs that tests cannot reach.
- **Put invariants in the database, not only in the view.** In `expense-tracker`, ownership
  is part of every query rather than a check after it, so one account cannot reach another's
  rows even when a route is added without its own guard.
- **Keep the interface honest about its data.** Server state and UI state are different
  things; mixing them produces screens that quietly disagree with the server.
- **Write the tests that would catch me.** Permission boundaries and concurrent writes, not
  the happy path three times.

## Also in public

- **Client-only dashboard** — [`insurance-dashboard`](https://github.com/merouan-dev/insurance-dashboard):
  an HTML/JS dashboard for insurance data with Excel import, dynamic filters, and IndexedDB
  storage; it never sends data to a server.
- **Infrastructure** — I run my own VPS behind CyberPanel and deploy to Vercel; I wrote the
  GitHub Actions workflow that builds and publishes the production Docker image for a Strapi
  deployment.
- **Automation** — n8n workflows for repetitive operational work.
- **Exploring** — Google Cloud, AWS and Azure. I have used each, but I will not claim a
  depth I cannot show yet.

## Background

Five years of technical SEO: audits, programmatic content, and measurement. The sites I
manage receive 10k+ monthly sessions across them, measured in Google Analytics. That is
where I learned to distrust any claim without a number behind it — a habit that transferred
directly into writing tests.

## Stack

`Python` `Django` `PostgreSQL` `pytest` `TypeScript` `Next.js` `React` `Tailwind` `Rust` `Axum` `Docker` `Linux` `n8n` `Git`

## Contact

[LinkedIn](https://www.linkedin.com/in/marouan-eerachdi-b40842197/) · contact@merouan.is-a.dev
