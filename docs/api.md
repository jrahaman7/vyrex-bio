# API Shape (illustrative)

> Public interface shape only. The real inference service, model, and ranking logic are proprietary and not included. The demo uses a stubbed version of this contract.

## `POST /v1/evaluate`

Submit a FHIR-style observation bundle; receive an explainable, standards-coded recommendation set.

### Request

```json
{
  "patient": "VBX-1002",
  "age": 40,
  "sex": "male",
  "labs": {
    "total_bilirubin": 30.8,
    "direct_bilirubin": 18.3,
    "alt_sgpt": 110,
    "ast_sgot": 186,
    "alk_phosphatase": 285,
    "albumin": 2.7,
    "ag_ratio": 0.5
  }
}
```

### Response

```json
{
  "staging": { "stage": "F4", "severity_index": 0.99, "deterioration_risk": 1.0 },
  "council": { "agreement": "4/4", "status": "consensus" },
  "explanations": [
    { "feature": "alt_sgpt", "value": 110, "direction": "increases_risk" },
    { "feature": "direct_bilirubin", "value": 18.3, "direction": "increases_risk" },
    { "feature": "alk_phosphatase", "value": 285, "direction": "increases_risk" }
  ],
  "recommendations": [
    { "priority": "HIGH", "action": "Hepatology referral within 2 weeks", "code": "SNOMED CT 306138006" },
    { "priority": "HIGH", "action": "Fractionated bilirubin + abdominal ultrasound", "code": "LOINC 1968-7" }
  ],
  "requires_human_signoff": true
}
```

### Council disagreement (escalation)

When models disagree beyond tolerance, no recommendation is issued:

```json
{
  "staging": { "stage": "F2-F3", "confidence": "low" },
  "council": { "agreement": "2/4", "status": "split" },
  "recommendations": [],
  "escalate": true,
  "message": "Council disagreement — DTRE withheld. Escalate to specialist for manual staging."
}
```

Codes and values above are illustrative. Not for clinical use.
