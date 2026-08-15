# Problem Statement 01: Governed Clinical Trial Patient Screening & Regulatory Audit Agent

## 1. Challenge Overview
* **Track**: Lyzr (Enterprise-Governed Agentic AI)
* **Challenge ID**: `PS-LYZR-01`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: HealthTech / BioPharma / Clinical Research

---

## 2. Executive Summary & Problem Context
Clinical trial recruitment is one of the biggest bottlenecks in bringing life-saving therapeutics to market—accounting for up to 40% of total trial delays. Clinical research coordinators must manually parse complex, 100+ page Clinical Trial Protocols (containing stringent Inclusion/Exclusion criteria) against unstructured Electronic Health Records (EHR) and lab reports.

Standard LLM solutions fail in this domain because:
1. **Hallucination Risk**: An agent misinterpreting a biomarker or dosage threshold could enroll an ineligible patient, risking patient safety or invalidating multi-million-dollar FDA trials.
2. **HIPAA & PHI Breaches**: Clinical records contain sensitive protected health information that cannot leak into agent logs or third-party training pipelines.
3. **Lack of Regulatory Audit Trails**: Regulators (FDA 21 CFR Part 11) require an immutable, step-by-step reasoning log explaining *why* an agent deemed a patient eligible or ineligible.

### The Opportunity
Build an autonomous, multi-agent clinical screening platform powered by **Lyzr Agent API** and **Lyzr Safe AI**. The system must ingest raw clinical trial protocols and de-identified patient EHRs, run multi-stage deterministic criteria matching, suppress hallucinations, redact PHI, and generate FDA-compliant audit dossiers.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    EHR[Unstructured Patient EHR / Lab Data] --> Ingest[Lyzr Environment Ingestion Layer]
    Protocol[Clinical Trial Protocol PDF] --> Parser[Protocol Criteria Extraction Agent]
    
    subgraph Lyzr Multi-Agent Screening Mesh
        Parser --> CriteriaSchema[Structured Inclusion/Exclusion Schema]
        Ingest --> PHIFilter[Lyzr Safe AI: PHI Scrubbing & Normalization]
        
        PHIFilter --> MatcherAgent[Biomarker & History Screening Agent]
        CriteriaSchema --> MatcherAgent
        
        MatcherAgent --> MedicalSafetyAgent[Lyzr Medical Safety & Contraindication Agent]
        MedicalSafetyAgent --> AuditorAgent[Lyzr Regulatory Audit & Dossier Agent]
    end
    
    AuditorAgent --> DecisionDossier[FDA-Compliant Audit Dossier + Match Score]
    AuditorAgent --> AIMS[Lyzr AIMS Event Stream]
```

### Key Components
1. **Protocol Criteria Agent**: Parses inclusion/exclusion rules into structured JSON conditions (e.g., `eGFR > 60 mL/min`, `HbA1c between 7.0% and 9.5%`, `No prior immunotherapy within 6 months`).
2. **Medical Safety Agent (Lyzr Safe AI)**: Validates criteria evaluations against medical ontologies (SNOMED, ICD-10, LOINC) to prevent hallucinated lab value conversions.
3. **Regulatory Audit Agent**: Generates a tamper-evident audit record mapping every inclusion/exclusion decision to explicit text snippets in the source EHR.

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Multi-Format Ingestion**: Ingest clinical protocol PDFs and synthetic EHR records (JSON/text/PDF).
- [ ] **Lyzr Triad Implementation**: Clean separation of `Environment` (data access tools, medical dictionaries), `Agent` (persona, reasoning instructions), and `Inference` (structured JSON outputs).
- [ ] **Lyzr Safe AI Integration**: Automated PII/PHI scrubbing before inference, ensuring zero unmasked patient identifiers in logs.
- [ ] **Deterministic Criteria Scoring**: Output a structured eligibility report indicating `ELIGIBLE`, `INELIGIBLE`, or `REQUIRES_HUMAN_OVERVIEW` with exact confidence scores.
- [ ] **Audit Dossier Generation**: Export a PDF/JSON audit dossier with citations for each criteria evaluation.

### Stretch Goals & Advanced Capabilities
- [ ] **Human-in-the-Loop (HITL) Protocol**: Webhook mechanism pausing execution when agent confidence drops below 90%, notifying the clinical coordinator.
- [ ] **Synthetic Data Generator**: Seed generator producing synthetic FHIR patient records with tricky borderline medical histories for stress-testing.
- [ ] **Lyzr AIMS Live Dashboard**: Real-time observability dashboard displaying agent decision paths, token metrics, and compliance logs.

---

## 5. Key Lyzr Capabilities to Leverage
* **`Lyzr Safe AI Module`**: Configure strict safety and redaction policies within the Lyzr Environment.
* **`Lyzr Agent API`**: Programmatic creation, configuration, and execution of multi-agent workflows.
* **`AIMS Governance Layer`**: Capturing verifiable execution trails for clinical compliance.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Lyzr Ecosystem Depth** | 30% | Native use of Lyzr Agent API, Safe AI modules, multi-agent orchestration, and AIMS logging. |
| **Medical Accuracy & Safety** | 30% | Zero hallucination on lab numbers/thresholds; strict compliance handling and PHI redaction. |
| **Architecture & Code Quality** | 20% | Modular Python/TypeScript codebase, clean schema definitions, error resilience. |
| **Clinical Coordinator UX** | 20% | Clear UI for doctors/coordinators displaying highlighted EHR evidence and audit trails. |

---

## 7. Starter Guide & Boilerplate Code
```python
import os
from lyzr_agent_api.client import AgentAPI
from lyzr_agent_api.models.environment import EnvironmentConfig

client = AgentAPI(x_api_key=os.environ.get("LYZR_API_KEY"))

# 1. Create Safe Clinical Environment
clinical_env = client.create_environment_endpoint(
    json_body={
        "name": "Clinical_Screening_Env",
        "features": [
            {
                "type": "SAFE_AI",
                "config": {
                    "redact_phi": True,
                    "toxicity_filter": True,
                    "strict_schema_enforcement": True
                }
            }
        ],
        "tools": ["pdf_extractor", "loinc_lab_lookup"]
    }
)

# 2. Define Regulatory Screening Agent
screening_agent = client.create_agent_endpoint(
    json_body={
        "name": "Clinical_Screening_Auditor",
        "env_id": clinical_env.response.env_id,
        "system_prompt": """You are an FDA-compliant Clinical Trial Screening Agent.
        Analyze the patient EHR strictly against the provided trial criteria.
        Cite exact EHR source lines for every Inclusion/Exclusion decision.
        If any lab result is ambiguous, mark status as REQUIRES_HUMAN_OVERVIEW."""
    }
)
```
