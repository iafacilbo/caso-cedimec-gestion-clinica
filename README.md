🇺🇸 English | 🇪🇸 [Español](README.es.md)

# CEDIMEC Case Study: Clinical Management Platform with a WhatsApp Assistant

> Case study — clinical management platform for a Bolivian medical center: real-slot scheduling with double-booking protection, an AI WhatsApp assistant that never diagnoses, a reception panel and a management dashboard (Next.js 16, React 19, Supabase RLS, WhatsApp Cloud API, Vercel).

**A web application for a medical center in Bolivia: scheduling with real slots, an AI WhatsApp assistant that guides and books appointments (never diagnoses), a reception panel and a management summary. It launches with the Ophthalmology Unit and is designed to add specialties without redesigning the data model.**

![Next.js 16](https://img.shields.io/badge/Next.js%2016-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL RLS](https://img.shields.io/badge/PostgreSQL%20RLS-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![WhatsApp Cloud API](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) ![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

> **Note:** project developed for a client (pilot, December 2026). This repository documents the case without source code, patient data or credentials.

---

## Problem

- Scheduling was handled in spreadsheets and scattered messages: risk of double booking, no clear appointment states and no traceability.
- Patient inquiries on WhatsApp depended on a person being available.
- Management had no indicators of occupancy, no-shows or consultations handled per specialty.

## Solution

- **Scheduling with real slots** generated from fixed blocks per doctor; booking is **atomic** (unique constraint on doctor + block + time), with a double-booking test.
- **Appointment states** and a **reception panel** to manage the day.
- **WhatsApp assistant** through Meta's official Cloud API:
  - short messages, signed as "<Specialty> Unit", never in a doctor's name;
  - **never diagnoses, prescribes or interprets symptoms**: it guides, books, reschedules and hands off;
  - **warning signs** (e.g. sudden vision loss, eye trauma) → instruction to go to the emergency room and immediate handoff to a person, with a test;
  - a "talk to a person" exit at every step;
  - prices, services and schedules are read from the database, never typed by hand;
  - logs contain only internal IDs: no names, phone numbers or identity documents.
- **Management dashboard** with occupancy, no-show rate, consultations handled and revenue per specialty.
- **Security:** Supabase Auth with roles and **RLS policies** in Postgres; demo showcases with fictitious data.
- **Scalability:** an agent skill to *add a specialty* (profile → migration → slots → bot → web → KPIs) without touching the data model.

## Architecture

```mermaid
flowchart TD
    PAC["Patient on WhatsApp"] --> META["Meta WhatsApp Cloud API"]
    META -->|"webhook"| BOT["apps/bot<br/>assistant + scheduling flows"]
    BOT -->|"checks slot and atomic booking"| DB[("Supabase Postgres<br/>RLS by role")]
    BOT -->|"alarm / request"| REC["Reception (person)"]
    WEB["apps/web · Next.js 16<br/>landing · reception · doctors · management"] --> DB
    AUTH["Supabase Auth<br/>roles"] --> WEB
    DB --> KPI["Management dashboard<br/>occupancy · no-show · revenue"]
    WEB --- VER["Vercel"]
```

## Screenshots

No screenshots of the system are published in this repository, to protect the client's information. The platform has demo showcases with fictitious data that can be shown in an interview.

## Results

- Pilot built for the Ophthalmology Unit, with chained verification: *typecheck* → *lint* → unit tests → **conversational bot tests** → build → visual review on mobile (375 px) and desktop (1440 px).
- The book and reschedule flows and the double-booking block have automated tests.
- Business results: **pending measurement**. The figures in the client's earlier business plan are **projections**, not results, and are therefore not presented here.

## My role

Product design, data model and RLS policies, web and WhatsApp assistant development, the bot's clinical safety rules and agent skills to scale to new specialties (through IA FACIL BOLIVIA).

## Stack

Next.js 16 · React 19 · TypeScript · Supabase (Postgres, Auth, RLS, migrations) · WhatsApp Cloud API · Vitest · npm workspaces · Vercel · Claude Code

## Rights

© 2026 Ivan Fabricio Pedraza Araujo. **All rights reserved.** This repository is a documentary case study: it contains no source code, credentials or client data.
