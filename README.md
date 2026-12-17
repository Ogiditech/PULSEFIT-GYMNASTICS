# PulseFit

**A gym and fitness web app** — build today's workout, tick off every set, and track your progress over time.

🔗 **Live demo:** https://pulsefit-gymnastics.vercel.app

> Portfolio project.

## Features

- **Today's workout** — build a session and log sets, reps and weights as you train
- **Live workout mode** with set-by-set tracking and personal-record celebrations
- **Exercise library**
- **Classes** page
- **Progress tracking** with charts and weekly activity rings
- **Dashboard** with stats and streaks
- Profile, light / dark theme, and secure sign-up / login

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS, Framer Motion, Lucide icons, Recharts |
| Backend | Node.js serverless API routes (Vercel), Express for local development |
| Database | Neon (serverless PostgreSQL); embedded Postgres for local development |
| Auth | bcryptjs password hashing, JWT cookies (jose) |
| Hosting | Vercel |

## Getting started

```bash
npm install
cp .env.example .env    # then fill in the values below
npm run db:setup        # creates tables and loads sample data
npm run dev
```

### Environment variables

| Name | What it is |
|---|---|
| `DATABASE_URL` | Neon Postgres connection string |
| `JWT_SECRET` | Any long random string, used to sign login cookies |

## Project structure

```
api/       Serverless API routes (auth, workouts, sets, exercises, dashboard, stats)
db/        Database schema and seed data
src/       React app — pages (Dashboard, Live Workout, Library, Classes, Progress, Profile)
scripts/   Database setup helpers
server/    Local development server
```

## Author

Built by **Samuel Gideon Omurok** — [GitHub](https://github.com/Ogiditech) · [LinkedIn](https://www.linkedin.com/in/samuel-gideon-omurok-426749212)
