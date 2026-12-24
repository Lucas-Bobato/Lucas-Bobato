# Hi, I'm Lucas Bobato 👋

Full-Stack Software Engineer based in **Dublin, Ireland** — React / Next.js / Node.js & Python / FastAPI.
I build and run products end to end: database, APIs, real-time pipelines, UI, billing and production monitoring.

---

## ⭐ Featured: AutoTracker — [autotracker.app.br](https://autotracker.app.br)

A production SaaS I founded, built and operate solo. **70+ paying users.**
*(Commercial product — the source code is private.)*

- **Real-time +EV odds scanner** across **118 bookmakers**
- **Async Telegram bot** for alerts and automatic bet tracking
- **React / TypeScript dashboard** with live updates over WebSockets
- **Recurring billing** with Stripe subscriptions
- **Backend:** Python / FastAPI, PostgreSQL, Redis, Docker
- **Infra & observability:** Oracle Cloud + Vercel, Sentry, PostHog
- **AI:** LLM / MCP workflows in production

```mermaid
flowchart LR
    S[Bookmaker odds sources] --> I[Ingestion workers<br/>Python]
    I --> R[(Redis cache)]
    I --> A[FastAPI backend]
    A --> P[(PostgreSQL)]
    A -- WebSockets --> D[React / TypeScript dashboard]
    A --> T[Telegram bot]
    D --> B[Stripe billing]
    B -- webhooks --> A
```

---

## 🛠 Core Stack

**Frontend:** React (3+ yrs) · Next.js (2+ yrs) · TypeScript
**Backend:** Node.js (3+ yrs) · Python · FastAPI · WebSockets
**Data:** PostgreSQL · Redis
**Product & Ops:** Stripe · Docker · CI/CD · Sentry · PostHog

---

## 📂 Selected Public Repositories

- [**BetHeroNotifier**](https://github.com/Lucas-Bobato/BetHeroNotifier) — Python bot that detects value bets and sends real-time Telegram notifications to multiple recipients.
- [**PlanilhadorBot**](https://github.com/Lucas-Bobato/PlanilhadorBot) — Python bot.
- [**OrcaFacil**](https://github.com/Lucas-Bobato/OrcaFacil) — MVP technical documentation: requirements, architecture, ADRs, ERD and prototypes.
- [**corae**](https://github.com/Lucas-Bobato/corae) — TypeScript project.
- [**clone-tabnews**](https://github.com/Lucas-Bobato/clone-tabnews) — JavaScript study project.

---

## 📫 Contact

[LinkedIn](https://www.linkedin.com/in/lucasbobato) · lucasbobato88@gmail.com









































