# RehabQuest

Most physio patients get a sheet of home exercises, do them for a few days, and stop. Their
therapist usually doesn't hear about it until the next appointment. RehabQuest tries to close that
gap. The therapist builds the plan in the app, the patient follows it as a short daily session (with
a bit of gamification), and after every exercise the patient reports pain and difficulty. Anything
worrying shows up in the therapist's review queue.

It started as a portfolio project and I'm now building it toward real use in a clinic. That's why a
lot of the work below is about privacy, safe migrations and not rewarding people for training
through pain. The demo data is all made up.

English and Hebrew (RTL) UI. Web app that installs as a PWA, plus an Android build through Capacitor.

## How it's used

1. The therapist links a patient. This needs the patient's email **and** their care code, so nobody
   can be added without agreeing to it.
2. The therapist builds a plan from their exercise library or from a template: sets, reps, hold time,
   training days, start and end dates. They preview it as the patient will see it, then publish.
3. On training days the patient gets a reminder, opens today's session and goes through the
   exercises with a guided player (steps, timers, a set counter). After each exercise they record pain
   (0–10), difficulty and an optional note, or press **Stop, I have pain or symptoms**.
4. The server saves each result right away, gives XP once, and updates the streak and achievements.
5. The therapist sees adherence for each patient. Stops, pain of 7 or more, "too hard" ratings and
   missed days all land in a review queue. The therapist can message the patient about a specific
   record, set goals, and get a draft progress summary for the last 7, 14 or 30 days.

## Features

**Patient side**
- A home screen with one obvious next step (start, continue, rest day, plan paused...).
- A path view grouped by plan week. Rest days are part of the plan and never count as missed.
- The session player: hold and rest timers that survive a refresh, set and rep controls, and four
  possible outcomes for each exercise.
- 3D demonstrations of the exercises (Three.js), shown only after a physiotherapist approves them.
- Trends: adherence and average pain per week, as charts and as a table built from the same rows.
- Weekly check-ins, measurements, goals and milestones.
- Messages with the therapist, an in-app notification center, and reminders with quiet hours and snooze.
- Education cards the therapist assigns.
- A calm mode that turns off animations. It's also on automatically when the phone asks for reduced motion.
- "Download my data" in the profile.

**Therapist side**
- A patient list with plan status, adherence over the last 7 days, the streak and open reports.
- Plan templates and versioned plans. Editing a plan never rewrites what was prescribed in the past.
- An exercise library with 173 built-in movements, and a screen for reviewing their 3D demos.
- A review workspace with open, seen and resolved items, filters, search, and per-therapist rules.
- A progress summary draft. It's rule-based by default and can optionally be written by Claude (see below).
- Ending a care relationship, from either side.

## Gamification rules

Rehab is different from a language app. The patient shouldn't be pushed to do more than prescribed,
and should never be punished for stopping. So:

- XP comes only from prescribed work: **10 XP** per exercise and **+20 XP** for finishing the day's
  session. Extra exercise earns nothing.
- **Stopping because of symptoms costs nothing.** You get no XP for that exercise, but the session
  still counts as finished, the streak is kept, and the therapist sees a flag.
- The streak counts planned sessions in a row. Rest days and approved pauses are skipped over.
  Today's session doesn't break the streak until today is over.
- 11 achievements (First Step, Steady Rhythm, Full Week, Welcome Back...). Each one has a written rule
  and a test. Nothing is ever taken away.
- A weekly goal (1–7 sessions, capped at what the plan asks for that week).
- The mascot, Pip, unlocks new looks with achievements. They're cosmetic only.
- No leaderboards, no comparing patients, nothing to buy. XP never unlocks exercises. Only the
  therapist changes the plan.

A "day" is a date in the **patient's** timezone. A completion counts for the day on which the
server receives it, and only today's exercises can be completed (no backfilling).

## Some decisions worth knowing about

**Plans are versioned.** A published plan version never changes. A revision takes effect today or
later, so every past date still points to what was actually prescribed on that day. Each completion
stores a copy of the numbers that were prescribed. Drafts and templates use optimistic locking: if two
tabs edit the same draft, the second save gets a 409 and keeps the user's input.

**XP is awarded once, even under load.** A completion is unique per `(task, date)`, and each XP entry has
a unique source key. The completion transaction locks the patient's row (`SELECT … FOR UPDATE`).
A test fires 8 identical requests at once and checks that only one record and one XP event come out.

**Authorization.** Roles come only from the server. Public registration always creates a patient, and
therapist accounts are created with a script. Every therapist query goes through a helper that
checks for an active therapist–patient link. If the record belongs to someone else, the API answers
**404, not 403**, so IDs can't be probed. When care ends, the therapist loses access right away, the
patient keeps read-only access to their own history, and the plan is paused so the following days
don't count as missed.

**Reminders.** The worker uses a Postgres outbox (`FOR UPDATE SKIP LOCKED`) with deduplication keys and
exponential backoff, so two workers never send the same reminder. Whether to send is decided at
send time: no reminder on rest days, during a pause, or after the patient already exercised. DST gaps
and quiet hours that cross midnight are handled and tested. Push notifications always use one generic
text, because a lock screen isn't private. The app never claims a push was "delivered" or "seen".

**The AI summary.** The server builds a pseudonymised dataset: no names, emails or IDs, and records are
referenced as R1, R2... If `AI_SUMMARY_PROVIDER=anthropic` is set, Claude drafts a structured summary.
The output is checked against a schema, every reference has to exist, and any wording that diagnoses or
suggests changing the plan is rejected. If anything fails (timeout, invalid output, hourly limit), the
app falls back to the rule-based summary and labels it as such. It's off by default, and it should
stay off until there's a data-processing agreement in place.

