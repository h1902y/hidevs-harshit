# Problem Statement 03: Zero-Trust Healthcare & FinTech PII Scrubbing & DLP Gateway

## 1. Challenge Overview
* **Track**: Enkrypt AI (LLM Security & Guardrails)
* **Challenge ID**: `PS-ENKRYPT-03`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Data Privacy / Healthcare (HIPAA) / FinTech (GLBA/GDPR)

---

## 2. Executive Summary & Problem Context
Healthcare providers, insurers, and financial institutions are eager to use foundation models (like GPT-4o or Claude 3.5 Sonnet) for summarizing medical charts, underwriting claims, and processing financial loans. However, transmitting unencrypted Protected Health Information (PHI) or Personally Identifiable Information (PII) violates HIPAA, GDPR, and PCI-DSS, exposing organizations to millions of dollars in fines.

Simple regex maskers fail because:
1. **Contextual PII**: PII is often buried in unstructured narrative text (e.g., "The patient, whose mother works at St. Jude's and lives on Maple Ave near the 4th precinct...").
2. **Reversible Tokenization (De-Anonymization)**: An agent needs to process the reasoning on masked tokens (e.g., `[PATIENT_ID_A]`, `[DR_NAME_B]`), and the final response must be reversibly de-anonymized only on the secure internal client side.
3. **Multi-Jurisdiction Compliance**: Different compliance standards mandate distinct redaction rules (30+ entity categories including SSNs, medical record numbers, IBANs, biometric identifiers).

### The Opportunity
Build a bidirectional, zero-trust Data Loss Prevention (DLP) proxy using **Enkrypt AI Sanguard Mutation Mode** and **Secure Token Vault**. The gateway intercepts outbound prompts, replaces 30+ categories of PII/PHI with contextual cryptographic synthetic tokens before reaching external LLMs, and re-hydrates the response with original entities upon return—guaranteeing 100% data privacy compliance.

---

## 3. Technical Architecture & System Design

```mermaid
sequenceDiagram
    autonumber
    actor Doctor as Doctor / Financial Analyst
    participant DLP as Enkrypt Zero-Trust DLP Gateway
    participant Vault as Secure In-Memory Token Vault
    participant Enkrypt as Enkrypt Sanguard Mutation Engine
    participant LLM as External Public LLM (e.g. OpenAI)

    Doctor->>DLP: Submit Patient Medical Chart (Raw PHI & Symptoms)
    DLP->>Enkrypt: Request Mutation (30+ PII/PHI Categories)
    Enkrypt-->>DLP: Mutated Text + Entity Map
    
    DLP->>Vault: Store Entity Map (Hash Token -> Real PHI)
    
    DLP->>LLM: Send Fully Anonymized Chart ([PATIENT_1], [DR_2], [DOB_3])
    LLM-->>DLP: Clinical Summary with Anonymized Tokens
    
    DLP->>Vault: Retrieve Original Entity Mappings
    DLP->>DLP: Re-Hydrate Clinical Summary
    DLP-->>Doctor: Secure Patient Summary with Restored PHI
    DLP->>DLP: Log Zero-Leakage Audit Proof
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Enkrypt Mutation Mode Integration**: Ingest unstructured clinical/financial notes and mutate 30+ entity categories (Names, SSNs, MRNs, Phone, Email, Addresses, Credit Cards) using Enkrypt AI.
- [ ] **Cryptographic Token Vault**: Secure, ephemeral in-memory mapping table storing de-identified token bindings.
- [ ] **Bidirectional De-Anonymization**: Intercept LLM responses and restore original entities into the final output without LLM knowledge.
- [ ] **Zero-Leakage Guarantee**: Verification test showing that upstream LLM logs receive strictly zero real-world PII/PHI values.
- [ ] **Compliance Audit Logger**: Export immutable logs verifying redaction events for HIPAA / GDPR auditors.

### Stretch Goals & Advanced Capabilities
- [ ] **Differential Privacy Injection**: Add controlled mathematical noise to numeric financial figures (e.g., perturbing account balances by $\pm 2\%$) while preserving analytical reasoning.
- [ ] **On-Premise Vault Deployment**: Dockerized HashiCorp Vault integration for storing entity mapping keys with auto-expiry (TTL).
- [ ] **Doctor / Compliance Officer Portal**: Modern UI allowing compliance teams to review redaction logs, entity confidence scores, and audit certificates.

---

## 5. Key Enkrypt AI Capabilities to Leverage
* **`Sanguard Mutation Mode`**: Real-time identification and replacement of 30+ PII/PHI categories.
* **`High-Speed Entity Tagging`**: Sub-100ms processing suitable for real-time interactive chats.
* **`Compliance Telemetry`**: Structured logging mapped to HIPAA, GDPR, and PCI-DSS frameworks.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Enkrypt AI Mutation Depth** | 30% | Flawless utilization of Enkrypt Mutation Mode and entity classification. |
| **Privacy & Reversible Accuracy** | 30% | 100% redaction of complex contextual PII; 100% faithful re-hydration in responses. |
| **Security Architecture & Vault Safety**| 20% | Zero-trust token storage, ephemeral TTL keys, and tamper-evident audit logs. |
| **Developer Experience & UI** | 20% | Clean, drop-in SDK/proxy design with intuitive compliance monitoring dashboard. |

---

## 7. Starter Guide & Boilerplate Code
```python
import os
import requests

ENKRYPT_API_KEY = os.environ.get("ENKRYPT_API_KEY")

def redact_and_tokenize(raw_clinical_text: str):
    # Call Enkrypt AI Sanguard in MUTATE mode
    response = requests.post(
        "https://api.enkryptai.com/v1/guardrails/evaluate",
        headers={"Authorization": f"Bearer {ENKRYPT_API_KEY}"},
        json={
            "prompt": raw_clinical_text,
            "policies": ["PII_REDACTION", "PHI_HEALTHCARE", "FINANCIAL_IDENTIFIERS"],
            "mode": "MUTATE"
        }
    ).json()

    anonymized_prompt = response.get("mutated_prompt")
    entity_mappings = response.get("extracted_entities", {})
    return anonymized_prompt, entity_mappings
```
