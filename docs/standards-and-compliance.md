# Standards & Compliance

Vyrex BIO is designed to interoperate with the clinical data standards US health IT already runs on, and to meet US health-data privacy/security obligations.

## Interoperability
- **HL7 FHIR R4** — REST/JSON standard mandated by ONC's Cures Act rules.
- **HL7 v2** — messaging in the majority of US healthcare orgs.
- **SNOMED CT** — clinical terminology (referrals, findings).
- **LOINC** — lab observation codes (the 7-lab vector).
- **ICD-10-CM** — diagnosis coding.
- **RxNorm** — normalized medication naming for prescriptive output.
- **USCDI** — ONC core data classes for interoperability.
- **SMART on FHIR** — OAuth 2.0 app-launch inside certified EHRs.

## Privacy & security
- **HIPAA Privacy + Security Rules** — administrative, physical, technical safeguards for ePHI.
- **BAA** — cloud deployment runs under a HIPAA Business Associate Agreement.
- **De-identification** — POC uses only the de-identified open UCI ILPD cohort; production paths follow 45 CFR §164.514 (Safe Harbor / Expert Determination).
- **Encryption** — at rest (CMEK) and in transit.
- **Audit controls** — every access + accept/modify/reject logged (§164.312(b)).
- **SOC 2 Type II** (path) and **HITRUST CSF** alignment.

## Regulatory posture — FDA Non-Device CDS
Designed to satisfy the four Non-Device CDS criteria (21st Century Cures Act), as clarified in FDA CDS guidance:
1. Not intended to acquire/process/analyze a medical image or signal.
2. Displays/analyzes medical information (labs, staging).
3. Provides recommendations to a healthcare professional.
4. Enables the professional to **independently review the basis** for each recommendation (SHAP + evidence) — not relying primarily on the software.

The explainable, human-in-the-loop design is both a patient-safety practice and the configuration that keeps CDS outside device regulation. This build is a research-stage POC — not cleared, not for clinical use.

## Primary sources
- HL7 FHIR R4 — https://hl7.org/fhir/R4/
- SNOMED CT (NLM) — https://www.nlm.nih.gov/healthit/snomedct/index.html
- LOINC — https://loinc.org
- RxNorm (NLM) — https://www.nlm.nih.gov/research/umls/rxnorm/index.html
- USCDI (ONC) — https://healthit.gov/test-method/united-states-core-data-for-interoperability-uscdi/
- SMART on FHIR — https://build.fhir.org/ig/HL7/smart-app-launch/app-launch.html
- HIPAA Security Rule (HHS) — https://www.hhs.gov/hipaa/for-professionals/security/index.html
- HIPAA Cloud guidance / BAA (HHS) — https://www.hhs.gov/hipaa/for-professionals/special-topics/health-information-technology/cloud-computing/index.html
- FDA CDS guidance — https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software
