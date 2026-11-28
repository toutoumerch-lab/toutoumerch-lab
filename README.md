<h1 align="center">Nourelhouda Abdellaoui</h1>

<h3 align="center">Software & AI Engineer · TypeScript · React · Node.js · PostgreSQL · RAG / LLM systems</h3>

<p align="center">
  <a href="mailto:nourelhouda.abdellaoui2023@gmail.com"><img src="https://img.shields.io/badge/Email-nourelhouda.abdellaoui2023%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/abdellaoui-nourelhouda"><img src="https://img.shields.io/badge/LinkedIn-abdellaoui--nourelhouda-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Tunisia%20(UTC%2B1)-2ea44f?style=flat-square" />
  <img src="https://img.shields.io/badge/Open%20to-Remote%20full--time%20%26%20contract-1f6feb?style=flat-square" />
</p>

---

I build production web applications end to end — database schema, API, UI, deployment — backend systems that stay correct under concurrency and failure, and **LLM features that can be trusted**: retrieval-augmented generation where every claim is tied to a source passage and checked in code, not just prompted for.

- **3+ years** of full-stack work; Computer Science Engineering degree from **ENIS** (EUR-ACE accredited).
- **Sole engineer of [idhafa.com](https://idhafa.com)**, a live platform matching certified trainers with training organizations in Tunisia — React dashboards, Node.js/Express REST APIs, JWT + role-based access control, PostgreSQL functions, Linux VPS + Nginx.
- Shipped a **trading-education platform for a US client in 6 weeks**, solo: UI/UX, React, Node.js/Express, PostgreSQL, auth and CMS.
- Comfortable working **async, in English, French and Arabic**, with overlap across European and US East Coast hours.

---

## ⭐ Featured work

### [FlowForge](https://github.com/toutoumerch-lab/flowforge) — durable workflow engine on PostgreSQL
Write a workflow as a plain async function; it survives crashes, retries, deploys and multi-day waits. Workers claim runs with `FOR UPDATE SKIP LOCKED`, every write carries a **fencing token** so a worker that lost its lease can never overwrite its replacement, completed steps are **journaled and replayed** instead of re-run, webhooks are **HMAC-signed and idempotent**, and lifecycle events go through a **transactional outbox**. 83 tests — the concurrency ones against a real PostgreSQL, and checked against deliberately broken code.
`TypeScript` `Node.js` `PostgreSQL` `Fastify` `Zod` `Vitest` `Docker`

### [askdocs](https://github.com/toutoumerch-lab/askdocs) — document Q&A that proves its citations
A question-answering API over your own documents where **every claim carries a citation to the passage it came from**. Citation markers emitted by the model are resolved against the passages it was actually given; a citation to a source that was never retrieved is reported to the caller instead of being shown as real.
`TypeScript (strict)` `Express` `PostgreSQL + pgvector` `Claude API` `Docker` `Vitest`

### [NexusAI](https://github.com/toutoumerch-lab/nexusAI) — AI workspace with verified answers
A full-stack AI workspace (Next.js 15 front end + API) built on the same principle: answers cite the passages they came from, and those citations are verified programmatically.
`Next.js 15` `TypeScript` `PostgreSQL + pgvector` `Claude API` `Playwright`

### [NQ Lab](https://github.com/toutoumerch-lab/AI-agent-NQ-labs) — ML research pipeline for futures markets
A Python / scikit-learn pipeline designed around avoiding the mistakes that make backtests lie: **tests for 6 classes of data leakage**, walk-forward splitting with an embargo, triple-barrier labelling, and a property-tested risk engine.
`Python` `scikit-learn` `pytest` `property-based testing`

### Also built
| Project | What it is | Stack |
|---|---|---|
| [TradeOS](https://github.com/toutoumerch-lab/tradeos) | Platform to discover, compare and review proprietary trading firms | React · Express · Prisma · PostgreSQL · JWT |
| [PropTrade Tracker](https://github.com/toutoumerch-lab/proptrade-tracker) | Trading journal tracking performance, drawdown and evaluation rules across prop firms | React · TypeScript · TanStack Query · PostgreSQL · Recharts |
| [Polyxos](https://github.com/toutoumerch-lab/polyxos) | Agency website with admin CMS and Cloudinary media pipeline | React 18 · TypeScript · Framer Motion · Express · PostgreSQL |
| [Trading Education Platform](https://github.com/toutoumerch-lab/trading-education-platform) | Landing site + backend for a trading-education service (US client) | React 19 · Vite · Node.js · PostgreSQL |

---

## 🛠️ Stack

**Languages:** TypeScript, JavaScript, Python, SQL (PL/pgSQL), Java
**Front end:** React, Next.js, Tailwind CSS, Framer Motion, Vite
**Back end:** Node.js, Express, FastAPI, REST, JWT / RBAC
**Data:** PostgreSQL, pgvector, Prisma, Drizzle, MongoDB
**AI:** RAG, Claude API, embeddings & vector search, citation verification, scikit-learn
**Quality & delivery:** Vitest, Playwright, GitHub Actions, Docker, Linux VPS, Nginx, Vercel
**Automation:** n8n

---

## 💼 Experience

| Role | Company | Period |
|---|---|---|
| Full-Stack Software Engineer | Idhafa — [idhafa.com](https://idhafa.com) | 2023 – present |
| Freelance Full-Stack Developer | Robert Trades Futures (US client) | Feb – Mar 2026 |
| Backend Developer Intern | Neuroleap Corporation | Feb – Aug 2023 |
| Blockchain Developer Intern | REGIM Lab | Jul – Aug 2022 |
| Full-Stack Developer Intern | Olinky | Jul – Aug 2021 |

**Education:** Computer Science Engineering Diploma, Software Engineering — ENIS (National Engineering School of Sfax), 2020 – 2023

**Certifications:** Claude 101 — Anthropic (2026) · AI for Business Professionals — HP (2026) · Cybersecurity Awareness — HP (2026) · 1 Million Prompters — Dubai Universal Blueprint for AI (2026)

---

<p align="center"><b>Hiring for full-stack or AI engineering?</b> I'm available for remote full-time and contract work from January 2027.<br/>
<a href="mailto:nourelhouda.abdellaoui2023@gmail.com">nourelhouda.abdellaoui2023@gmail.com</a></p>
