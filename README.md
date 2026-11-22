# PharmaFind — Pharmacy Availability Prototype

A bilingual (French / Arabic) pharmacy search and stock-availability platform designed for a **Tangier pilot**.

## The problem

Finding a nearby pharmacy with a specific medicine can require visiting or contacting several pharmacies. PharmaFind explores a searchable catalog with pharmacy locations, medicine records, availability statuses, and a freshness indicator for stock updates.

## Implementation

- **Frontend:** Next.js, TypeScript and a French/Arabic interface (`frontend/`)
- **Backend:** API routes, services, validation, Prisma and tests (`backend/`)
- **Shared package:** common project code (`shared/`)
- **Product documentation:** [User manual](MANUEL.md) · [Pharmacy onboarding](ONBOARDING.md) · [Launch checklist](LAUNCH_CHECKLIST.md)

### Local commands

From the repository root:

```bash
npm install
npm run dev
```

The frontend and backend require their own environment configuration and a database. See the launch checklist for intended environment variables and migration/seed steps.

## Project status and data caution

This repository contains a **pilot implementation**, not verified live pharmacy inventory. The launch checklist still contains incomplete production-readiness tasks. **Do not treat displayed availability as confirmed real-time stock** without current verification from a pharmacy.

The repository contains medicine, pharmacy, and stock CSVs. Their provenance, licensing, and suitability for public distribution should be reviewed before reuse or redistribution. Do not commit private production records or credentials.
