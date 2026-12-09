# Sergio Cisneros Camero

**Generative AI & LLM Engineering Lead** · AI Agents · RAG · LLMOps · Team & Delivery Management
Costa Rica · English & Spanish · [LinkedIn](https://linkedin.com/in/Sergio-Cisneros-Camero) · sergiocc1493@hotmail.com

I design, build and ship LLM-powered products, from the agent's prompt and tool design down to the server, the database and the deployment. I've spent 6+ years in applied AI, automation and enterprise IT, and I currently lead a Generative AI engineering team.

> **About this portfolio.** Most of my work runs in private, production codebases for employers and clients. This repository explains **what I built, how it's architected and the decisions behind it**, without publishing proprietary code, client names, credentials or internal infrastructure details. I'm happy to walk through any of it live in an interview.

---

## Featured projects

| # | Project | What it shows | Stack |
|---|---|---|---|
| 01 | ⭐ [AI data analyst agent](#01--ai-data-analyst-agent-for-small-businesses) | Chat with your sales data by text, voice, photo or spreadsheet; the AI plans and code computes; reports, Excel and formulas with confirm and undo | n8n, Claude API, Gemini, Google Drive/Sheets, PostgreSQL |
| 02 | [WhatsApp booking & customer-service agent](#02--whatsapp-booking--customer-service-agent) | Multi-tenant tool-using agent, human handoff, conversation summaries | Claude API (tool use, strict schemas, prompt caching), Node.js, WhatsApp Cloud API |
| 03 | [Document-intelligence onboarding agent](#03--document-intelligence-onboarding-agent) | Invoices, spreadsheets and menu photos → structured catalog, with tax-code classification | Claude API (vision, structured outputs), model routing, public tax catalog API |
| 04 | [Offline-first, real-time point of sale](#04--offline-first-real-time-point-of-sale) | Event-sourced sync across devices, roles and signed approvals, backups | Node.js 22, SQLite, Server-Sent Events, PWA, n8n |
| 05 | [Single sign-on app ecosystem & agent gateway](#05--single-sign-on-app-ecosystem--agent-gateway) | One account across several apps, secure reverse proxy for agents | Node.js, cookie-based SSO, strict CSP, Docker |
| 06 | [Parcel-locker logistics platform](#06--parcel-locker-logistics-platform) | Multi-tenant operations app with a customer portal | Node.js, SQLite, PWA, transactional email |
| 07 | ⭐ [Legal document-review agent](#07--legal-document-review-agent-long-document-rag-with-page-citations) | RAG over 1,500-page case files with page citations, a cheap-filter / strong-reader model cascade, timelines, deadlines and template building | Claude API (Files API, tool use), pdf-lib, Node.js |
| 08 | [Digital contracts & e-signature platform](#08--digital-contracts--e-signature-platform) | Templates, email OTP signing, cryptographic verification of certified digital signatures, signed PDFs | Node.js, SQLite, pdf-lib, PKI.js |
| 09 | [Real-estate listings marketplace](#09--real-estate-listings-marketplace) | Billing rules, moderation, 15 countries and currencies, AI translation with PII masking | Node.js, SQLite, Gemini API |
| 10 | [Workforce scheduling & time tracking](#10--workforce-scheduling--time-tracking-app) | Coverage by role and hour, labor-rule checks, clock-in links, field-sales approvals | Node.js, SQLite, PWA |
| 11 | [Websites & web development](#11--websites--web-development) | Bilingual company site, architecture firm redesigns, HLS video pipeline, e-commerce with tested pricing logic | HTML/CSS/JS, Python, FFmpeg, nginx, Docker |
| 12 | [Business automation with n8n](#12--business-automation-with-n8n) | Leads, Drive file structures, accounting, sales metrics, DMARC monitoring, backups and alerts | n8n, Google Workspace APIs, Gmail |
| 13 | [Enterprise Generative AI case studies](#13--enterprise-generative-ai-case-studies) | Multi-agent orchestration, RAG, LLMOps, AI governance at scale | Azure OpenAI, Azure AI Foundry, Semantic Kernel, n8n, Kubernetes |

---

## What I work with

- **Generative AI & LLMs:** LLM application development, prompt engineering, tool use and function calling, structured outputs, multi-agent architectures, RAG, fine-tuning and evaluation, LLMOps
- **AI platforms:** Claude API, OpenAI API, Azure OpenAI, Gemini API, Azure AI Foundry, LangChain, LangGraph, Semantic Kernel, n8n, Claude Code, Codex
- **Backend & data:** Node.js, REST APIs, Server-Sent Events, SQLite, PostgreSQL, event sourcing, webhooks, PDF generation, PKI and digital signatures
- **Front-end & web:** HTML, CSS, JavaScript (no-framework SPAs and PWAs), responsive and accessible UI, i18n (ES/EN), adaptive video streaming (FFmpeg, HLS), Python scripting, unit testing
- **Automation:** n8n (100+ node workflows), Google Workspace APIs (Drive, Sheets, Calendar, Gmail), Discord and WhatsApp integrations
- **Cloud & DevOps:** Docker, Kubernetes, CI/CD, Microsoft Azure, VPS deployments, nginx, DNS and email authentication (DMARC), automated backups
- **Infrastructure:** Windows Server, Hyper-V, VMware vSphere, PowerShell, Linux, CCNA networking, server backup and recovery
- **Security & governance:** Responsible AI, PII redaction, role-based access, signed authorizations, CSP hardening, MFA and IAM
- **Leadership:** leading and mentoring AI teams, architecture and design reviews, delivery prioritization, stakeholder management

## How I build AI products

1. **The model decides, the code enforces.** Agents get a few narrow tools with strict schemas, and the server validates every action again, including roles, permissions and business rules.
2. **Humans stay in the loop.** Agents hand off to a person on complaints, payments or anything outside their knowledge, and nothing is saved without a person confirming it.
3. **Right model for each step.** A fast, cheap model handles classification and short conversations, and a stronger model handles vision and long documents. Prompt caching keeps the cost per conversation low.
4. **The AI plans, code calculates.** In data work, the model turns the question into a plan, and every number comes from deterministic code.
5. **Grounded, never invented.** Agents only offer times, prices and codes that came back from a tool or an official catalog.
6. **Production basics from day one.** That means offline support, idempotent writes, daily tested backups, secrets kept out of code and per-tenant data isolation.

## Experience (summary)

- **Generative AI Engineering Lead**, Brilliant Directories (2025 to present): I lead a team of 5 LLM developers and AI engineers. AI support agents and automation cut recurring support tickets by about 60%.
- **Microsoft Relationship Manager / Support Escalation Manager**, Tek Experts for Microsoft (2024–2025): I handled 100+ enterprise and government accounts with 100% SLA compliance.
- **Senior IT Systems Administrator, AI & Automation**, Arksoft for Del Monte Fresh Produce (2020–2024): I modernized the global service desk with Azure OpenAI, LLM triage and RAG.

## Certifications

Cisco AI Technical Practitioner (AITECH) and AI Business Practitioner (AIBIZ), 2026 · Agentic AI Architecture and Chief AI Officer training, 2026 · CCNA Routing & Switching · Microsoft Power Platform, Copilot and Azure fundamentals

---

# Projects

## 01 · AI data analyst agent for small businesses

**Role:** design and implementation · **Status:** in production · **Year:** 2026
**Stack:** n8n, Claude API, Gemini, Google Drive / Sheets APIs, PostgreSQL, Node.js chat bot, Docker

### The problem
Small business owners keep their sales and purchases in spreadsheets and receipts, but they have no analyst. They want to ask *"what sold the most last month?"* and get a correct answer, a chart and a file, from the chat app they already use.

### What I built
A conversational data analyst that customers message by **text, voice note, receipt photo, Excel/CSV file or Google Sheets link**. It replies with an answer, a **visual report** and/or a **generated Excel file** in the customer's own Drive.

**Core principle: the AI never does the math.** The model turns the question into a structured analysis plan and writes the final answer, and **every number comes from deterministic code**. Reports can only show figures that the code calculated.

#### Capabilities
- **Business analysis:** rankings, totals, trends over time and period-over-period comparisons, by product, category, customer or supplier.
- **Multimodal input:** speech-to-text for voice notes and a vision model for receipts, cross-checked against the printed totals.
- **Messy real-world spreadsheets:** it handles multiple tabs, misplaced headers and unfamiliar column names. It learns each customer's file format once and reuses it without AI.
- **Actions with a human in the loop:** it can propose and write formulas in the customer's sheet only after **explicit confirmation**, never over existing data, with automatic rollback on errors and a one-step **undo**.
- **Per-customer context:** each customer connects their own Drive, and the assistant keeps a short conversational memory per channel.

### Architecture (high level)
```mermaid
flowchart LR
  U[Customer in chat: text / voice / photo / file] --> I[Input processing: speech-to-text, vision, file reading]
  I --> P[LLM: question → analysis plan]
  P --> C[Deterministic calculations]
  C --> O[Answer + visual report + Excel]
  U -->|formula request| A[Propose → confirm → write → verify → undo]
  M[(Memory & per-customer settings)] <--> I & A
  O --> U
```

### Engineering decisions
- **Plan-then-compute** removes LLM arithmetic errors, the main risk in AI data analysis.
- **The LLM proposes, the code validates:** plans, column mappings, report content and formulas are all checked before anything is used.
- **Learn once, then run without AI**, for lower cost and consistent results.
- **Safe by default:** confirmation before any write, rollback and graceful degradation when a service fails.
- **Right model per task:** one provider for reasoning, vision and writing, and another for audio transcription.

### Skills shown
AI agents · data analysis and visualization · NLP to structured queries · document intelligence · human-in-the-loop · rules and decision logic · n8n orchestration · Google APIs · PostgreSQL

---

## 02 · WhatsApp booking & customer-service agent

**Role:** design and implementation (agent, tools, backend) · **Status:** in production · **Year:** 2026

### The problem
Small businesses such as salons, clinics and restaurants lose customers because nobody answers WhatsApp quickly. They needed an assistant that answers questions, books, checks and cancels appointments or table reservations, and knows when to bring in a human.

### What I built
A **single multi-tenant agent** that serves many businesses. In each conversation it receives the profile of **one** business (services, hours, prices, policies) and can only use that business's tools.

- **Operating modes per business:** appointments, information only, both, or restaurant (table reservations with party size).
- **Tools with strict JSON schemas:** check availability, book, list my bookings, cancel, save contact, check loyalty points and hand off to a person.
- **Grounding rule:** the agent never offers a time slot that didn't come back from the availability tool.
- **Human-in-the-loop:** complaints, payments, orders or anything the profile doesn't answer trigger a handoff to staff with a short reason.
- **Conversation summaries for the owner:** a forced tool call extracts a summary, the confirmed agreements (bookings, prices, quantities) and pending items.
- **Privacy by design:** the agent only reveals bookings and points that belong to the person writing, identified by their WhatsApp number.

### Architecture
```mermaid
flowchart LR
  C[Customer on WhatsApp] -->|webhook, signature verified| S[Node.js server]
  S --> A[Agent loop]
  A -->|system prompt + cached business profile| M[LLM]
  M -->|tool calls| T{Business tools}
  T --> D[(Agenda / clients / loyalty DB)]
  T -->|handoff| O[Owner panel]
  A -->|reply| C
  A -->|end of chat: forced tool call| R[Summary + agreements] --> O
```

### Engineering decisions
- **Prompt caching:** the business profile and the tool list sit in a cached prefix with a fixed tool order, so repeated turns are cheaper and faster.
- **Model choice:** a small, fast model by default for short tool-driven conversations. It's configurable per deployment, with a fallback for larger models.
- **Strict tool schemas** (`additionalProperties: false`, every field required) cut malformed calls to near zero.
- **Every tool call is validated again on the server** (dates, open slots, ownership of the booking). The model proposes, and the server decides.
- **Inbound webhooks are verified** with an HMAC signature before anything is processed.

### Skills shown
AI agents · tool use and function calling · prompt engineering · multi-tenant design · human-in-the-loop · rules and decision logic · LLM cost optimization

---

## 03 · Document-intelligence onboarding agent

**Role:** design and implementation · **Status:** in production · **Year:** 2026

### The problem
Setting up a point of sale means typing in hundreds of products, and in Costa Rica each product also needs its **CABYS** code (the official tax classification) for electronic invoicing. Businesses already have that data scattered across old Excel exports, supplier invoices (PDF or photos) and printed menus.

### What I built
An assistant that **reads whatever the business already has** and turns it into a clean product list to review:

- **Inputs:** Excel/CSV from a previous system, supplier invoices as PDFs or phone photos, price lists and photos of a menu.
- **Document understanding:** it detects the type of document (invoice, price list, inventory count, menu) and applies the right rules. For example, invoice lines become *cost per unit*, and a case of 12 is converted to units.
- **Spreadsheet mapping:** for spreadsheets, a fast model only looks at a sample to work out which column is name, code, price, cost, quantity and category, and whether prices include VAT. Then code parses every row deterministically.
- **Tax-code classification in two steps:**
  1. A model turns each product into a generic search term ("Coca-Cola 600 ml" → "soft drink").
  2. The public government catalog is searched, and the model **picks only among the returned candidates**, or none. It never invents a code.
- **Human-in-the-loop:** nothing is saved automatically. The person reviews, edits and confirms.

### Architecture
```mermaid
flowchart LR
  U[Upload: xlsx / csv / pdf / photo] --> K{Type?}
  K -->|spreadsheet| F[Fast model: map columns on a sample] --> P[Deterministic parser]
  K -->|pdf / image| V[Vision model + JSON schema] --> P2[Products]
  P --> L[Product list]
  P2 --> L
  L --> G[Fast model: generic term] --> CAT[(Public tax catalog API)]
  CAT --> E[Fast model: choose among candidates] --> R[Review screen]
  R -->|person confirms| DB[(Menu / inventory)]
```

### Engineering decisions
- **Structured outputs everywhere:** every model call returns JSON that matches a strict schema, so there's no free-text parsing.
- **Model routing for cost:** a small model handles column mapping and classification, and a stronger vision model reads invoices and photos.
- **Retrieval before generation** for tax codes, so the model only chooses among real catalog entries.
- **Clear failure modes:** refusals, truncated output and unreadable files each give the user a specific, actionable message.

### Skills shown
Document intelligence · OCR and vision LLMs · NLP classification · retrieval-grounded selection · structured outputs · model routing and cost optimization · human-in-the-loop

---

## 04 · Offline-first, real-time point of sale

**Role:** product and engineering · **Status:** in production · **Year:** 2026

### The problem
Small restaurants work on cheap tablets with unreliable internet. Orders taken at a table have to reach the kitchen and the cashier instantly, and nothing can be lost when the connection drops.

### What I built
An installable web app (PWA) for waiters, kitchen, cashier and owner, backed by a small Node.js server with **no external runtime dependencies** (built-in SQLite).

- **Event-sourced sync:** everything that happens (open a table, add a dish, send to the kitchen, void, charge, refund, inventory entry) is an immutable **movement** with an ID created on the device. The server stores movements in order, ignores duplicates and pushes new ones to every device of that business over **Server-Sent Events**. Each device rebuilds tables, kitchen tickets and the day's sales from those movements.
- **Order-independent states:** dish and ticket states only move forward, so movements from different devices can arrive in any order and still converge.
- **Offline first:** unsent movements and the last state are kept on the device, and the app keeps working and syncs when the connection returns.
- **Roles and approvals:** staff sign in with a PIN, and every movement is checked against the person's role. Voids and refunds need a **signed, short-lived admin authorization** and an open cash shift.
- **Inventory from recipes:** each sale subtracts its recipe (and the recipe of each chosen option), but only for ingredients the business actually tracks.
- **Reporting:** sales, dishes sold and voids across a date range, exported to Excel.
- **Backups:** daily database snapshots. An **n8n workflow** copies them off the server every night, and restore is documented and tested.

### Architecture
```mermaid
flowchart LR
  subgraph Devices
    W[Waiter tablet] & K[Kitchen screen] & C[Cashier]
  end
  W & K & C -->|batched movements, idempotent| S[Node.js API]
  S --> DB[(SQLite: movements, menu, stock)]
  S -->|Server-Sent Events| W & K & C
  N[n8n schedule] -->|token-protected download| S
  N --> B[(Off-site backups)]
```

### Skills shown
Backend and API design · event sourcing · real-time sync · offline-first PWA · role-based access control · data integrity · backup and recovery · technical product ownership

---

## 05 · Single sign-on app ecosystem & agent gateway

**Role:** architecture and implementation · **Status:** in production · **Year:** 2026

### The problem
A growing family of business apps (point of sale, contracts, logistics, AI agents) needed **one account and one sign-in** across all of them. The AI agents also had to be reachable on their own.

### What I built
- **Central account service:** users, businesses, staff and devices are managed in one place, and every app relies on it for sign-in (including Google sign-in).
- **Shared-device access:** tablets are paired to a business, and staff enter with a personal PIN.
- **Agent gateway:** a lightweight entry point that gives customers a standalone chat with their AI agents, while keeping the backend apps private.
- **Security-first delivery:** hardened HTTP security policies, least-privilege access between services and secrets kept only in the deployment environment.

### Architecture (high level)
```mermaid
flowchart LR
  U[User] --> A1[App: POS] & A2[App: Contracts] & A3[App: Logistics] & G[Agent gateway]
  A1 & A2 & A3 & G -->|sign-in & session| ACC[Central account service]
```

### Skills shown
System architecture · authentication and SSO · API gateway design · web security · Docker deployments · multi-app product design

---

## 06 · Parcel-locker logistics platform

**Role:** product and engineering · **Status:** built and deployed · **Year:** 2026

### The problem
Local courier businesses give customers a US mailbox address, receive their packages and deliver them in Costa Rica. Most track this in spreadsheets and WhatsApp.

### What I built
A multi-tenant web app with three faces:

- **Business panel:**
  - Receive packages one by one or in bulk from the courier's CSV, and assign them to a customer's locker by label or by the customer's pre-alert.
  - Keep an inbox for unclaimed packages and a status history, with **email notifications** on each change.
  - Calculate charges (freight per pound using **volumetric weight**, taxes, handling), mark payments and record delivery with a signature or photo.
- **Customer page:** shows their address, packages with history and balance, and a form to pre-alert purchases with the invoice.
- **Public sign-up:** customers open their own locker and get their address by email.

Built on the same SSO account as the rest of the ecosystem, with Node.js and built-in SQLite, installable as a PWA, bilingual, with QR codes for packages.

### Skills shown
Domain modeling · multi-tenant SaaS · CSV ingestion · pricing rules engine · transactional notifications · end-to-end product delivery

---

## 07 · Legal document-review agent (long-document RAG with page citations)

**Role:** design and implementation · **Status:** in production · **Year:** 2026
**Stack:** Claude API (Files API, tool use), pdf-lib, Node.js

### The problem
Lawyers work with case files of dozens of documents and thousands of pages, many of them scans and images. They need to find answers fast, **and every answer must be verifiable** down to the exact page.

### What I built
An assistant where a lawyer uploads the documents of a case and asks questions in plain language. **Every answer cites the document and the page**, and one click opens that page.

- **Scale:** case files of up to 40 documents with up to 1,500 pages each, including scans and photos. Images are converted to PDF pages automatically.
- **Two-stage retrieval for cost and accuracy:**
  1. Each document is split into small page blocks and uploaded **once**.
  2. A **fast, cheap model scans every block in parallel** and flags the pages that might answer the question.
  3. A **stronger model reads only those pages** in depth and answers with citations.
- **More tools for the case file:**
  - **Timeline:** dated facts are extracted from every block, then merged, de-duplicated and ranked by relevance to the case, each with its page.
  - **Tabular review:** one row per document, one column per question the lawyer defines ("date", "who signs", "does it mention X?"), with a page citation in every cell.
  - **Deadline finder:** the model finds deadlines and starting events, but **code calculates the due date** (business days, weekends and national holidays). It's always a proposal for the lawyer to confirm.
  - **Draft letters and filings** based on the case file.
- **AI template builder:** a lawyer uploads a contract they already use (PDF, Word or text), and the model turns it into a reusable template. The parts that change become fields, the parties are identified and clauses are numbered. Nothing is saved until the lawyer reviews it.
- **Privacy and cost control:** a separate API key to track spend, and uploaded files are deleted from the provider with retry on failure.

### Architecture
```mermaid
flowchart LR
  D[Case documents: PDF / scans / photos] --> S[Split into page blocks] --> F[(Uploaded once to the model's file store)]
  Q[Lawyer's question] --> H[Fast model, in parallel: flag candidate pages per block]
  F --> H --> P[Selected pages only] --> A[Strong model: answer with document + page citations]
  A --> UI[Answer with clickable page links]
```

### Engineering decisions
- **Cheap filter, expensive reader:** block size is tuned so each filter call stays under the cheapest pricing tier, and the strong model gets a limited page budget per question.
- **Citations are mandatory**, which builds trust in a high-stakes field.
- **Code owns legal date math.** Business-day and holiday rules are deterministic, so the LLM never computes deadlines.
- **The lawyer stays in the loop:** timelines, deadlines, templates and drafts are always presented as drafts to review.

### Skills shown
Retrieval-Augmented Generation · long-document processing · multimodal (scanned PDFs) · cost-optimized model cascades · structured extraction · human-in-the-loop · domain-specific AI (legal)

---

## 08 · Digital contracts & e-signature platform

**Role:** product and engineering · **Status:** in production · **Year:** 2026
**Stack:** Node.js 22, SQLite, pdf-lib, PKI.js / ASN.1, transactional email, PWA

### The problem
Simple contracts between private parties (rentals, loans, services, sales) are usually copied from old Word files, printed, signed by hand and lost. People need to fill in a contract, send it, sign it and keep a valid PDF.

### What I built
A web app to **fill in a contract template → send a link → both parties sign → download the signed PDF**, with three ways to sign:

1. **On-screen signature:** remote signers verify their identity with a **one-time code sent by email** (expires, with limited attempts and rate limits). The server also checks that the signer's ID number matches the contract.
2. **Certified digital signature:** each party signs the generated PDF with their national digital-signature certificate and uploads it. The server **verifies the signature cryptographically**:
   - the uploaded file is the original plus a new signature;
   - the signature is valid and covers the entire document;
   - the page text didn't change;
   - the certificate chains to the national root certificates, and the signer is identified.
3. **Handwritten on paper:** photos or scans of the signed original are merged into one PDF and sent to both parties.

**Extras:**
- **Anonymous first use:** each browser gets a secret key (only its hash is stored), and its contracts move into the account when the person signs up.
- **Clear permissions:** only the contract's creator can edit, send, revert or delete it.
- **Payment schedule PDF** for loans and installments, generated from the same calculation module the page uses, so the numbers always match.
- **Integrated legal AI** (see project 07) and **AI template creation**.
- **Daily backups** sent off-site by an n8n workflow.

### Skills shown
PKI and digital signatures (CMS/PDF signatures, certificate chains) · PDF generation and manipulation · identity verification (OTP) · security and abuse controls · product design for non-technical users

---

## 09 · Real-estate listings marketplace

**Role:** product and engineering · **Status:** first version deployed · **Year:** 2026
**Stack:** Node.js 22, SQLite, Gemini API (translation), transactional email, PWA

### What I built
A directory of properties for sale and rent. Buyers filter listings and contact the advertiser on WhatsApp, and advertisers manage everything from their own panel.

- **Public site:** search with filters, a page per listing, a page per advertiser, reporting of abusive listings, and terms of use (ES/EN).
- **Advertiser panel:** listings, photos, statistics, profile and requests for a **verified badge**.
- **Monetization rules engine:** a free first listing for a limited time, a one-time fee per property afterwards and monthly plans with a dedicated page. Listings must be **re-confirmed as available periodically** or they expire.
- **Lifecycle emails:** listing about to expire, expired or unconfirmed, consolidated into one email per person.
- **Moderation console:** approve verifications, handle reports, remove listings and suspend accounts.
- **Internationalization:** 15 countries and 15 currencies per listing, with a bilingual interface.
- **Automatic AI translation with privacy safeguards:** titles and descriptions are translated once and cached, with a button to see the original. Before any text is sent to a free-tier model, **emails, phone numbers and links are masked**, and data from jurisdictions with stricter rules isn't sent at all.

### Skills shown
Marketplace product design · pricing and billing rules · trust and safety (verification, reports, moderation) · i18n and multi-currency · privacy-aware LLM usage (PII masking)

---

## 10 · Workforce scheduling & time-tracking app

**Role:** product and engineering · **Status:** in production · **Year:** 2026
**Stack:** Node.js 22, SQLite, PWA

### What I built
Shift scheduling and attendance for small businesses, part of the same single-sign-on ecosystem.

- **Manager panel:** day and week calendar, **coverage by role and hour** (how many people each position needs and how many are scheduled), and **warnings based on labor rules** (working-hour limits) for the manager to review. Managers compare the plan with actual clock-ins, publish a week and copy it to the next one.
- **Employee page without an account:** each person gets a private link to see only their published shifts and clock in and out. **Only a hash of the link is stored.**
- **Field-sales mode** for businesses with mobile staff: each person opens a work period with the starting mileage and closes it with the final mileage and fuel. The office approves or returns it and exports it to Excel.

### Skills shown
Scheduling and coverage logic · rules engines (labor regulations) · privacy-preserving access links · role-based workflows with approvals · data export

---

## 11 · Websites & web development

Client and company websites, built **from scratch without frameworks** (HTML, CSS and JavaScript), containerized and served by nginx. Client names and live links are left out for confidentiality, and I can show them in an interview.

#### Bilingual company website (ES/EN)
- A landing page for an AI software company: products, services, process, industries and contact.
- Custom cursor, scroll animations, product tabs and animated product demos, all in plain JavaScript.
- **Strict Content-Security-Policy** (no inline or third-party scripts), compression, sitemap and robots, served by a tiny Node.js server.
- Prices are read live from the billing API, never hard-coded.
- Illustrated, animated scenes **generated with Python as SVG**.

#### Architecture firm website redesigns (2 concepts)
- Multi-page bilingual concepts for two architecture and construction firms: portfolio, studio, press and contact.
- Scroll-driven reveals (IntersectionObserver), accessibility details such as skip links, and lightweight custom JavaScript.
- Preview environments kept out of search engines (`noindex`, robots rules and the `X-Robots-Tag` header in nginx).

#### Adaptive video streaming pipeline
- A **Python + FFmpeg** script turns a firm's project films into **HLS adaptive streaming** at 1080p, 720p and 480p, with bitrate caps, 4-second segments and poster frames. It's idempotent, so it skips videos already processed.
- Served from our own nginx container, so videos play smoothly on any connection without third-party players.

#### E-commerce site for a 3D-printing shop
- Catalog with personalized products and a live name preview, cart, gift wrapping, shipping options and order tracking ("my orders").
- Local payment methods with **upload of the payment receipt** inside the checkout.
- **Pricing and delivery-date logic in a pure, stateless module with unit tests** (`node:test`). It handles integer currency math, deposits and holiday-aware ship dates.
- Mobile-first responsive fixes (sticky header and promo banner).

#### Interactive branded quizzes
- Self-contained quiz pages with the company's visual identity, deployed as static containers.

### Skills shown
Front-end development (HTML/CSS/JS) · responsive and accessible UI · i18n · web performance · web security headers · video encoding and streaming (FFmpeg, HLS) · Python scripting · unit testing · Docker and nginx

---

## 12 · Business automation with n8n

**Role:** design and implementation · **Year:** 2026

Production workflows that connect the company's apps with Google Workspace and email:

- **Lead capture:** form → Google Sheets → personalized quote email to qualifying leads, plus a daily de-duplicated lead report.
- **Client files in Drive:** each new client case automatically gets a folder with one subfolder per project stage, plus file upload and listing from the apps.
- **Accounting:** monthly folders for received invoices, created and read on demand by the admin app, with access limited to the allowed folders.
- **Sales metrics:** recurring revenue, monthly collections, free trials, branches and complimentary accounts, calculated in code nodes and sent back to the admin dashboard.
- **Calendar sync:** appointments created and deleted in Google Calendar from the app's agenda.
- **Email deliverability monitoring:** a weekly summary of DMARC reports that explains in plain language which emails failed, where they came from and what to do.
- **Nightly off-site backups** of every app's database, with **designed error-alert emails** whenever any workflow fails.

### Skills shown
Workflow automation · Google Drive, Sheets, Calendar and Gmail APIs · webhooks and internal APIs · email authentication (DMARC) · monitoring and alerting · backup operations

---

## 13 · Enterprise Generative AI case studies

Work done as an employee or consultant. Descriptions stay at the level shown on my CV, with no proprietary details.

### Brilliant Directories, SaaS website platform (2025 to present)
**Role:** Generative AI Engineering Lead, managing a team of 5 LLM developers and AI engineers.

- **Multi-agent architecture:** an n8n orchestrator routes each request by its trigger to specialized agents (Senior Data Specialist, Data Strategist, UX/UI Visualization Expert) for client web projects. It picks the best model per task (OpenAI, Claude, Gemini) and returns 5 output types.
- **WhatsApp and web support agents:** they answer questions, book appointments and qualify leads (n8n, Claude API, CRM), backed by a RAG chatbot over the platform knowledge base. Level 1 and 2 triage resolves about 80% of design and how-to questions without a human.
- **LLMOps:** prompt versioning, automated evaluation, and monitoring of quality, latency and cost on Azure AI Foundry. CI/CD deploys the agents to Docker and Kubernetes.
- **Fine-tuning:** a model fine-tuned on support conversations to improve accuracy and tone, benchmarked against the base model.
- **Impact:** about 60% fewer recurring support tickets across 50+ client implementations.

### Arksoft, consultant for Del Monte Fresh Produce (2020–2024)
**Role:** Senior IT Systems Administrator, AI & Automation, owning the client's global IT account.

- **Service desk AI evolution:** a Teams virtual agent for FAQs, password resets and account unlocks with automatic ticket classification and routing (Power Virtual Agents, QnA Maker, AI Builder), later upgraded to Generative AI for LLM triage, response drafting and Level 2 escalation summaries.
- **Enterprise RAG assistant:** Azure OpenAI with Azure AI Search over service desk documentation, using hybrid search and source citations.
- **AI governance layer:** Semantic Kernel orchestration with PII redaction, content filtering, role-based access and audit logging.
- **Infrastructure:** Windows Server, Hyper-V and VMware environments, including server backup and recovery. Identity automation covered 500+ users, with MFA across 10+ systems.

---

