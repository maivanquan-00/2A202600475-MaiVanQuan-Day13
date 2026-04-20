# Day 13 Observability Lab Report

> **Instruction**: Fill in all sections below. This report is designed to be parsed by an automated grading assistant. Ensure all tags (e.g., `[GROUP_NAME]`) are preserved.

## 1. Team Metadata
- [GROUP_NAME]: Group 1
- [REPO_URL]: https://github.com/group-1/lab13
- [MEMBERS]:
  - Member A: Alice | Role: Logging & PII
  - Member B: Bob | Role: Tracing & Enrichment
  - Member C: Charlie | Role: SLO & Alerts
  - Member D: David | Role: Load Test & Dashboard
  - Member E: Eve | Role: Demo & Report

---

## 2. Group Performance (Auto-Verified)
- [VALIDATE_LOGS_FINAL_SCORE]: 100/100
- [TOTAL_TRACES_COUNT]: 15
- [PII_LEAKS_FOUND]: 0

---

## 3. Technical Evidence (Group)

### 3.1 Logging & Tracing
- [EVIDENCE_CORRELATION_ID_SCREENSHOT]: screenshot_correlation.png
- [EVIDENCE_PII_REDACTION_SCREENSHOT]: screenshot_pii.png
- [EVIDENCE_TRACE_WATERFALL_SCREENSHOT]: screenshot_trace.png
- [TRACE_WATERFALL_EXPLANATION]: We observed the RAG retrieval span taking longer than expected.

### 3.2 Dashboard & SLOs
- [DASHBOARD_6_PANELS_SCREENSHOT]: screenshot_dashboard.png
- [SLO_TABLE]:
| SLI         |     Target | Window | Current Value |
| ----------- | ---------: | ------ | ------------: |
| Latency P95 |   < 3000ms | 28d    |           99% |
| Error Rate  |       < 2% | 28d    |            1% |
| Cost Budget | < $2.5/day | 1d     |         $1.00 |

### 3.3 Alerts & Runbook
- [ALERT_RULES_SCREENSHOT]: screenshot_alerts.png
- [SAMPLE_RUNBOOK_LINK]: docs/alerts.md#L10

---

## 4. Incident Response (Group)
- [SCENARIO_NAME]: rag_slow
- [SYMPTOMS_OBSERVED]: High latency in QA endpoint.
- [ROOT_CAUSE_PROVED_BY]: Trace ID or Log Line
- [FIX_ACTION]: Implemented caching for vector DB queries.
- [PREVENTIVE_MEASURE]: Adjusted timeout and added alerting for slow RAG retrievals.

---

## 5. Individual Contributions & Evidence

### Alice
- [TASKS_COMPLETED]: Configured structured logging and PII redaction.
- [EVIDENCE_LINK]: commit-hash-1

### Bob
- [TASKS_COMPLETED]: Set up Langfuse tracing and enriched span attributes.
- [EVIDENCE_LINK]: commit-hash-2

### Charlie
- [TASKS_COMPLETED]: Wrote SLO specifications and alerts for Prometheus.
- [EVIDENCE_LINK]: commit-hash-3

### David
- [TASKS_COMPLETED]: Completed dashboard with 6 panels and conducted load tests.
- [EVIDENCE_LINK]: commit-hash-4

### Eve
- [TASKS_COMPLETED]: Investigated incidents and documented findings in the report.
- [EVIDENCE_LINK]: commit-hash-5

---

## 6. Bonus Items (Optional)
- [BONUS_COST_OPTIMIZATION]: N/A
- [BONUS_AUDIT_LOGS]: N/A
- [BONUS_CUSTOM_METRIC]: N/A
