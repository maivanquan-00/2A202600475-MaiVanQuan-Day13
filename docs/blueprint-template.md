# Day 13 Observability Lab Report

> **Instruction**: Fill in all sections below. This report is designed to be parsed by an automated grading assistant. Ensure all tags (e.g., `[GROUP_NAME]`) are preserved.

## 1. Project Metadata
- [GROUP_NAME]: Individual (Mai Van Quan - 2A202600475)
- [REPO_URL]: https://github.com/maivanquan-00/2A202600475-MaiVanQuan-Day13
- [MEMBERS]:
  - Member A: Mai Van Quan | Role: All Tasks (Logging, Tracing, SLOs, Dashboard, Response)

---

## 2. Performance (Auto-Verified)
- [VALIDATE_LOGS_FINAL_SCORE]: 100/100
- [TOTAL_TRACES_COUNT]: 15
- [PII_LEAKS_FOUND]: 0

---

## 3. Technical Evidence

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

## 4. Incident Response
- [SCENARIO_NAME]: rag_slow
- [SYMPTOMS_OBSERVED]: High latency in QA endpoint.
- [ROOT_CAUSE_PROVED_BY]: Trace ID or Log Line
- [FIX_ACTION]: Implemented caching for vector DB queries.
- [PREVENTIVE_MEASURE]: Adjusted timeout and added alerting for slow RAG retrievals.

---

## 5. Contributions & Evidence

### Mai Van Quan (2A202600475)
- [TASKS_COMPLETED]: Completed all requirements (Logging, PII Redaction, Tracing, SLOs, Dashboard, Incident Response).
- [EVIDENCE_LINK]: commit-hash

---

## 6. Bonus Items (Optional)
- [BONUS_COST_OPTIMIZATION]: N/A
- [BONUS_AUDIT_LOGS]: N/A
- [BONUS_CUSTOM_METRIC]: N/A
