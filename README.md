# Enterprise AI Engineering for Financial Crime Compliance

**Financial Crime Compliance | Sanctions & AML | Compliance Analytics | Applied AI Engineering**

A portfolio of synthetic financial-crime compliance prototypes exploring how data engineering, deterministic analytics, regulatory evidence and structured AI outputs can support human-led investigations and risk reviews.

## Project portfolio

| Project | Focus | Public deliverable |
| --- | --- | --- |
| [FCC Analytics Lab](https://github.com/affissouachirou-byte/fcc-analytics-lab) | Screening thresholds, false-positive workload, and missed-positive analysis | Python and Streamlit app with a reproducible synthetic benchmark and GitHub Actions tests |
| [AI Transaction Risk Pattern Flagger](https://github.com/affissouachirou-byte/ai-transaction-risk-pattern-flagger) | PySpark risk indicators, DuckDB evidence retrieval, and structured investigation drafts | Python and PySpark source, regression tests, and a three-case Streamlit demo |
| [AI KYC Review Assistant](https://github.com/affissouachirou-byte/ai-kyc-review-assistant) | Expected versus observed activity, structured KYC assessments, and controlled fallback | Python source, regression tests, and a deterministic Streamlit demo |
| [AI Sanctions Compliance Assistant](https://github.com/affissouachirou-byte/ai-sanctions-compliance-assistant-portfolio) | Candidate identity, illustrative ownership analysis, and regulatory evidence review | Architecture and validation documentation, plus two static investigation replays |
| [FCC Snowflake and dbt Pipeline](https://github.com/affissouachirou-byte/fcc-snowflake-dbt-pipeline) | Screening-alert change data capture, data-quality controls, and reconciliation | Snowflake Streams and Tasks, dbt models and tests, and a guided sandbox validation record |
| [FCC Databricks Scalability Benchmark](https://github.com/affissouachirou-byte/fcc-databricks-scalability) | PySpark duplicate exclusion, alert linkage, channel KPIs, and execution timing | Databricks notebook, historical benchmark results, and validation notes |

## Engineering and validation evidence

- **FCC Analytics Lab.** On 50,000 synthetic records, raising the threshold from 70 to 85 removed 750 false positives and produced 34 additional missed positives. The public benchmark supports reproducing both outcomes, and the linked GitHub Actions test run passed. [Validation notes](https://github.com/affissouachirou-byte/fcc-analytics-lab/blob/e833f027dffbed0300cbd316aed5a8cc5e7cd7df/docs/VALIDATION.md) · [CI run](https://github.com/affissouachirou-byte/fcc-analytics-lab/actions/runs/46639702947)
- **Transaction Risk.** A recorded Databricks run processed 995,905 synthetic transactions and 200,000 linked screening alerts, producing 180,346 indicator rows. The project reports 9/9 local regression tests passed. Four investigation reports passed structural checks, and manual review identified narrative limitations. The original reference data is unpublished. [README](https://github.com/affissouachirou-byte/ai-transaction-risk-pattern-flagger/blob/d5eab55bca1f4b70d68e2b31663be354386e5088/README.md)
- **KYC.** The project owner reports 20/20 regression tests passed in the Python 3.11 development environment. Ten synthetic prompt v0.1 evaluations were completed, and the application enforces the human-review requirement in code. [README](https://github.com/affissouachirou-byte/ai-kyc-review-assistant/blob/c978225e4deafee540f3284c58d0baff30ac65e2/README.md)
- **Sanctions.** The public site contains two static replays. The project reports 984/984 regression tests passed at a private development revision. The documented nine-scenario acceptance review records 2 pass, 6 partial, and 1 untested. Jurisdiction-specific legal outcomes remain unverified. [Validation record](https://github.com/affissouachirou-byte/ai-sanctions-compliance-assistant-portfolio/blob/fd59b26cfe381d2572742b055987f7f7f8357a04/docs/VALIDATION_AND_LIMITATIONS.md) · [Pages deployment](https://github.com/affissouachirou-byte/ai-sanctions-compliance-assistant-portfolio/actions/runs/46172097654)
- **Snowflake and dbt.** The documented guided sandbox run recovered from an intentionally invalid input and reconciled 15 records across Bronze, Silver, and Gold. The run included a task-creation correction now present in the repository. [Sandbox validation](https://github.com/affissouachirou-byte/fcc-snowflake-dbt-pipeline/blob/4ea8b17cb1344bf186a81d6a3231416f2d10efa5/docs/validation.md)
- **Databricks.** The historical benchmark used controlled replication to scale from 1 million to 10 million raw transactions. Matched alerts rose from 200,000 to 2 million, with unchanged rounded channel rates. The published figures come from the original notebook run. [Validation notes](https://github.com/affissouachirou-byte/fcc-databricks-scalability/blob/4e69ccea191131f854af05289423fa7e533a0e9e/results/validation.md)

## Engineering capabilities

Python · Pandas · SQL · PySpark · Databricks · Delta Lake · Snowflake · dbt · DuckDB · Streamlit · FastAPI · Pydantic · LLM APIs · Structured outputs · pytest · Evidence provenance · Regulatory research workflows

## Responsible AI and control principles

- Human-led assessment and decision-making. Sanctions clearance and final compliance disposition stay with authorised reviewers.
- Separation of deterministic calculations, AI-generated drafts and verified evidence.
- Explicit source provenance, uncertainty, validation boundaries and reproducibility limitations.
- All published scenarios use synthetic data.

## Interactive demonstrations

- **[FCC Analytics Lab](https://fcc-analytics-lab-achirou.streamlit.app/)** · Compare screening thresholds and inspect the records that change decisions.
- **[KYC Review Assistant](https://fcc-kyc-review-assistant.streamlit.app/)** · Run a deterministic assessment of one synthetic customer case.
- **[Transaction Risk Pattern Flagger](https://fcc-transaction-risk-pattern-flagger.streamlit.app/)** · Select one of three synthetic customer-month cases and inspect the supporting evidence.
- **[Sanctions Compliance Assistant](https://affissouachirou-byte.github.io/ai-sanctions-compliance-assistant-portfolio/)** · Explore two read-only replays covering ownership, regulatory evidence, and identity ambiguity.

The public demos show deterministic outputs or precomputed replays. All projects are scoped to learning and portfolio demonstration.