## Stack

```
client/   React 19, TypeScript, Vite, Tailwind, React Router, React Three Fiber, PWA, Capacitor (Android)
server/   Node, Express, TypeScript, Prisma, PostgreSQL 16, Zod, JWT
          src/routes      auth, patient, therapist, messages
          src/services    plans, progress, access checks, reminders, reviews, analytics, summary, email
          src/worker      reminder / outbox loop
          prisma/         schema, migrations, demo seed
          tests/          node:test + supertest against a real Postgres test database
client/e2e/               Playwright (desktop + mobile)
```

## Running it locally

You need Node 22+ (I use 24), npm and Docker.

```bash
# databases (from the repo root)
docker compose up -d postgres postgres-test

# API
cd server
npm install
cp .env.example .env          # then set JWT_SECRET to a long random string
npx prisma migrate deploy
npm run db:seed
npm run dev                   # http://localhost:3000

# web app, in a second terminal
cd client
npm install
npm run dev                   # http://localhost:5173
```

On Windows I run Docker inside WSL and Node on Windows. WSL 2 forwards `localhost:5432`
automatically. Just run `npm install` on the same OS you run the app on, because bcrypt is a native
module.

### Demo accounts

All of them use the password `Demo1234!`.

| Email | What you'll see |
|---|---|
| `therapist@rehabquest.example` | Dana, a therapist with several linked patients and open reports |
| `maya@rehabquest.example` | a session waiting today, history, badges, one flagged stop |
| `yossi@rehabquest.example` | lower adherence, higher pain, things to review |
| `rina@rehabquest.example` | a plan that starts tomorrow |
| `avi@rehabquest.example` | linked, but no plan yet |
| `noa@rehabquest.example` | not linked. Use care code `C0FFEE42` to try linking |
| `therapist2@rehabquest.example` | Omer, a second practice, to check that the data stays separate |

The seed only deletes and recreates `@rehabquest.example` accounts. It refuses to run in production
or against the test database.

To create a real therapist account:

```bash
cd server
npm run therapist:create -- --name "Full Name" --email person@clinic.example
```

## Tests

```bash
cd server && npm run test:db:prepare && npm test    # API + unit tests against rehabquest_test
cd client && npm run lint && npm run build
cd client && npm run test:e2e                       # Playwright, with its own API and database
```

The test database is guarded on purpose. The URL has to be local, the database has to be named exactly
`rehabquest_test`, and it has to carry a marker that only `test:db:prepare` writes. Earlier, the tests
were quietly running against the dev database, and I don't want that to happen again.

GitHub Actions runs all of this, plus i18n checks and a Docker build, in `.github/workflows/ci.yml`.

## Deploying

Everything runs in one container. The API serves the built web app on the same origin (with the API
under `/api`), runs the reminder worker in-process, and applies migrations on start. `render.yaml`
sets up a Render web service and Postgres in Frankfurt, so the data stays in the EU. The `Dockerfile`
works on any Docker host. Put a TLS proxy in front, and keep it to one instance, because the login
rate limiter lives in memory.

In production the server checks its config on startup and refuses to start if something important
is missing. That means `DATABASE_URL`, a `JWT_SECRET` of at least 16 characters, an `https://`
`APP_BASE_URL`, Resend for the password-reset emails (`RESEND_API_KEY`, `EMAIL_FROM`), and either
`CLIENT_DIST_DIR` or `CORS_ORIGIN`. Web Push (`npm run push:keys`) and the AI summary are optional.

Useful things once it's live: `GET /health` for uptime checks, `GET /api/me/export` for a user's data
export, and rollback by redeploying the previous image. Migrations only go forward, so each one has to
be compatible with the previous release.

### Before real patients use it

Things that can't be done from the code:

- Accounts: Render (the smallest paid plans, about $13 a month; free plans sleep and lose data) and
  Resend with a verified sending domain.
- Create the first therapist from the Render shell, check that password reset works end to end, and
  test restoring a backup once.
- A physiotherapist needs to review the exercise catalog (`server/src/data/exercise-catalog.ts`), approve
  the 3D demos one by one, and go over the education cards.
- Privacy: a privacy policy and terms at registration (there's no consent screen yet), checking whether
  the database has to be registered with the Privacy Protection Authority, and DPAs with Render and Resend.
  Patients can't delete their own accounts, on purpose, because medical records usually have to be kept.
- Use it myself for a week as both therapist and patient, on a real phone, in Hebrew.

## Known limitations

- The login token is stored in `localStorage` (this works with Capacitor; an httpOnly cookie would be safer
  against XSS). Logging out is client-side only, and tokens are revoked only by a password reset.
- No email verification at registration yet.
- One active plan per patient. A therapist only sees the plans they created.
- Push needs VAPID keys. Without them the UI says it's not set up instead of pretending to work.
- The real Claude call is only tested with fakes. It hasn't been run against the live API.
- Some old mock-data screens are still in `client/src/{components,pages,services,...}`. They're excluded
  from the build and can be deleted.

## What's next

- Recording exercises offline. The app shell is already cached, but completions still need a connection.
- A short brief for the therapist before each appointment.
- A hosted demo environment, separate from production.

## Credits

Icons from [Lucide](https://lucide.dev) (ISC). Fonts: Baloo 2 and Nunito (SIL Open Font License).
The mascot Pip, the logo and the badge art are original to this project.
