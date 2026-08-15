# Problem Statement 04: Autonomous ESG & Carbon Accounting Compliance Copilot

## 1. Challenge Overview
* **Track**: Lyzr (Enterprise-Governed Agentic AI)
* **Challenge ID**: `PS-LYZR-04`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: ClimateTech / Sustainability / FinTech Compliance

---

## 2. Executive Summary & Problem Context
Under new global regulatory frameworks (such as the EU Corporate Sustainability Due Diligence Directive, CSRD, and SEC Climate Disclosure rules), enterprises face severe financial penalties for greenwashing and inaccurate greenhouse gas (GHG) accounting. Calculating Scope 1 (direct), Scope 2 (electricity), and Scope 3 (supply chain) emissions requires aggregating messy data across utility bills, freight manifests, flight receipts, and ERP ledgers.

Current LLM implementations struggle with:
1. **Mathematical Accuracy**: General LLMs fail at complex unit conversions ($MWh \to CO_2e$, Gallons of Jet Fuel $\to MTCO_2e$) and emission factor lookups (EPA, DEFRA, GHG Protocol).
2. **Auditability**: Every calculated metric must link directly to an immutable source record and official conversion standard for external Big 4 auditors.
3. **Data Privacy**: Internal financial and supplier pricing data must remain protected during ingestion.

### The Opportunity
Build an autonomous ESG compliance and carbon accounting copilot using **Lyzr Data Analysis Agent** and **Lyzr Agent API**. The copilot will ingest diverse enterprise invoices, ERP records, and logistics logs, apply deterministic GHG conversion formulas with EPA/DEFRA emission factor registries, detect greenwashing anomalies, and output an audit-ready CSRD/SEC sustainability filing.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart LR
    Docs[Utility Bills / Invoices / Freight Logs] --> Ingest[Lyzr Document & Tabular Ingestion]
    
    subgraph Lyzr ESG Governance Engine
        Ingest --> CategorizationAgent[Lyzr Scope 1/2/3 Categorization Agent]
        CategorizationAgent --> EmissionFactorAgent[Lyzr DEFRA/EPA Emission Factor Agent]
        
        EmissionFactorAgent --> MathVerificationTool[Deterministic Formula Calculation Tool]
        MathVerificationTool --> AnomalyAgent[Lyzr Greenwashing & Outlier Detection Agent]
        
        AnomalyAgent --> LyzrSafeAI[Lyzr Safe AI: Formula & PII Verification]
        LyzrSafeAI --> ReportAgent[CSRD / SEC Climate Disclosure Agent]
    end
    
    ReportAgent --> AuditorDossier[Interactive Auditor Dossier & XBRL-Ready Report]
    ReportAgent --> AIMS[Lyzr AIMS Governance Log]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Multi-Source Data Ingestion**: Ingest CSV/Excel ERP data, utility PDF receipts, and travel logs.
- [ ] **Automated Scope 1/2/3 Categorization**: Accurately classify spending line items into GHG Protocol scopes.
- [ ] **Deterministic Emission Factor Matching**: Programmatically bind activities to official emission factor tables (e.g., EPA eGRID, DEFRA 2024).
- [ ] **Lyzr Safe AI Mathematical Guardrails**: Ensure arithmetic calculations are delegated to deterministic code tools rather than hallucinated LLM token approximations.
- [ ] **Audit Trail & Proof Report**: Interactive summary linking every calculated ton of $CO_2e$ to its raw invoice source with formula breakdowns.

### Stretch Goals & Advanced Capabilities
- [ ] **Decarbonization Scenario Simulator**: What-if analysis agent recommending ROI-optimized decarbonization levers (e.g., switching data centers to 100% renewable regions).
- [ ] **Supply Chain Supplier Outreach Agent**: Automated agent drafting clarification emails to Tier-2 suppliers with missing emissions disclosures.
- [ ] **Interactive Carbon Dashboard**: Modern visualization displaying Scope breakdowns, uncertainty bounds, and audit lineage.

---

## 5. Key Lyzr Capabilities to Leverage
* **`Lyzr Data Analysis Agent`**: Process tabular financial and emissions datasets.
* **`Lyzr Safe AI Module`**: Guarantee mathematical integrity and protect supplier pricing PII.
* **`Lyzr Agent Studio`**: Build reusable agent templates for different regulatory jurisdictions (CSRD vs SEC).

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Lyzr Architecture & Tool Calling** | 30% | Seamless delegation between Lyzr agents and deterministic calculation tools. |
| **Emission Calculation Accuracy** | 30% | Correct GHG protocol methodology, unit conversions, and zero greenwashing hallucinations. |
| **Auditability & Traceability** | 20% | Clear lineage from final emission figures back to raw source documents. |
| **Sustainability Dashboard UX** | 20% | Clean, actionable dashboard for Chief Sustainability Officers (CSOs) and auditors. |

---

## 7. Starter Guide & Boilerplate Code
```python
from lyzr_agent_api.client import AgentAPI

client = AgentAPI(x_api_key="YOUR_LYZR_API_KEY")

esg_agent = client.create_agent_endpoint(
    json_body={
        "name": "ESG_Carbon_Auditor",
        "system_prompt": """You are an accredited GHG Protocol Carbon Accounting Auditor.
        1. Classify inputs into Scope 1, Scope 2 (Location vs Market based), or Scope 3.
        2. Query the official EPA/DEFRA tool for emission factors.
        3. Never compute arithmetic in natural language; always invoke the verified calculation tool.
        4. Produce an audit breakdown with exact formula citations."""
    }
)
```
