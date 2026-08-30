# Nourelhouda Abdellaoui

**Full-Stack Software Engineer** — React · Next.js · Node.js · TypeScript · PostgreSQL

Computer Science Engineer (ENIS Sfax), based in Tunisia. I build and ship complete
web applications — schema through deployment — and I've spent most of the last three
years on systems where the details matter: money handled in integers, receipts that
can't skip a number, auth that fails closed.

Currently building an LMS for a training centre in Kasserine and a prop-firm risk
tracker for futures traders.

📍 Tunisia · 🌐 [Portfolio](https://nourelhouda-abdellaoui.vercel.app) ·
✉️ [nourelhouda.abdellaoui2023@gmail.com](mailto:nourelhouda.abdellaoui2023@gmail.com)
· Open to full-time and freelance work

---

## What I work with

Everything here appears in the repositories below or in client work I've shipped.

| | |
|---|---|
| **Languages** | TypeScript, JavaScript (ES2024), SQL, HTML, CSS |
| **Frontend** | React 18/19, Next.js 15 (App Router, Server Components, Server Actions), Vite, Tailwind CSS v3/v4, shadcn/ui, Radix UI, TanStack Query, react-hook-form, Framer Motion, Recharts |
| **Backend** | Node.js, Express 4/5, REST API design, JWT and cookie sessions, Better Auth, bcrypt, Zod validation, multer uploads, rate limiting, helmet |
| **Databases** | PostgreSQL 16, Prisma, raw SQL and migrations, schema design, indexing, transactions |
| **Testing** | Vitest (unit and integration), Testing Library, Playwright |
| **DevOps** | Docker, docker compose, GitHub Actions, nginx, PM2, VPS deployment, Vercel, Render |
| **Integrations** | OpenAI, Twilio Verify, Resend, Cloudinary, Bunny Stream (signed URLs), Tawk.to |
| **Also** | next-intl (French / Arabic RTL / English), Figma, Adobe Illustrator |

## How I build

- **Business logic doesn't live in HTTP handlers.** Services are plain functions
  taking a database client — no request objects, no framework imports — so they're
  testable without a server and portable if the transport changes.
- **Money is never a float.** Integer minor units, transactional writes, derived
  balances instead of a column that drifts.
- **Fail closed.** Missing configuration should stop a deploy, not silently fall
  back to a default secret.
- **Types earn their keep.** Typing an API client is worth it when it surfaces the
  three fields the UI was reading that the server never sent.
- **Test what would actually hurt** — the payment path, the token verifier — rather
  than chasing a coverage number.

---

## Selected work

### [PropTrade Tracker](https://github.com/toutoumerch-lab/proptrade-tracker)
`React` `TypeScript` `Express` `Prisma` `PostgreSQL` `Docker` `Vitest`

Risk tracker for futures traders running several prop-firm accounts at once. Each
account carries a daily-loss limit and a total-drawdown limit; breach either and the
account is gone.

The prop-firm rules live in a pure domain module — no Prisma, no Express — covering
drawdown thresholds, the daily rule breaching independently of the total, peak-to-trough
max drawdown, and profit factor when there are no losing trades. **47 tests**, none
needing a database. Multi-stage Dockerfile, GitHub Actions, typed API client.

### [TradeOS](https://github.com/toutoumerch-lab/tradeos)
`Node.js` `Express` `Prisma` `PostgreSQL` `JWT`

Directory and comparison platform for proprietary trading firms. Modular backend —
config, middleware (auth, validation, rate limiting, error handling), models and
feature modules — with SQL migrations and a seeded firm dataset.

### [Polyxos](https://github.com/toutoumerch-lab/polyxos) · [Live](https://polyxos-two.vercel.app)
`React` `TypeScript` `Express` `PostgreSQL` `Cloudinary`

Agency site with a full admin CMS — portfolio, services, technologies and brand
settings all editable, media through Cloudinary, analytics and contact capture behind
an Express + PostgreSQL API.

### [Developer Portfolio](https://github.com/toutoumerch-lab/portfolio) · [Live](https://nourelhouda-abdellaoui.vercel.app)
`Next.js 15` `React 19` `TypeScript` `Tailwind v4` `Prisma`

Portfolio with a content-managed admin dashboard: projects, experience, skills,
education, blog and testimonials, cookie-based admin auth, and a contact form with
rate limiting.

### AI Academy · *private — client work*
`Next.js 15` `TypeScript` `Prisma` `PostgreSQL` `Better Auth` `next-intl`

LMS for a training centre in Kasserine, built around constraints most course platforms
don't have: enrolments are paid **in cash at a front desk**, parents often have **no
email address**, and the launch cohort is **children aged 6–8** who can't be given a
password.

So: phone is the primary identifier, children sign in with a class code and a 4-digit
hashed PIN against a profile rather than an account, and cash is first-class in the
schema. Amounts are integer millimes. Receipt numbers must be gapless for Tunisian
bookkeeping, so a per-centre counter is incremented *inside* the payment transaction —
a rolled-back payment rolls its number back too. Balances are derived, never stored.
Trilingual French / Arabic (RTL) / English, built bidirectional from the first
component. 21 Prisma models; integration tests run against real PostgreSQL because
what they check — rollback, concurrent receipt allocation, capacity races — is exactly
what a mocked client would assert into existence.

### Robert Trades · *private — client work*
`React 19` `Express 5` `PostgreSQL` `OpenAI` `Twilio` `nginx` `PM2`

Futures-education platform and prop-firm directory, shipped and running on a VPS.
Course sales and enrolment, progress tracking, revenue and traffic reporting, an admin
dashboard over fifteen resources, phone verification through Twilio Verify, and an
OpenAI-backed support assistant on Tawk.to webhooks with a rolling conversation
memory. Deployed behind nginx under PM2.

---

## Experience

| Role | Organisation | Period |
|---|---|---|
| Software Engineer *(freelance)* | Robert Trades Futures | 2026 |
| Software Engineer *(part-time, hybrid)* | AL Idhafa | Jan 2023 – 2026 |
| Backend Developer *(internship)* | Neuroleap Corporation | Feb – Aug 2023 |
| Blockchain Developer *(internship)* | REGIM Lab | Jul – Aug 2022 |
| Full-Stack Developer *(internship)* | Olinky | Jul – Aug 2021 |

**Computer Science Engineer** — National Engineering School of Sfax (ENIS), 2020–2023
Specialisation: Software Engineering

**Certifications** — Claude 101 (Anthropic, 2026) · 1 Million Prompters Engineer
(Dubai Universal Blueprint for AI, 2026) · AI for Business Professionals (HP, 2026) ·
Cybersecurity Awareness (HP, 2026)

---

## Currently

Deepening the testing and infrastructure side — integration testing against real
databases in CI, container builds, and observability. Next up: typed end-to-end
contracts between client and server, and moving session handling off `localStorage`
and onto `httpOnly` cookies across my projects.

**Reach me:** [email](mailto:nourelhouda.abdellaoui2023@gmail.com) ·
[portfolio](https://nourelhouda-abdellaoui.vercel.app)
