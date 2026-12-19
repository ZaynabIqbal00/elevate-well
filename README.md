# Elevate Well

Full-stack wellness platform: workout and sleep logging, mental health tracking, cycle tracking, focus games, personalized plans and recommendations.

**Live demo:** https://elevate-well-pi.vercel.app

## Features
- Account signup, login and onboarding (JWT authentication)
- Dashboard, workouts and workout log, sleep tracking, mental health, cycle tracking
- Healthy living content, search, plans and progress tracking
- Personalized recommendations from a Python ML service
- Admin area
- Offline demo mode with mock data (see QUICK_START.md)

## Tech stack
| Layer | Technology |
|---|---|
| Frontend | TanStack Start, React, TypeScript, Tailwind CSS, Radix UI, Recharts |
| Backend | Express, MongoDB (Mongoose), JWT, bcrypt |
| ML service | Python, Flask |
| Testing | Jest, Supertest, fast-check (property-based tests) |
| Deployment | Vercel (frontend) |

## Project structure
- `src/`: frontend routes and components
- `backend/`: Express API (routes, models, services) and Jest tests
- `backend/python-ml-service/`: recommendation service (see its README)

## Run locally
1. Install dependencies in the root and in `backend/`: `npm install`
2. Copy `.env.example` to `.env` in the root, and `backend/.env.example` to `backend/.env`. Fill in your own values.
3. Start the backend: `cd backend && npm run dev` (port 5000)
4. Start the frontend from the root: `npm run dev`

More detail: QUICK_START.md and BACKEND_API.md.
