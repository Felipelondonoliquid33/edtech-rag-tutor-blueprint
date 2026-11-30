<div align="center">
  <img src="./assets/banner.svg" alt="EdTech RAG AI Tutor Blueprint Banner" width="100%" />
</div>

# EdTech RAG AI Tutor — Production Architecture & Delivery Blueprint

> **Production Case Study (Praxuz AI Tutor)** — Read-only, non-root Docker microservice delivering grounded multimedia support for a live EdTech campus, without exposing LMS/CMS write credentials.

*Note: Client source code, credentials, and proprietary course content remain private. This repository documents the product architecture, security boundaries, evaluation governance, and delivery lessons from production.*

---

## 1. Product Problem & Scope

Sports-science learners and client staff needed fast, accurate answers grounded in real campus tutorials and operational documentation — without hallucinating platform steps or risking unauthorized access to the production Moodle and WordPress servers.

### Key Delivery Constraints
- **Zero core modifications** to Moodle 5.2+ or WordPress/WooCommerce.
- **Strict least-privilege isolation:** read-only microservice, non-root container, no Docker socket access, and zero write credentials to WordPress or Moodle.
- **Verifiable quality before handoff:** operational evaluation suite covering real learner/staff scenarios before stakeholder demo.

---

## 2. Production Architecture

```mermaid
flowchart LR
  User["Learner / Stakeholder<br/>(Telegram Bot)"] --> Service["AI Tutor Microservice<br/>(Docker · non-root · read-only)"]
  Service --> KB["Multimedia RAG Knowledge Base<br/>156 docs · 113 videos · 11 PDFs<br/>600 annotated screenshots"]
  Service --> Router["LLM Inference<br/>(OpenRouter)"]
  KB --> Grounding["Grounded Context + Guardrails"]
  Grounding --> Service
  Service --> User
```

### Security & Governance Posture
- Container runs **non-root** with a **read-only** filesystem boundary.
- **No Docker socket** mounted inside the runtime container.
- **Zero write credentials** to production Moodle or WordPress databases/APIs.
- Grounded retrieval over curated client documentation to prevent unverified instructions.

---

## 3. Verified Production Metrics (Nov 2026 Handoff)

| Dimension | Verified Result |
|---|---|
| **Knowledge Base Scope** | 156 structured documents · 113 videos · 11 PDFs · 600 annotated screenshots |
| **Operational Evaluation Suite** | **35 / 35 scenarios passing** |
| **Average Response Latency** | **2.2 seconds** |
| **Deployment Status** | Live on production VPS, ready for stakeholder demo and client handoff |

---

## 4. Product Delivery Method

Delivered using **[Sigil Product OS](https://github.com/Felipelondonoliquid33/sigil-product-os)**:
1. **Signal & Scope:** bounded the first release strictly to grounded read-only guidance over verified tutorials.
2. **Risk First (Pre-Mortem):** eliminated LMS/CMS blast radius via container isolation and read-only architecture before writing retrieval logic.
3. **Evaluation Gate:** treated the 35-scenario operational eval suite and latency budget as mandatory release gates prior to client handoff.

---

## Author

**Felipe Londoño Humar** — AI Product Manager & AI Product Delivery Lead  
[LinkedIn](https://www.linkedin.com/in/felipe-londo%C3%B1o-humar/) · [Sigil Labs](https://www.sigillabs.agency)
