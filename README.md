# Enterprise AI Engineering for Financial Crime Compliance

**Financial Crime Compliance | Sanctions & AML | Compliance Analytics | Applied AI Engineering**

A portfolio of synthetic financial-crime compliance prototypes exploring how deterministic analytics, regulatory evidence and structured AI outputs can support human-led investigations and risk reviews.

## Project portfolio

| Project | Focus | Status |
| --- | --- | --- |
| [AI Sanctions Compliance Assistant](https://github.com/affissouachirou-byte/ai-sanctions-compliance-assistant-portfolio) | Evidence-linked investigations, regulatory research, illustrative ownership analysis and analyst review | Completed demonstration prototype; public documentation only |
| [AI Transaction Risk Pattern Flagger](https://github.com/affissouachirou-byte/ai-transaction-risk-pattern-flagger) | PySpark risk indicators, DuckDB evidence retrieval and structured AI investigation drafts | Evaluated portfolio prototype; source available |
| [AI KYC Review Assistant](https://github.com/affissouachirou-byte/ai-kyc-review-assistant) | Deterministic KYC risk metrics, structured AI assessments and controlled fallback | Evaluated portfolio prototype; source available |

## Engineering and validation evidence

- **Sanctions:** 984/984 reported automated tests passed at the documented development baseline. Regulatory acceptance was 2 PASS, 6 PARTIAL and 1 NOT TESTED across nine synthetic scenarios; jurisdiction-specific legal outcomes remain unverified.
- **Transaction risk:** 995,905 synthetic transactions and 200,000 linked screening alerts processed; 180,346 risk-indicator rows produced. Four investigation reports passed implemented structural checks; narrative limitations remain.
- **KYC:** 19/19 reported regression tests passed. Ten synthetic evaluations completed for prompt v0.1; the application independently enforces the human-review requirement.

These are project-reported results, not independent certifications or evidence of production effectiveness. See each repository for methodology and limitations.

## Engineering capabilities

Python · SQL · PySpark · Databricks · DuckDB · FastAPI · Pydantic · LLM APIs · Structured outputs · pytest · Evidence provenance · Regulatory research workflows

## Responsible AI and control principles

- Human-led assessment and decision-making; no automated sanctions clearance or final compliance disposition.
- Separation of deterministic calculations, AI-generated drafts and verified evidence.
- Explicit source provenance, uncertainty, validation boundaries and reproducibility limitations.
- Synthetic demonstration scenarios only; no confidential customer or banking data.

## Interactive demonstrations

**[Launch KYC Review Assistant — interactive web demo](https://fcc-kyc-review-assistant.streamlit.app/)**

The KYC demo runs a predefined synthetic case using deterministic review functions, without live LLM calls. Public access and functionality were confirmed by the project owner. Local regression testing: 20/20 tests passed.

**[Launch Transaction Risk Pattern Flagger — interactive web demo](https://fcc-transaction-risk-pattern-flagger.streamlit.app/)**

Three synthetic customer-month cases demonstrate DuckDB evidence retrieval, deterministic investigation drafts and structured report checks using illustrative signal fixtures. No live PySpark, Databricks or LLM execution. Local regression tests: 9/9 passed; all three local scenarios, public access, cloud investigation execution and fingerprint consistency confirmed by the project owner.

**[Launch AI Sanctions Compliance Assistant — interactive web demo](https://affissouachirou-byte.github.io/ai-sanctions-compliance-assistant-portfolio/)**

Explore two synthetic investigations covering ownership analysis, screening candidate comparison, regulatory evidence traceability and responsible AI safeguards.

The demonstration presents precomputed, locally verified investigation replays. Baseline regression tests: 984/984 passed. Deployment-specific tests: 22/22 passed. No live LLM inference or autonomous sanctions decisions.


**Scope:** Portfolio prototypes for learning and demonstration, not production-approved banking systems or legal advice.
