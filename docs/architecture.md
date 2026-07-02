# Architecture Overview

> Public overview. Implementation internals of the model and the DTRE ranking are proprietary and not included.

## High-level pipeline

```
                ┌─────────────┐     ┌────────────┐     ┌────────────┐     ┌───────────┐     ┌──────────────┐
  EHR / Lab ──▶ │ FHIR ingest │ ──▶ │  CRM-7B    │ ──▶ │   DTRE     │ ──▶ │   SHAP    │ ──▶ │  Human review │
  (HL7v2/FHIR)  │  normalize  │     │  staging   │     │  ranking   │     │  explain  │     │  accept/mod/  │
                └─────────────┘     └────────────┘     └────────────┘     └───────────┘     │    reject     │
                                                                                            └──────────────┘
                                                                                                    │
                                                                                            audit log (all events)
```

## Components (public description)

### 1. Ingestion
- Accepts FHIR R4 `Observation` bundles (7-lab vector: total/direct bilirubin, ALT, AST, alk phosphatase, albumin, A/G ratio).
- Normalizes and validates against LOINC-coded observations.

### 2. CRM-7B — predictive staging *(model internals proprietary)*
- Input: the 7-lab vector.
- Output: fibrosis stage (F0–F4) + calibrated deterioration-risk probability + severity index.
- POC metrics: test ROC-AUC 0.756, PR-AUC 0.898, Brier 0.183 (n=146).

### 3. DTRE — Decision-Theoretic Recommendation Engine *(ranking logic proprietary)*
- Input: CRM-7B risk + stage + the lab vector.
- Output: ranked next-best-actions (HIGH / MEDIUM) each with a rationale and standards code.
- Guardrail: every action requires human Accept / Modify / Reject.

### 4. SHAP + Model Council
- SHAP surfaces the top-3 drivers behind each score.
- A council of models cross-checks; if they disagree beyond tolerance, the recommendation is **withheld** and the case escalates to a specialist.

### 5. Human-in-the-loop + audit
- Clinician signs off; accepted actions become a standards-coded order.
- Every accept/modify/reject event is logged for auditability.

## Reference deployment (Google Cloud)

| Layer | Services |
|---|---|
| Ingestion & interop | Cloud Healthcare API (FHIR store, HL7v2→FHIR, de-id), Pub/Sub, Cloud Storage (CMEK) |
| Model serving | Cloud Run (containerized CRM-7B + DTRE, scale-to-zero), Vertex AI, Artifact Registry |
| Data & explainability | BigQuery (features, SHAP, analytics), Cloud SQL (audit log), Looker |
| Security & governance | IAM + VPC Service Controls, Cloud KMS (CMEK), Cloud Audit Logs, BAA |

Runtime request path: `FHIR store → Pub/Sub → Cloud Run (CRM-7B + DTRE) → BigQuery → app/Looker`. PHI stays inside a VPC-SC perimeter; the public POC uses only the de-identified open UCI ILPD cohort (no PHI).
