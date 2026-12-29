# LegalBot CPA — AI Legal Assistant for the Consumer Protection Act, 2019

> **RAG-powered legal information assistant for Indian consumer law.**
> LegalBot CPA answers questions about the **Consumer Protection Act, 2019 (CPA 2019)** in plain language, grounded in the Act's official text, with citations to specific sections.

---

## Table of Contents

1. [What is LegalBot CPA?](#what-is-legalbot-cpa)
2. [Scope: What It Covers and What It Does Not](#scope-what-it-covers-and-what-it-does-not)
3. [Types of Queries It Works On](#types-of-queries-it-works-on)
4. [Example Queries](#example-queries)
5. [Key Features](#key-features)
6. [Architecture](#architecture)
7. [How a Chat Request Flows](#how-a-chat-request-flows)
8. [Knowledge Base and Retrieval](#knowledge-base-and-retrieval)
9. [LLM Providers and Failover](#llm-providers-and-failover)
10. [Tech Stack](#tech-stack)
11. [Project Structure](#project-structure)
12. [API Reference](#api-reference)
13. [Environment Variables](#environment-variables)
14. [Running the Project](#running-the-project)
15. [Testing and Evaluation](#testing-and-evaluation)
16. [Known Limitations](#known-limitations)
17. [Disclaimer](#disclaimer)

---

## What is LegalBot CPA?

**LegalBot CPA** is a full-stack legal assistant chatbot that helps ordinary consumers understand their rights and options under the **Consumer Protection Act, 2019** of India. It is built around **Retrieval-Augmented Generation (RAG)**:

- A curated, statute-backed knowledge base of the CPA 2019 is stored in a vector database.
- When a user asks a question, the system retrieves the most relevant statutory provisions and knowledge cards.
- A large language model (LLM) writes an answer **strictly grounded in the retrieved material**, with section citations.
- Answers distinguish **verbatim statutory text (PART A)** from **interpretive/explanatory material (PART B)**, so summaries are never presented as the words of the Act.
- If the retrieved material does not establish a point (for example, a fee amount or a prescribed threshold), the assistant is instructed to say so instead of inventing it.

The project includes:

- **Chat interface** with streaming responses (SSE), source cards, quick replies, copy and text-to-speech.
- **Three workflows** based on user intent: general legal information, personal case guidance, and document drafting.
- **Multi-turn case memory** so follow-up questions in a consumer dispute build on earlier facts.
- **Guided intake wizard** that collects complaint details and sends them as a chat message.
- **Legal calculators** for limitation period and pecuniary jurisdiction.
- **User accounts** (JWT authentication) and **persistent conversation history** in PostgreSQL.
- **Multi-provider LLM failover** between Groq and Google Gemini.

---

## Scope: What It Covers and What It Does Not

### In scope — the single source of law

**The Consumer Protection Act, 2019 (India), as enacted.** Everything the assistant states as law must be supported by retrieved material from this Act.

The assistant is designed to handle:

- Definitions, rights, obligations, procedures, remedies, penalties, offences, timelines, jurisdiction, evidence, exceptions, and product liability **as provided in the CPA 2019**.
- Real-world consumer problems described in everyday language (defective products, poor service, warranty refusal, non-delivery, refund denial, overcharging, misleading advertisements, unfair contract terms, etc.).
- Follow-up questions on the same dispute, using conversation history as case memory.

### Out of scope / not supported

| Area | Behaviour |
|---|---|
| **Other Indian laws** — criminal (IPC/BNS), family, property, tenancy, labour, tax, company law, RTI, motor accidents, etc. | Not in the knowledge base. The assistant is instructed to answer only from CPA 2019 material. |
| **Consumer Protection Rules/Regulations 2020, notifications, amendments, court judgments, state rules** | Explicitly excluded. The assistant should state that this detail is outside its material instead of guessing. |
| **Prescribed values, fees, forms, portals** (e.g., current pecuniary limits, filing fees, e-filing steps) | Only the figures enacted in the Act are given (₹1 crore / ₹10 crore for jurisdiction), with a note that the Central Government may prescribe other values. Exact fees/forms/portal details are not invented. |
| **Non-legal queries** — coding, general chat, essays, translation, news, medical, financial advice | Not the purpose of the bot. Retrieval may return no relevant cards and the answer is flagged low-confidence/out-of-scope. |
| **Other countries / jurisdictions** | Only Indian CPA 2019 is covered. |
| **Live/current information or web browsing** | No web access; knowledge comes from the bundled dataset. |
| **PDF/DOCX document generation or e-filing** | Not implemented. Drafts are returned as chat text only. |
| **Formal legal representation** | It provides legal information for educational purposes, not legal advice from a lawyer. |

> **Out-of-scope detection:** If retrieval returns zero results, the assistant message is flagged `is_out_of_scope`. If results exist but none are usable as answer context, it is flagged `is_low_confidence`. The UI displays these states.

---

## Types of Queries It Works On

LegalBot classifies every message into one of **three intents** — `GENERAL`, `CASE`, or `DOCUMENT` — and routes it to a dedicated workflow. The classifier uses the fast LLM tier with a deterministic heuristic fallback if providers are unavailable.

### 1. `GENERAL` — Legal information, definitions, rights, eligibility

The user wants to **understand the law** rather than resolve a specific dispute. This includes:

- **Definitions and concepts**
  - What is a "consumer"? (`Section 2(7)`)
  - What is a "defect" vs "deficiency in service"? (`Sections 2(10)`, `2(11)`)
  - What is "express warranty"? (`Section 2(20)`)
  - What is an "unfair trade practice"? (`Section 2(47)`)
  - What is "product liability"? (`Sections 82–87`)
  - What is a "restrictive trade practice", "unfair contract", "harm", "manufacturer", "product seller"?
- **Rights and protections**
  - Consumer rights under the Act
  - Rights against defective goods or deficient services
  - Protection against misleading advertisements and unfair contract terms
- **Eligibility / status questions** (even when the user mentions a personal situation to illustrate)
  - "Am I a consumer if I received a product as a gift?"
  - "Can a person buying goods for commercial purpose file a complaint?"
  - "Does the Act apply to online purchases?"
- **Procedure and framework in the abstract**
  - Who can file a complaint? (`Section 35`)
  - Where can a complaint be filed? (`Sections 34 / 47 / 58`)
  - What is the limitation period? (`Section 69` — two years)
  - How does the complaint mechanism work?
  - What remedies can a Commission order? (`Section 39`)
  - What penalties/offences exist under the Act?
  - How do appeals work?
- **Section-specific questions**
  - "Explain Section 2(47)."
  - "What does Section 39 provide?"
  - "What is the difference between Sections 34, 47 and 58?"

**How it answers:** a leaner structure — **Short answer → Why (statutory meaning + plain explanation) → The law behind this → What you can do now (only if relevant) → Important (only if needed)**. It cites only the defining/governing provision(s), not every retrieved chunk.

### 2. `CASE` — Personal consumer disputes and follow-ups

The user describes **their own consumer problem** or asks what to do about it. Examples of situations covered:

- **Defective goods** — product stopped working, damaged on arrival, faulty, wrong specifications, failed within warranty.
- **Deficiency in service** — poor repair, bad service, service provider cheated or delayed, technician damaged the product.
- **Warranty disputes** — manufacturer/seller refuses warranty, claims shorter warranty period, denies coverage.
- **Non-delivery / refund issues** — advance paid and product never delivered, refund denied or delayed, seller not responding.
- **Unfair trade practices** — overcharging above MRP/displayed price, misleading advertisement, hidden charges.
- **Unfair contract terms** — one-sided terms imposed on the consumer.
- **E-commerce / marketplace disputes** — seller or platform refuses return/replacement/refund.
- **Product liability** — only when the facts establish the statutory conditions (harm, manufacturing defect, defective service, failure to conform to express warranty, etc.); ordinary warranty disputes are **not** automatically treated as product-liability cases.
- **Follow-up questions on the same dispute**, such as:
  - "What can I do now?"
  - "What should be my next step?"
  - "Where should I file my complaint?"
  - "Can I approach the Consumer Commission?"
  - "I already contacted the seller and have dated messages — what next?"
  - "I want a refund/replacement/compensation."

**How it answers:**

1. Loads conversation history as **case memory**.
2. Runs the **information checker** and **retrieval-query generator** in parallel.
3. If the message is too short/greeting, asks the next missing detail from the guided requirement list (product/service, issue, seller, purchase date, relief sought, invoice, communication with seller). Longer substantive messages bypass the questionnaire and go straight to retrieval.
4. Retrieves relevant CPA 2019 provisions and drafts a grounded answer.
5. Uses the case-answer structure: **Short answer → Why (Facts / Law / Application / Conclusion) → What you can do now → The law behind this → Important (when needed)**.
6. Follows anti-repetition rules: if the user already contacted the seller, has dated messages, sent a notice, or filed a complaint, it does not tell them to do the same thing again.
7. Distinguishes parties (seller vs manufacturer vs service provider) and does not automatically assign liability.
8. Uses cautious language ("may", "could", "if established") and does not guarantee outcomes.

**Same-case rule:** a short follow-up is treated as an update to the existing case, not a fresh question. For example, after describing a washing-machine warranty refusal, "I have written to the seller and have dated messages — what now?" stays a `CASE` and answers the next-step/procedure question using the earlier facts.

### 3. `DOCUMENT` — Drafting requests

Triggered when the user explicitly asks to **draft, write, prepare, generate, create, compose, or type** a document such as a legal notice, complaint, reply, representation, etc.

Supported document templates:

| Template | Purpose |
|---|---|
| **Legal Notice under the CPA 2019** | Formal pre-litigation notice to seller/service provider demanding redress. |
| **Consumer Complaint to the District Commission** | Complaint format under Section 35 read with Section 34(1), with parties, jurisdiction, facts, defect/deficiency, limitation, relief sought under Section 39, and verification. |
| **Consumer Complaint Filing Checklist** | Pre-filing checks, documents to collect, drafting steps, and filing steps. Used as the fallback template when no specific document keywords match. |

**Strict drafting rules:**

- Uses **only facts the user provided** in the conversation.
- Missing facts become explicit placeholders: `[Placeholder — to be filled by user]`.
- Every legal ground must be supported by retrieved PART A statutory text; it will not invent sections.
- Formal register (not plain-language style).
- Ends with: *"This draft should be reviewed by a qualified legal professional before use."*
- Output is chat text only — **no PDF/DOCX download, no saved document record**.

### 4. Guided intake wizard (chat helper)

The "Guided intake" form collects up to **7 fields**:

| # | Field | Required |
|---|---|---|
| 1 | Product or Service | Yes |
| 2 | Issue / problem | Yes |
| 3 | Seller / service provider | Yes |
| 4 | Purchase date | Yes |
| 5 | Relief sought (refund, replacement, repair, compensation, etc.) | Yes |
| 6 | Invoice/receipt available? | No |
| 7 | Communication with seller so far? | No |

On completion, the answers are flattened into a single chat message (`"Here are the details of my consumer complaint: ... Please help me."`) and sent to the normal chat pipeline. It is a **message-composition helper**, not a separate persisted case record.

### 5. Calculators (structured inputs, not chat)

| Calculator | Input | Output |
|---|---|---|
| **Limitation period** (`Section 69`) | Date of cause of action (`YYYY-MM-DD`) | Deadline (2 years), days remaining/expired, note on condonation of delay under Section 69(2). |
| **Pecuniary jurisdiction** (`Sections 34 / 47 / 58`) | Value of goods/services paid as consideration (₹) | District Commission up to ₹1 crore; State Commission above ₹1 crore up to ₹10 crore; National Commission above ₹10 crore — using the figures **enacted in the Act**, plus a note that the Central Government may prescribe other values. |

> A penalty calculator mentioned in older project notes is **not implemented** in the current backend/frontend.

### 6. Out-of-scope / unsupported queries

These are **not** handled reliably and are outside the project's design:

- Questions about other Acts or areas of law (criminal, family, property, labour, etc.).
- Requests for court judgments, case-law outcomes, amendments, Rules 2020 details, filing fees, portal steps, or current notified thresholds.
- General-purpose tasks (coding, writing essays, translation, chit-chat).
- Queries about non-Indian jurisdictions.
- Questions requiring live web/current data.
- Requests for document files (PDF/DOCX) or e-filing.

---

## Example Queries

### Works well

| Type | Example |
|---|---|
| Definition | "What is a consumer under the Consumer Protection Act, 2019?" |
| Definition | "What is express warranty?" |
| Eligibility | "I got a phone as a gift — am I a consumer?" |
| Rights | "What are my rights if a product is defective?" |
| Procedure | "How do I file a consumer complaint?" |
| Procedure | "What is the limitation period for filing a complaint?" |
| Jurisdiction | "Which Commission hears a claim of ₹50 lakh?" |
| Case | "I bought a washing machine with a 2-year warranty; after 6 months the company says the warranty is only 6 months. What can I do?" |
| Case | "The seller delivered a damaged laptop and refuses to replace it." |
| Case | "An online seller took advance payment and never delivered the product." |
| Case follow-up | "I have already contacted the seller and have dated messages. What should I do now?" |
| Document | "Draft a legal notice for refusal of warranty." |
| Document | "Write my consumer complaint to the District Commission." |
| Document | "Generate a legal notice for non-delivery of goods." |
| Calculator | Limitation with date of refusal; jurisdiction with consideration value. |

### Not supported / outside scope

| Example | Reason |
|---|---|
| "What is the punishment for murder under BNS?" | Other law; only CPA 2019 is in scope. |
| "How do I get a divorce?" | Family law; out of scope. |
| "What is the current filing fee for a consumer complaint?" | Prescribed detail not in the Act text; assistant should say it is not established by available material. |
| "What did the Supreme Court say in case X?" | Judgments are outside the knowledge base. |
| "Write a Python script for my website." | Non-legal task. |
| "Give me a PDF of my complaint." | Document export is not implemented. |

---

## Key Features

- **Grounded RAG Q&A with citations** — answers cite specific CPA 2019 sections; source cards show the knowledge cards used.
- **PART A / PART B context split**
  - **PART A:** verbatim statutory text from the official Act (`v1-statute`).
  - **PART B:** interpretive knowledge cards and explanations.
  - PART A is authoritative; PART B is never presented as statutory wording.
- **Hybrid retrieval** — dense vector search + BM25 keyword search fused with Reciprocal Rank Fusion, plus concept routing and slot budgets to keep the top results balanced.
- **Case memory and follow-ups** — conversation history is passed to the model; follow-up questions update the same case.
- **Three intents and workflows** — `GENERAL`, `CASE`, `DOCUMENT`.
- **Guided intake wizard** — 7-question helper that composes a case message.
- **Two legal calculators** — limitation and pecuniary jurisdiction.
- **Streaming responses (SSE)** — status updates, token deltas, completion metadata, and error events; 15-second heartbeat; client disconnect aborts the LLM call.
- **Stop generation** — frontend can cancel an in-flight response.
- **Multi-provider LLM failover** — Groq ↔ Gemini with API-key rotation, cooldowns, retries, and fast/quality model tiers.
- **Authentication and persistence** — JWT auth (register/login/me), conversations and messages stored in PostgreSQL via Prisma.
- **Conversation management** — create, list, open, rename, delete; auto-recovery of an interrupted chat after refresh.
- **UI niceties** — copy answer, browser text-to-speech ("Listen"), source cards with review-status badges, quick replies, timestamps, elapsed wait time, disclaimer banner, error boundary.
- **Observability** — request IDs, per-request timing logs, startup service-status dashboard (DB / RAG / LLM / JWT / CORS).

---

## Architecture

```
┌──────────────────────────────┐
│  Frontend (React/Vite)       │  http://localhost:5173
│  Chat UI, Auth, Calculators  │
└──────────────┬───────────────┘
               │ HTTP + SSE (Bearer JWT, X-Session-Id)
               ▼
┌──────────────────────────────┐
│  Backend (Express/TS)        │  http://localhost:3000
│  Auth, Conversations,        │
│  Workflows, RAG orchestration│
│  Prompt building, LLM stream │
└───────┬──────────────┬───────┘
        │              │
        │ Prisma       │ POST /query
        ▼              ▼
┌──────────────┐  ┌────────────────────────────┐
│ PostgreSQL   │  │  RAG Service (FastAPI)     │  http://localhost:8000
│ Users,       │  │  Hybrid dense + BM25 RRF,  │
│ Conversations│  │  concept routing           │
│ Messages     │  └──────────────┬─────────────┘
└──────────────┘                 │
                                 ▼
                    ┌────────────────────────────┐
                    │  ChromaDB (local)          │
                    │  4,147 knowledge cards +   │
                    │  476 statute chunks        │
                    │  all-MiniLM-L6-v2 (384-d)  │
                    └────────────────────────────┘

        Backend also calls:  Groq / Google Gemini LLMs
```

### Ports

| Service | Port |
|---|---|
| Frontend (React/Vite) | `5173` |
| Backend (Express) | `3000` |
| RAG Service (FastAPI) | `8000` |
| PostgreSQL | via `DATABASE_URL` |

---

## How a Chat Request Flows

1. User sends a message in the frontend (`POST /messages` with `Authorization: Bearer <token>`).
2. Backend validates the request, checks conversation ownership, opens an SSE stream (`status`, `delta`, `done`, `error`).
3. **Intent classification** (fast LLM tier, heuristic fallback): `GENERAL`, `CASE`, or `DOCUMENT`.
4. **Workflow routing:**
   - `GENERAL` → save message → RAG retrieve → grounded answer.
   - `CASE` → save message → load history → information checker + retrieval-query generation in parallel → optionally ask a missing-detail question → RAG retrieve → grounded answer with case memory.
   - `DOCUMENT` → save message → select template (legal notice / complaint / checklist) → RAG retrieve → strict grounded draft.
5. **RAG retrieval:** backend calls `POST http://localhost:8000/query`; the RAG service performs hybrid search and returns ranked cards with metadata.
6. **Context formatting:** backend filters out search-only scaffolding (`alias`, `intent`, `relationship`) and unreviewed draft `example` cards; builds PART A (verbatim statute) + PART B (interpretive cards) with a budget.
7. **Answer generation:** LLM streams tokens; backend forwards them as SSE `delta` events. On completion, the assistant message is saved with cards used, confidence, review status, quick replies, disclaimer, and low-confidence/out-of-scope flags.
8. **Frontend rendering:** `BotMessageCard` shows the answer, source cards, quick replies, disclaimer, and actions (copy, listen).

---

## Knowledge Base and Retrieval

### Dataset (`legal-dataset/`)

- **V1 — statute (ground truth):** `276` verbatim subsection nodes from the Consumer Protection Act, 2019, each checksum-verified (SHA-256 of `official_text`).
  - Location: `legal-dataset/acts/consumer-protection-act-2019/final/v1-statute.jsonl`
- **V2 — knowledge cards:** `4,147` derived, reviewable cards across **16 concept types**:
  - **621 reviewed** (Tier A + Tier B) and **3,526 draft** (search-support artifacts: examples, intents, aliases, relationships).
  - Location: `legal-dataset/acts/consumer-protection-act-2019/final/v2-knowledge-cards.jsonl`

| Concept type | Count | Concept type | Count |
|---|---:|---|---:|
| intent | 1,820 | definition | 48 |
| example | 621 | authority | 38 |
| alias | 591 | right | 24 |
| relationship | 494 | penalty | 20 |
| obligation | 207 | timeline | 20 |
| procedure | 98 | jurisdiction | 18 |
| exception | 72 | remedy | 13 |
| evidence | 54 | offence | 9 |

### Vector store

- **ChromaDB** persistent store at `RAG/data/chroma_db` (collection `consumer_protection_act`).
- **4,623 vectors** = 4,147 knowledge cards + 476 statute chunks.
- **Embedding model:** `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions).

### Retrieval pipeline (`RAG/src/retriever.py`, `concept_routing.py`)

- **Hybrid search:** dense vector candidates (30) + BM25 keyword candidates (20), fused with Reciprocal Rank Fusion.
- **Concept routing:** 43 routing rules map lay-language queries to statutory concepts/sections (e.g., "my fridge stopped cooling" → defect; "warranty refused" → express warranty/complaint concepts).
- **Boosts:** definition cards, explicit section numbers, and routed sections receive controlled rank lifts.
- **Slot budgets:** capped routed statute/card slots and reserved slots prevent routing guesses from crowding out genuine search results.
- **Type weighting:** `example`, `alias`, `intent`, `relationship` cards are down-weighted; at most one example card is returned.
- **Backend context filters:** search-only cards and unreviewed draft examples are removed before the LLM sees the context.
- **Source cards:** answers return `cards_used` (concept id, type, title, review status) and quick replies like "Tell me more about …".

### Retrieval evaluation (`RAG/eval/`)

- Eval set: **106 questions** across definitions, procedures, rights, remedies, penalties, jurisdiction, timelines, obligations, offences, exceptions, evidence, and limitation.
- Current results (k=5): **Content recall@5 = 99%**, **Strict recall@5 = 74%**.

---

## LLM Providers and Failover

- **Providers:** Groq (default first) and Google Gemini, configured by `LLM_PROVIDER_ORDER` (default `groq,gemini`).
- **Model tiers:**
  - `fast` — intent classification, information checks, retrieval-query rewriting:
    - Groq `openai/gpt-oss-20b`
    - Gemini `gemini-flash-lite-latest`
  - `quality` — user-facing legal answers:
    - Groq `openai/gpt-oss-120b`
    - Gemini `gemini-flash-lite-latest`
- **Multiple API keys:** `GROQ_API_KEYS` and `GEMINI_API_KEYS` / `GEMINI_API_KEY` are comma-separated; keys are rotated automatically.
- **Failure handling:** distinguishes capacity (503), quota (429), auth (401/403), bad request, and timeout errors; applies per-key cooldowns; retries with backoff; fails over to the next provider.
- **Timeouts:** 25s per quality call / 8s per fast call; 90s / 30s overall budgets.
- **Streaming safety:** if any token has already been emitted, retries/failover stop to avoid duplicating visible text; client disconnect aborts generation.
- **Prompt safety:** shared statute-grounding rules (`statuteGrounding.rules.ts`) enforce:
  - Only CPA 2019 as enacted is in scope.
  - PART A (verbatim) outranks PART B (interpretive).
  - No invented fees, deadlines, forms, thresholds, or procedures.
  - No automatic liability, no guaranteed remedies, no section dumping.
  - Required disclaimer at the end of answers.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, TypeScript, Vite 6, Tailwind CSS 4, TanStack Query, React Router 7, axios, Express (dev/prod server), lucide-react |
| **Backend** | Node.js 18+, Express 5, TypeScript, Prisma 6 (PostgreSQL), Zod, JWT (`jsonwebtoken`), bcrypt, pino, helmet, cors, `@google/genai` |
| **RAG Service** | Python 3.10+, FastAPI, uvicorn, ChromaDB, LangChain, sentence-transformers, rank-bm25, NumPy, `uv` |
| **Database** | PostgreSQL (users, conversations, messages) |
| **Vector Store** | ChromaDB (local persistent) |
| **LLM** | Groq (`openai/gpt-oss-120b`, `openai/gpt-oss-20b`) + Google Gemini (`gemini-flash-lite-latest`) |
| **Dataset** | JSON/JSONL: 276 V1 statute nodes + 4,147 V2 knowledge cards |

---

## Project Structure

```
PMa/
├── backend/                     # Express + TypeScript API (port 3000)
│   ├── prisma/
│   │   └── schema.prisma        # User, Conversation, Message
│   ├── src/
│   │   ├── app.ts               # Express app + routes
│   │   ├── server.ts            # Startup, status dashboard, shutdown
│   │   ├── config/              # env, database, logger
│   │   ├── controllers/         # auth, conversations, messages, calculators, intake, documents
│   │   ├── services/            # intent, workflows, ragAnswer, llm, retrievalQuery, calculators, documents
│   │   ├── prompts/             # legalBotCpaSystem, statuteGrounding, case/general/document/intent prompts
│   │   ├── knowledge/           # consumer requirements (intake fields)
│   │   ├── templates/           # legal notice, complaint, checklist templates
│   │   ├── repositories/        # Prisma data access
│   │   ├── middleware/          # auth, validation, logging, errors
│   │   ├── validators/          # Zod schemas
│   │   └── utils/               # ragAnswerFormatter, statuteIndex, conversationFormatter, requestContext
│   └── .env                     # Backend configuration (not committed)
│
├── frontend/                    # React + Vite UI (port 5173)
│   └── src/
│       ├── pages/               # AuthPage, ChatPage, CalculatorsPage
│       ├── components/          # Composer, ConversationView, BotMessageCard, SourceCards, IntakeWizard, etc.
│       ├── api/                 # axios client, messages (SSE), conversations, auth, calculators, intake
│       ├── store/               # ChatContext + chatReducer
│       ├── hooks/               # useSendMessage
│       └── types/               # conversation, knowledgeCard, user
│
├── RAG/                         # Python FastAPI retrieval service (port 8000)
│   ├── src/
│   │   ├── api.py               # GET /health, POST /query
│   │   ├── retriever.py         # hybrid retrieval, RRF, slot budgets
│   │   ├── concept_routing.py   # 43 query-routing rules
│   │   ├── vectorStore.py       # ChromaDB wrapper
│   │   ├── ingest.py            # vector store builder
│   │   ├── config.py            # paths, embedding model, TOP_K
│   │   └── documentBuilder.py, embeddings.py, statuteLoader.py, jsonLoader.py
│   ├── eval/                    # 106-question retrieval benchmark
│   ├── data/chroma_db/          # local ChromaDB store
│   └── pyproject.toml / uv.lock
│
├── legal-dataset/               # Statute + knowledge-card dataset
│   ├── schema/                  # v1 / v2 JSON schemas
│   └── acts/consumer-protection-act-2019/
│       ├── source/              # Official Act PDF
│       ├── v1-statute/          # 276 verbatim subsection JSON files
│       ├── v2-knowledge-cards/  # 4,147 cards (tier-a / tier-b / tier-c)
│       ├── review/              # Review tracker
│       └── final/               # Merged JSON/JSONL datasets
│
├── PMa_project_docs/            # Detailed layer-by-layer documentation (01–10)
├── docs/                        # Additional docs
├── PROJECT_WORKFLOW.md          # Canonical workflow documentation
├── PROJECT_MEMORY.md            # Project state / session memory
├── .env                         # Root env (HF_TOKEN for embedding model)
└── README.md                    # This file
```

---

## API Reference

### Backend — `http://localhost:3000`

Routes are mounted at the root (no `/api` prefix). Protected routes require `Authorization: Bearer <JWT>`.

#### Health

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Service health |

#### Auth

| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/auth/register` | `{ "email", "password" }` (password ≥ 8 chars) | Create account, returns JWT + user |
| POST | `/auth/login` | `{ "email", "password" }` | Login, returns JWT + user |
| GET | `/auth/me` | — (Bearer) | Current user |

#### Conversations (auth required)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/conversations` | List user's conversations |
| POST | `/conversations` | Create a conversation |
| GET | `/conversations/:id` | Get conversation with messages |
| PATCH | `/conversations/:id` | Rename conversation |
| DELETE | `/conversations/:id` | Delete conversation |

#### Messages (auth required)

| Method | Endpoint | Description |
|---|---|---|
| POST | `/messages` | Send message and stream reply via SSE |

Request body:

```json
{
  "conversationId": "optional-existing-id",
  "message": "I bought a defective laptop and the seller refuses a refund."
}
```

SSE events:

| Event | Data | Meaning |
|---|---|---|
| `status` | `{ "status": "..." }` | Progress status (e.g., "Searching the Consumer Protection Act…") |
| `delta` | `{ "text": "..." }` | Streamed answer token(s) |
| `done` | `{ "data": { ...result } }` | Final result envelope |
| `error` | `{ "error": "..." }` | Error message |

`done.data` includes: `conversationId`, `reply`, `answer_format`, `cards_used`, `overall_confidence`, `overall_review_status`, `disclaimer`, `quick_replies`, `suggested_follow_ups`, `is_low_confidence`, `is_out_of_scope`, `provider`.

#### Calculators (auth required)

| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/calculators/limitation` | `{ "causeOfActionDate": "YYYY-MM-DD" }` | Two-year limitation deadline under Section 69 |
| POST | `/calculators/jurisdiction` | `{ "claimValue": 350000 }` | Pecuniary jurisdiction under Sections 34 / 47 / 58 |

#### Intake and Documents (auth required)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/intake/requirements` | List the guided-intake fields/questions |
| GET | `/documents/templates` | List the available document templates |

### RAG Service — `http://localhost:8000`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | `{ "status": "healthy" }` |
| POST | `/query` | Retrieve ranked legal material |

Request:

```json
{
  "query": "penalty for misleading advertisement",
  "top_k": 5
}
```

`top_k` is optional, between 1 and 20 (default `5`). Response returns `results` with `content` and `metadata` (concept id/type, title, review status, section references, etc.).

---

## Environment Variables

### `backend/.env`

```env
# Server
PORT=3000
CORS_ORIGINS=http://localhost:5173

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/legalbot

# Auth
JWT_SECRET=<at least 32 characters>
JWT_EXPIRES_IN=1d

# LLM providers (comma-separated for multiple keys)
GEMINI_API_KEY=
GEMINI_API_KEYS=key1,key2,key3
GROQ_API_KEYS=key1,key2,key3

# Provider order and models
LLM_PROVIDER_ORDER=groq,gemini
GROQ_MODEL=openai/gpt-oss-120b
GROQ_FAST_MODEL=openai/gpt-oss-20b
GEMINI_MODEL=gemini-flash-lite-latest
GEMINI_FAST_MODEL=gemini-flash-lite-latest

# Timeouts (ms)
LLM_TIMEOUT_MS=25000
LLM_FAST_TIMEOUT_MS=8000

# RAG
RAG_API_URL=http://localhost:8000
RAG_TOP_K=5

# Logging
LOG_LEVEL=info
ENABLE_LOGS=true
```

> Never commit real API keys. Use placeholders in documentation and examples.

### Root `.env`

```env
HF_TOKEN=hf_...   # Hugging Face token for downloading the embedding model
```

### RAG optional overrides

- `EMBEDDING_MODEL` (default `sentence-transformers/all-MiniLM-L6-v2`)
- `TOP_K` (default `5`)

---

## Running the Project

### Prerequisites

- Node.js 18+ and npm
- Python 3.10+ and [`uv`](https://docs.astral.sh/uv/)
- PostgreSQL database
- Groq and/or Gemini API keys
- Hugging Face token (`HF_TOKEN`) for the embedding model

### 1. Setup

```powershell
# Backend
cd backend
npm install
npx prisma generate
npx prisma migrate dev --name init

# Frontend
cd ..\frontend
npm install

# RAG
cd ..\RAG
uv sync

# Rebuild the vector index if RAG/data/chroma_db is missing
uv run python -m src.ingest
```

Create `backend/.env` with the variables listed above, and a root `.env` with `HF_TOKEN`.

### 2. Run (3 terminals)

```powershell
# Terminal 1 — RAG service (port 8000)
cd C:\Users\USER\Desktop\PMa\RAG
uv run uvicorn src.api:app --reload

# Terminal 2 — Backend (port 3000)
cd C:\Users\USER\Desktop\PMa\backend
npm run dev

# Terminal 3 — Frontend (port 5173)
cd C:\Users\USER\Desktop\PMa\frontend
npm run dev
```

> **Important:** run the RAG command from inside the `RAG` folder (or with `--app-dir RAG`), because `src` is a top-level package inside `RAG/`. Running it from the repository root fails with `ModuleNotFoundError: No module named 'src'`.

### Quick commands

```powershell
# RAG model
cd RAG && uv run uvicorn src.api:app --reload

# Backend
cd backend && npm i && npm run dev

# Frontend
cd frontend && npm i && npm run dev
```

### Verify services

```powershell
curl http://localhost:8000/health   # RAG
curl http://localhost:3000/health   # Backend
# Open http://localhost:5173 in the browser
```

---

## Testing and Evaluation

```powershell
# Backend unit tests (vitest)
cd backend
npm test

# Frontend tests (vitest)
cd frontend
npm test

# Frontend type check
npm run lint

# RAG retrieval evaluation
cd RAG
uv run python eval/run_eval.py
```

Current RAG evaluation (106 questions, k=5): **99% content recall@5**, **74% strict recall@5**.

---

## Known Limitations

- **Single-act scope:** only the Consumer Protection Act, 2019 as enacted. Rules, regulations, notifications, amendments, judgments, and other statutes are intentionally excluded.
- **Prescribed values:** answers use the figures enacted in the Act and note the prescribing power; they do not guess currently notified values. Verify the value in force before filing.
- **No document export:** document drafting returns chat text only; there is no PDF/DOCX generation, download, or saved document entity.
- **No penalty calculator:** only limitation and pecuniary jurisdiction calculators exist in the current code.
- **Intake wizard is a chat composer:** it does not persist structured `IntakeData` records (the Prisma schema has `User`, `Conversation`, and `Message` only).
- **Dataset review status:** 621 of 4,147 knowledge cards are reviewed; 3,526 are draft search-support cards. Draft example cards are filtered out of answer context, but the knowledge base is still partly under review.
- **Retrieval limitations:** strict recall@5 is 74%; some exception cards and a few procedure cards retrieve weakly. See `RAG/eval/README.md` for details.
- **English only:** the dataset and UI are in English.
- **No live web access:** current legal updates, portal details, fee amounts, and news are not available.
- **No rate limiting** on backend endpoints yet.
- **Out-of-scope detection is heuristic:** it is based on whether retrieval returns results/cards, not a dedicated scope classifier.
- **No formal legal advice:** answers are legal information for educational purposes; drafts must be reviewed by a qualified legal professional.

---

## Disclaimer

LegalBot CPA provides **general legal information** about the Consumer Protection Act, 2019 for educational purposes. It is **not a lawyer** and does not provide formal legal advice or representation. Answers are generated with the help of AI models grounded in the project's dataset; always verify statutory text, current prescribed values, and procedural details, and consult a qualified legal professional before taking action.
