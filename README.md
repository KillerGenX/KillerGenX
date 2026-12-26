# Teguh Prasetyo

**Founder, [Finako](https://linkedin.com/company/finako-ai) · Enterprise Solution Architect & Applied AI Systems Builder**

[Finako (LinkedIn)](https://linkedin.com/company/finako-ai) · [Finako AI (`finako.me`)](https://finako.me) · [Live POS Demo](https://sarapan-kilat-pos.vercel.app)

I design and build grounded multi-agent AI platforms, UU PDP governance proxies, and full-stack operational & financial SaaS engineered for real commercial workflows.

---

## Finako — Flagship Product: [Finako AI](https://finako.me)

**Finako** is the independent applied-AI & SaaS venture behind **Finako AI** (`finako.me`), operational SaaS products, and enterprise AI systems.

**Finako AI** is an AI-powered personal financial advisor and smart budgeting platform built with a **Hybrid RAG & CAG architecture** on **Google Vertex AI, Next.js, Supabase, and Google Cloud** — designed so managing money feels as natural as sending a message.

- **Voice-to-Transaction Extraction:** Hold to speak expenses naturally; Google Vertex AI automatically parses amount, category, and date.
- **Smart Budget & Goals:** Category spending limits and savings targets with proactive alerts before overspending.
- **Debt Management:** Clean tracking for payables, receivables, and pending dues.
- **Finako AI Smart Brief:** Real-time cash-flow analysis and habit warnings grounded in transaction history.
- **Executive PDF Reports:** CFO-style financial health summaries with descriptive analytics and actionable recommendations.

Brand Page: [linkedin.com/company/finako-ai](https://linkedin.com/company/finako-ai) · Product: [finako.me](https://finako.me)

---

## Enterprise AI Solutions Suite

Four interconnected enterprise applications sharing **one unified Supabase backbone** (Auth, RLS, AES-256 BYOK Vault, Hybrid RAG Knowledge Base, Product Catalog, Cross-App AI Memory) and governed centrally through a sovereign OpenAI-compatible AI gateway.

```mermaid
flowchart TB
    A1["App #1: RFP Architect v6.0<br/>RFP/KAK/TOR &amp; BoQ Engine"]
    A2["App #2: AccountPilot v4.5<br/>LangGraph Account Strategist"]
    A3["App #3: DeckArchitect v3.0<br/>DuckDB SQL to Native Decks"]
    GW["App #4: Enterprise AI Gateway v1.0<br/>:8004/v1 · UU PDP Firewall · Smart Router · Prompt Cache · FinOps IDR"]
    LLM["Upstream LLMs<br/>Vertex AI · Gemini · OpenAI-Compatible"]
    DB[("Shared Supabase Cloud<br/>Auth · RLS · BYOK Vault · Hybrid RAG · AI Memory")]

    A1 -->|"/v1/chat/completions"| GW
    A2 -->|"/v1/chat/completions"| GW
    A3 -->|"/v1/chat/completions"| GW
    GW --> LLM

    A1 -.-> DB
    A2 -.-> DB
    A3 -.-> DB
    GW -.-> DB
```

| Application | Version | Architecture & Core Capabilities | Outputs | Tests |
| :--- | :---: | :--- | :--- | :---: |
| [**RFP Architect**](https://github.com/KillerGenX/enterprise-rfp-architect) | `v6.0` | Multi-document RFP/KAK/TOR shredder, interactive AI strategy discussion, Hybrid RAG + Pinned Memory, BoQ & margin guardrail builder | Editable `.pptx`, `.pdf`, `.xlsx` proposals | `8/8` |
| [**AccountPilot**](https://github.com/KillerGenX/autonomous-account-strategy-agent) | `v4.5` | LangGraph self-critique multi-agent planner (KYC, MEDDPICC, Red-Team review, 90-day roadmap), commercial deal builder & automation | Account Plan `.pdf`, Pitch Deck `.pptx`, `.ics` | `11/11` |
| [**DeckArchitect**](https://github.com/KillerGenX/enterprise-data-to-deck) | `v3.0` | Universal data-to-presentation engine with DuckDB SQL zero-hallucination analytics, 17 consulting layouts, 10 themes, Corporate `.pptx` Master DNA clone & 1-click QBR refresh | Dual-mode (Client-Safe / Internal) `.pptx`, 16:9 `.pdf`, `.html` | `15/15` |
| [**Enterprise AI Gateway**](https://github.com/KillerGenX/enterprise-ai-gateway) | `v1.0` | OpenAI-compatible reverse proxy (`/v1/chat/completions`), Indonesian **UU PDP (Law No. 27/2022)** 7-entity PII firewall & prompt-injection guard, virtual keys (`egw_live_...`), smart routing + failover + cache & Rupiah FinOps | Immutable ledger, Compliance `.pdf`, formula-safe `.csv` | `4/4` |

**38 / 38 automated backend tests passing** across the four repositories.

---

## Production Operational SaaS

### [Sarapan Kilat POS](https://github.com/KillerGenX/sarapan-kilat-pos) — Live: [sarapan-kilat-pos.vercel.app](https://sarapan-kilat-pos.vercel.app)

A mobile-first **multi-branch consignment POS & Owner BI platform** built for a **4-branch grab-and-go breakfast business** managing **120+ active consignors**.

- **Business problem solved:** Replaced manual WhatsApp closing chats and a 365-tab Excel workbook with real-time branch workflows and automated cash-drawer reconciliation.
- **Role-isolated operations:** Branch staff log opening stock, returns, cash payouts, booth expenses, and shift closing proofs without ever seeing owner margins or other branches.
- **Security & controls:** `pgcrypto` bcrypt PIN hashing, brute-force lockout (`5x / 15 min`), immutable shift lock, and audit trails.
- **Owner BI & payouts:** Real-time multi-branch KPIs with Recharts, **1-click WhatsApp consignor slips (`wa.me`)**, and formula-driven ExcelJS `.xlsx` exports.

---

## Engineering Principles

- **Deterministic Math & Grounded RAG:** Financial totals, margins, DuckDB SQL aggregations, and consignment settlements are calculated deterministically — never guessed by an LLM.
- **Indonesian Regulatory Readiness (UU PDP):** First-class PII detection and redaction/blocking for `NIK`, `NPWP`, bank accounts/cards, email, `+62`/`08` phone numbers, IPv4 addresses, and leaked API secrets.
- **Multi-Tenant Security & RLS by Default:** Row-Level Security across Supabase PostgreSQL, AES-256 Fernet encryption at rest for BYOK credentials, SSRF-guarded outbound probes, and formula-safe exports.
- **Executive-Ready Artifacts:** Real editable `.pptx`, `.xlsx`, `.pdf`, and production web apps designed for boardroom and daily field use — not raw text dumps.

---

## Core Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **AI & Data Engineering** | Python, LangGraph, DuckDB, Google Vertex AI, Google Gemini, OpenAI-Compatible APIs, Hybrid RAG / CAG, ReportLab, `python-pptx` |
| **Backend & APIs** | FastAPI, Pydantic, httpx, OpenAI-Compatible Reverse Proxy, SSE Streaming, `pytest` |
| **Frontend & Visualization** | Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS, Framer Motion, Recharts, ExcelJS |
| **Cloud, Database & Security** | Google Cloud, Supabase (PostgreSQL, Auth, Storage, RLS), `pgcrypto`, Fernet AES-256, SQLite WAL, Vercel |
