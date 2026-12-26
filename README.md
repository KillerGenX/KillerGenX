# Teguh Prasetyo

**Founder, [Finako](https://finako.me) · Enterprise Solutions Architect (9+ yrs Cloud, Network & IT Security) · Applied AI Builder**

[Portfolio & Live Hub (`finako.me`)](https://finako.me) · [LinkedIn](https://www.linkedin.com/in/teguhpraasetyo) · [Finako Page](https://linkedin.com/company/finako-ai) · [Live POS](https://sarapan-kilat-pos.vercel.app)

I design and build grounded multi-agent AI platforms, Indonesian UU PDP governance proxies, and full-stack operational SaaS engineered for real commercial workflows.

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

| Application | Version | Architecture & Core Capabilities | Live Hub / Repo | Tests |
| :--- | :---: | :--- | :--- | :---: |
| **RFP Architect** | `v6.0` | Multi-document RFP/KAK/TOR shredder, interactive AI strategy discussion, Hybrid RAG + Pinned Memory, BoQ & margin guardrails, `.pptx`/`.pdf`/`.xlsx` | [rfp.finako.me](https://rfp.finako.me) · [Repo](https://github.com/KillerGenX/enterprise-rfp-architect) | `8/8` |
| **AccountPilot** | `v4.5` | LangGraph self-critique multi-agent planner (KYC, MEDDPICC, Red-Team review, 90-day roadmap), deal builder, `.pdf`/`.pptx`/`.ics` | [account.finako.me](https://account.finako.me) · [Repo](https://github.com/KillerGenX/autonomous-account-strategy-agent) | `11/11` |
| **DeckArchitect** | `v3.0` | Universal data-to-deck engine with DuckDB SQL zero-hallucination analytics, 17 consulting layouts, 10 themes, Master DNA clone, Dual-Mode `.pptx`/`.pdf`/`.html` | [deck.finako.me](https://deck.finako.me) · [Repo](https://github.com/KillerGenX/enterprise-data-to-deck) | `15/15` |
| **Enterprise AI Gateway** | `v1.0` | OpenAI-compatible reverse proxy (`/v1/chat/completions`), **UU PDP (Law No. 27/2022)** 7-entity PII firewall & injection guard, virtual keys, smart routing, failover, Rupiah FinOps | [gateway.finako.me](https://gateway.finako.me) · [Repo](https://github.com/KillerGenX/enterprise-ai-gateway) | `4/4` |

**38 / 38 automated backend tests passing** across the four repositories. Interactive showcase & browser simulators: [**finako.me**](https://finako.me) ([`finako-web`](https://github.com/KillerGenX/finako-web)).

---

## Production Operational SaaS

### [Sarapan Kilat POS](https://github.com/KillerGenX/sarapan-kilat-pos) — Live: [sarapan-kilat-pos.vercel.app](https://sarapan-kilat-pos.vercel.app)

A mobile-first **multi-branch consignment POS & Owner BI platform** built for a **4-branch grab-and-go breakfast business** managing **120+ active consignors**.

- **Business problem solved:** Replaced manual WhatsApp closing chats and a 365-tab Excel workbook with real-time branch workflows and automated cash-drawer reconciliation.
- **Role-isolated operations:** Branch staff log opening stock, returns, cash payouts, booth expenses, and shift closing proofs without ever seeing owner margins or other branches.
- **Security & controls:** `pgcrypto` bcrypt PIN hashing, brute-force lockout (`5x / 15 min`), immutable shift lock, and audit trails.
- **Owner BI & payouts:** Real-time multi-branch KPIs with Recharts, **1-click WhatsApp consignor slips (`wa.me`)**, and formula-driven ExcelJS `.xlsx` exports.

---

## Credentials & Recognition

- **9+ Years Experience:** B2B Enterprise Solutions, Cloud, Network, IoT & IT Security
- **Program:** Google for Startups Cloud Program — Google Cloud (2025)
- **Certifications:** IBM Enterprise Design Thinking Practitioner · ISC2 Candidate · Fortinet Certified Associate Cybersecurity · Google IT Support Professional · Hacktiv8 AI API Integration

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
| **AI & Data Engineering** | Python, LangGraph, DuckDB, Google Vertex AI, Google Gemini, OpenAI-Compatible APIs, Hybrid RAG, ReportLab, `python-pptx` |
| **Backend & APIs** | FastAPI, Pydantic, httpx, OpenAI-Compatible Reverse Proxy, SSE Streaming, `pytest` |
| **Frontend & Visualization** | Next.js 15 (App Router), React 19, TypeScript (strict), Tailwind CSS v4, Framer Motion, Recharts, ExcelJS |
| **Cloud, Database & Security** | Cloudflare Pages, Hugging Face Spaces, Google Cloud, Vercel, Supabase (PostgreSQL, Auth, Storage, RLS), `pgcrypto`, Fernet AES-256, SQLite WAL |
