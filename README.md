<div align="center">
  <img src="./assets/banner.svg" alt="EdTech Hybrid RAG AI Tutor Blueprint" width="100%" />
</div>

# EdTech Hybrid RAG AI Tutor — Production Architecture &amp; Delivery Blueprint

> **Production Case Study (Praxuz AI Tutor — Hybrid Vector Upgrade, Dec 2026)** — Read-only, non-root Docker microservice combining **BM25 lexical retrieval** with **dense vector embeddings (`openai/text-embedding-3-small`)** over an embedded **SQLite + NumPy** vector store (**195 documents/vectors**), delivering grounded multimedia support at **~290 ms retrieval latency** inside a **39 MiB RAM** footprint — with **zero write credentials** to production LMS/CMS systems.

*Confidentiality Notice: Client source code, credentials, server IPs, user IDs, and proprietary course content remain private. This repository documents the production RAG architecture, hybrid scoring design, quantitative retrieval benchmarks, security boundaries, and operational governance.*

---

## 1. Why Hybrid Retrieval (BM25 + Dense Vector Embeddings)?

Pure lexical retrieval (BM25) excelled on exact platform terms (e.g., course codes, button names), hitting `42/42` on coverage and `20/20` on core scenarios — **but struggled on unseen user paraphrases** (`6/12` Top-5, MRR `0.458`) when non-technical users described problems in everyday language.

Instead of spinning up an oversized external vector database cluster for 195 curated documents, we engineered a **lean, embedded Hybrid RAG architecture**:
- **Dense Embeddings:** `openai/text-embedding-3-small` via OpenRouter (reusing the existing provider key, zero new secret sprawl).
- **Embedded Vector Store:** Binary float vectors persisted directly in **SQLite (`kb.sqlite`, 195 vectors)** with vectorized **NumPy** cosine similarity.
- **Explicit Hybrid Fusion Formula:**
  ```text
  hybrid_score = lexical_bm25 + 30 * max(0, cosine_similarity - 0.25) / 0.75
  ```
- **Non-Blocking Async Execution:** Offloaded retrieval via `asyncio.to_thread` so concurrent learner interactions remain responsive.
- **Graceful Degradation &amp; Instant Kill Switch:** Feature flag `HYBRID_EMBEDDINGS=0` (or network/key failure) degrades cleanly to pure BM25 with zero downtime, paired with a pre-hybrid rollback container image.

---

## 2. Production Hybrid RAG Architecture

```mermaid
flowchart LR
  User["Learner / Staff<br/>(Telegram Bot · Async)"] --> Bot["AI Tutor Microservice<br/>(Docker · non-root · read-only · 39 MiB RAM)"]
  Bot -->|"asyncio.to_thread"| Lexical["BM25 Lexical Search<br/>(Exact terms &amp; guide IDs)"]
  Bot -->|"HYBRID_EMBEDDINGS=1"| Embed["Live Query Embedding<br/>(text-embedding-3-small · OpenRouter)"]
  Embed --> Vector["SQLite + NumPy Vector Search<br/>(195 Embedded Vectors · Cosine)"]
  Lexical --> Fusion["Hybrid Score Fusion<br/>lexical + 30 × max(0, cos − 0.25) / 0.75"]
  Vector --> Fusion
  Embed -.->|"Graceful Fallback<br/>(Key missing / Flag=0)"| Lexical
  Fusion --> Grounding["Grounded Top-5 Context<br/>(6,000-char guides + media refs)"]
  Grounding --> LLM["LLM Response Generation<br/>(OpenRouter + Guardrails)"]
  LLM --> User
```

### Security &amp; Least-Privilege Posture
- Container runs **non-root** with a **read-only** boundary and **zero Docker socket** exposure.
- **Zero write credentials** to production Moodle 5.2+ or WordPress/WooCommerce.
- **Rollback-ready operations:** pre-upgrade backup archive + tagged rollback container image (`pre-hybrid`) + instant env kill switch (`HYBRID_EMBEDDINGS=0`).

---

## 3. Verified Retrieval Benchmark — BM25 vs. Hybrid Embeddings

Evaluated prior to production rollout on Dec 1, 2026 across core scenarios, full KB coverage, and an **unseen holdout paraphrase set**:

| Evaluation Suite (Retrieval) | Pure BM25 | Hybrid (BM25 + Vectors) | Delta |
|---|---|---|---|
| **Core Operational Scenarios (Top-5)** | 20 / 20 | **20 / 20** | Maintained (100%) |
| **Core Scenarios — Top-1 Hit Rate** | 17 / 20 | **17 / 20** | Maintained (85%) |
| **Knowledge Base Coverage Suite** | 42 / 42 | **42 / 42** | Maintained (100%) |
| **Holdout Paraphrases — Top-5 (12 unseen)** | 6 / 12 (50%) | **9 / 12 (75%)** | **+25 pp (+50% relative)** |
| **Holdout Paraphrases — MRR** | 0.458 | **0.597** | **+30.3% MRR** |

---

## 4. Production Runtime Telemetry (Measured Dec 1, 2026)

| Operational Metric | Measured Production Result |
|---|---|
| **Knowledge Base Scale** | **195 structured documents &amp; vectors** (upgraded from 156) + multimedia tutorials |
| **Live Hybrid Retrieval Latency** | **~290 ms** average (measured across live production queries) |
| **End-to-End Baseline Eval Suite** | **35 / 35 live scenarios passing** (~2.2s avg full response latency) |
| **Memory Footprint** | **39 MiB / 256 MiB** container limit (no external vector DB overhead) |
| **Stability** | **0 container restarts · 0 runtime log errors** |
| **Delivery Milestone** | **Delivered to client &amp; live stakeholder training completed (Dec 1, 2026)** |

### Honest Operational Governance (Known Gaps Tracked)
Real production AI delivery tracks what still needs work rather than hiding it:
- **Tracked edge case:** specific certificate-download phrasing (*"bajar su diploma"*) did not rank the target guide in Top-5; queued explicitly in the post-delivery support backlog alongside targeted guide additions.
- **Observability improvement queued:** log explicit warning events whenever silent fallback from Hybrid to BM25 occurs.

---

## 5. Product Delivery Governance

Delivered using **[Sigil Product OS](https://github.com/Felipelondonoliquid33/sigil-product-os)**:
1. **Right-Sized Architecture (Anti Over-Engineering):** Chose SQLite + NumPy over a managed vector DB to keep ops cost at $0 and RAM at 39 MiB for <500 docs.
2. **Eval-Driven Upgrade:** Proved quantitative paraphrase lift (+30.3% MRR) on a holdout set before touching production.
3. **Safe Production Cutover:** Deployed with rollback image, backup snapshot, and a 1-flag kill switch (`HYBRID_EMBEDDINGS=0`).

---

## Author

**Felipe Londoño Humar** — AI Product Manager &amp; AI Product Delivery Lead  
[LinkedIn](https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/) · [Sigil Labs](https://www.sigillabs.agency)
