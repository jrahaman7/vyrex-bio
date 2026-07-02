<div align="center">

# Vyrex BIO™

### Predictive-to-Prescriptive Clinical AI for chronic disease

Explainable, standards-aligned clinical decision support — staging risk with **CRM-7B**, ranking care with the **DTRE** engine, and keeping a **human in the loop** on every decision.

[Live product demo](https://vyrex-bio.vercel.app) · [Investor page](https://vyrex-invest.vercel.app)

</div>

---

> **Research-stage proof-of-concept.** This is a public **showcase** repository. It contains architecture documentation, a safe front-end demo (mock data + stubbed engine), and the public investor site. It does **not** contain the trained model, the DTRE ranking internals, training data/pipelines, or any credentials. See [What's not here](#-whats-not-here). Not a validated clinical tool. Not for clinical use.

## What Vyrex BIO does

Vyrex BIO turns routine lab data into an explainable, standards-coded, physician-signed order — in seconds.

```
FHIR ingest  →  CRM-7B staging  →  DTRE ranking  →  SHAP explain  →  MD accept / modify / reject
```

- **CRM-7B** — predictive staging model. Stages disease severity + calibrated deterioration risk from a 7-lab FHIR vector. (POC metrics: test ROC-AUC 0.756, PR-AUC 0.898, Brier 0.183, n=146, on the open UCI ILPD cohort.)
- **DTRE** — Decision-Theoretic Recommendation Engine. Ranks literature-anchored next-best-actions by clinical priority; every action requires human sign-off.
- **SHAP + Model Council** — explains every score; multiple models cross-check and escalate to a specialist when they disagree.

## Repository contents

| Path | What it is |
|---|---|
| [`docs/`](docs/) | Architecture overview, API shape, standards & compliance, roadmap |
| [`demo/`](demo/) | Safe front-end demo — **mock data + stubbed engine** (no real IP) |
| [`raise-site/`](raise-site/) | Public investor / community-round site source |
| [`SECURITY.md`](SECURITY.md) | Responsible disclosure |
| [`LICENSE`](LICENSE) | License for the public showcase materials |

## Run the demo

The demo is a static, self-contained page — no build, no keys, no backend.

```bash
# open directly
open demo/index.html            # macOS
# or serve it
python3 -m http.server -d demo 8080   # then visit http://localhost:8080
```

The demo's "engine" is a **stub**: it returns canned, illustrative results from mock patients. It demonstrates the UX and the standards-coded output shape — not the real model.

## Standards & compliance (by design)

- **Interoperability:** HL7 FHIR R4, HL7 v2, SNOMED CT, LOINC, ICD-10-CM, RxNorm, USCDI, SMART on FHIR.
- **Privacy & security:** HIPAA (Privacy + Security Rules), BAA-eligible on Google Cloud, de-identification, encryption at rest/in transit, audit logging, SOC 2 path, HITRUST alignment.
- **Regulatory posture:** designed as **Non-Device Clinical Decision Support** (explainable, human-in-the-loop) per the FDA's 21st Century Cures Act criteria.

See [`docs/standards-and-compliance.md`](docs/standards-and-compliance.md).

## 🔒 What's *not* here

To protect the platform's core IP, this public repository intentionally **excludes**:

- ❌ The trained **CRM-7B model** and weights / checkpoints
- ❌ The proprietary **DTRE ranking logic** internals
- ❌ **Training data and data pipelines** (feature engineering, training scripts)
- ❌ Any **credentials, keys, GCP configs, or infrastructure secrets**

The demo uses mock data and a stubbed engine so the experience can be shown without exposing any of the above.

## About

Built from doctoral research (GGU DBA 9000). Vyrex BIO™ Labs Inc. (research-stage).

## Disclaimer

Research-stage proof-of-concept. Not a validated clinical output, not an FDA-cleared device, not for clinical use. Nothing in this repository is an offer to sell securities or investment advice.
