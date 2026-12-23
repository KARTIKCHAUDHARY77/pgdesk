# PGDesk

PGDesk helps paying-guest (PG) owners manage rooms, rent, complaints and meals in one place, with AI-powered complaint triage and menu digitisation.

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js (React) |
| Styling | Tailwind CSS |
| Backend | Express.js (Node.js) |
| Database | PostgreSQL on Supabase, with Prisma ORM |
| Auth | JWT + bcrypt, role-based access (owner, caretaker, tenant) |
| AI | Gemini API (complaint triage and duplicate grouping; menu photo to editable dishes and prices) |
| Deployment | Vercel (frontend) + Render (backend) |

## Project structure

```
pgdesk/
├── frontend/   # Next.js app
└── backend/    # Express REST API
```

## Core features

- Rooms and occupancy
- Tenant onboarding with invite codes
- Rent ledger
- Complaint tracking with AI triage
- Food menu (mess or tiffin) with AI menu digitisation, dish voting and suggestions

## Roadmap

- Notice board
- Complaint escalation after 48 hours unresolved
- Owner analytics dashboard (occupancy, rent collection, resolution time)
- AI monthly summary of complaints and food suggestions

## Setup — coming soon

Setup instructions will be added as the frontend and backend are built.
