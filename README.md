<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Sina Amareh, backend and AI engineer. Drawing: a request fails on two providers, reroutes, and gets its answer from the third.">
  </picture>
</h1>

I build backend services and LLM applications that keep working when a provider goes down or the model gets it wrong. Mostly Python: FastAPI and Django on PostgreSQL and Redis, with the tests to prove it.

Right now I evaluate frontier models at Mercor and build PremShop, alongside an M.Sc. in Software Engineering. **I'm open to backend and AI engineering roles**, remote from Tehran (UTC+3:30).

**[Portfolio](https://sinaamareh.ir)** &nbsp;·&nbsp; [Résumé](https://sinaamareh.ir/resume.pdf) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/sina-amare-909987286/) &nbsp;·&nbsp; [Email](mailto:sinaamareh0263@gmail.com)

## Selected work

<a href="https://github.com/Sina-Amare/premshop"><img align="right" width="340" vspace="8" src="assets/premshop.webp" alt="PremShop storefront in Persian, right to left: a headline, a grid of services and current offers"></a>

### [PremShop](https://github.com/Sina-Amare/premshop)

A Persian online shop for digital subscriptions, built to handle real money and other people's credentials. Checkout is one idempotent transaction, deliveries are encrypted and open only with a one-time code, and CI rehearses the deploy, the rollback and the restore. 3,000+ tests. Pre-launch.

`Django` `PostgreSQL` `Redis` `Huey` `Docker`

<br clear="right">

<a href="https://sinaamareh.ir"><img align="right" width="340" vspace="8" src="assets/portfolio.webp" alt="Portfolio home page: the headline Ask me anything about my work, above a chat box"></a>

### [sinaamareh.ir](https://github.com/Sina-Amare/ai-portfolio)

My portfolio is a RAG chatbot that answers from my real CV and projects, in English and Persian. It fails over across three providers, refuses off-topic questions without calling an LLM, and is tested against 174 adversarial prompts. [Ask it something.](https://sinaamareh.ir)

`Next.js` `TypeScript` `Vercel AI SDK` `Gemini` `Groq`

<br clear="right">

<a href="https://github.com/Sina-Amare/scrape-gpt"><img align="right" width="340" vspace="8" src="assets/scrapegpt.webp" alt="ScrapeGPT results screen: a table of extracted records with CSV export and a download button"></a>

### [ScrapeGPT](https://github.com/Sina-Amare/scrape-gpt)

Self-hosted web data extraction. An LLM proposes the fields and selectors; the app checks each one against the real page, relaxes the ones that miss, then crawls and exports clean CSV, JSON or XLSX. 700+ tests.

`FastAPI` `PostgreSQL` `LiteLLM` `Playwright` `React`

<br clear="right">

<a href="https://github.com/Sina-Amare/rubric-eval"><img align="right" width="340" vspace="8" src="assets/rubriceval.webp" alt="RubricEval result: an accept verdict with a score per criterion and the cited lines of code"></a>

### [RubricEval](https://github.com/Sina-Amare/rubric-eval)

Code review by rubric, made reproducible. The LLM grades one criterion at a time and has to cite the code; every citation is checked against the real file, and a plain function makes the accept, review or reject call.

`FastAPI` `SQLAlchemy` `LiteLLM` `Next.js`

<br clear="right">

<a href="https://github.com/Sina-Amare/aigram"><img align="right" width="340" vspace="8" src="assets/aigram.webp" alt="Aigram: a Telegram conversation on the left and a side panel with AI results on the right"></a>

### [Aigram](https://github.com/Sina-Amare/aigram)

Your own Telegram account as a self-hosted, installable messenger, with an AI co-pilot in every chat: summarize, translate, ask, generate images, transcribe voice. AI output stays in a side panel until you choose to send it.

`Python` `Telethon` `FastAPI` `PWA`

<br clear="right">

<a href="https://github.com/Sina-Amare/promptamp"><img align="right" width="340" vspace="8" src="assets/promptamp.webp" alt="PromptAmp: two rough drafts, one in English and one in Persian, each beside the prompt it becomes"></a>

### [PromptAmp](https://github.com/Sina-Amare/promptamp)

A browser extension that turns a rough draft into an engineered prompt inside any text field, with your own API key. No backend, no telemetry. [Live on Firefox Add-ons.](https://addons.mozilla.org/firefox/addon/promptamp-ai-prompt-enhancer/)

`TypeScript` `WXT` `Manifest V3`

<br clear="right">

### Also

- Two private workplace agents, designed and built end to end: one turns social feeds into source-linked briefs, the other turns department data into reports a manager can correct. [How they work](https://sinaamareh.ir/projects)
- [Pooya Choob](https://github.com/Sina-Amare/pooya-workshop), a Persian portfolio site with its own admin panel for a cabinet-making workshop. [Live site](https://pooya-choob.vercel.app)

## How I build

- **The model proposes, code decides.** RubricEval's verdict comes from [a pure function](https://github.com/Sina-Amare/rubric-eval/blob/main/backend/app/engine/policy.py), never from the LLM.
- **Providers fail, so plan the next one.** My chatbot walks [a ladder of providers, models and keys](https://github.com/Sina-Amare/ai-portfolio/blob/main/lib/rag/providers.ts) until one answers.
- **Safe by default.** ScrapeGPT [checks every redirect and the address it really connected to](https://github.com/Sina-Amare/scrape-gpt/blob/main/app/services/url_validator.py), a guard against SSRF and DNS rebinding.
- **Rehearse the bad day.** PremShop's CI [deploys a broken image on purpose](https://github.com/Sina-Amare/premshop/blob/main/deploy/rehearse.sh) and proves the shop comes back by itself.

## Experience

**Mercor** · AI Training & Evaluation, contract · Apr 2026 – present<br>
Adversarial evaluation of frontier LLMs: I design tasks that strong models fail, each with a verified answer and a scoring rubric.

**Dekamond** · Software Developer · 2025, 6&nbsp;months<br>
Built LangGraph and RAG workflows behind FastAPI for Kaleri.ai, and cut LLM running costs by about 70% with routing, caching and prompt work.

**Arnikup** · Django Developer · 2024, 6&nbsp;months<br>
Built REST APIs for a food-delivery platform with Django REST Framework, PostgreSQL, Celery and Redis.

**Education**<br>
M.Sc. Software Engineering, Islamic Azad University, Science and Research Branch, 2025 – present<br>
B.Sc. Computer Science, University of Guilan, 2020 – 2024

## Stack

**Backend** &nbsp; Python, FastAPI, Django/DRF, Celery, SQLAlchemy, Alembic<br>
**AI / LLM** &nbsp; RAG, LangGraph, MCP, LiteLLM, LLM evaluation, multi-provider failover<br>
**Data and infra** &nbsp; PostgreSQL, Redis, Docker, Linux, GitHub Actions<br>
**Testing** &nbsp; pytest, Playwright, Vitest<br>
**Frontend** &nbsp; TypeScript, React, Next.js
