# Vyrex BIO — Safe Demo

This is a **self-contained front-end demo** of the Vyrex BIO experience.

- **Mock data only** — illustrative patient personas (VBX-1002, VBX-1005, VBX-1010, VBX-1012, VBX-1099).
- **Stubbed engine** — staging, council, SHAP, and DTRE outputs shown here are **canned/pre-scripted**, not produced by the real CRM-7B model or DTRE ranking logic.
- **No backend, no keys, no build** — just open `index.html`.

## Run

```bash
open index.html                       # macOS
python3 -m http.server 8080           # then http://localhost:8080
```

## What it shows
- **Overview** tab: architecture, workflow, GCP artifacts, IRB summary, features, patient panel.
- **Live Session** tab: a doctor's visual prescriptive workflow — Model Council, Deep Research, an auto-looping live feed, clickable Accept/Modify/Reject, a per-persona FHIR labs panel, and a DTRE test-pilot persona picker (including a council-disagreement escalate-to-specialist case).

## What it is NOT
It does not contain the trained model, weights, DTRE ranking internals, training data, or any credentials. It is not a validated clinical tool and is not for clinical use.
