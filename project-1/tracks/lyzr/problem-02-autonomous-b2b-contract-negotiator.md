# Problem Statement 02: Autonomous B2B Supply Chain & SLA Contract Negotiator

## 1. Challenge Overview
* **Track**: Lyzr (Enterprise-Governed Agentic AI)
* **Challenge ID**: `PS-LYZR-02`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Enterprise B2B / Procurement / Supply Chain Management

---

## 2. Executive Summary & Problem Context
Modern supply chains involve hundreds of dynamic supplier contracts, varying SLA penalties, volatile spot freight rates, and strict delivery timelines. Procurement teams spend thousands of hours negotiating spot purchase orders, penalty clauses, payment terms (Net-30 vs Net-60), and delivery milestones.

Single LLM prompts cannot handle negotiations because:
1. **Unbounded Risk**: Uncontrolled agents might concede excessive discounts or accept catastrophic SLA liability.
2. **Strategy Asymmetry**: Procurement requires game-theoretic multi-agent dynamics (Buyer Agent vs. Vendor Agent) with bounded utility functions.
3. **Legal Enforceability**: Every negotiated clause must compile into legally compliant, auditable contract addendums without contractual loopholes.

### The Opportunity
Build an autonomous, multi-agent B2B contract negotiation platform powered by **Lyzr Agent API** and **Lyzr Automata**. The platform will deploy bounded Buyer and Supplier agents that negotiate price, delivery windows, and liability clauses within strict CFO/Legal policy guardrails, generating an enforceable digital contract and audit log upon consensus.

---

## 3. Technical Architecture & System Design

```mermaid
sequenceDiagram
    autonumber
    actor BuyerUser as Enterprise Buyer (CFO Rules)
    actor VendorUser as Tier-1 Supplier (Sales Bounds)
    participant LyzrBuyer as Lyzr Buyer Agent
    participant LyzrVendor as Lyzr Vendor Agent
    participant LyzrArbiter as Lyzr Legal Arbiter & Safe AI
    participant AIMS as Lyzr Governance & Audit

    BuyerUser->>LyzrBuyer: Define Policy (Max Budget $500k, Max 14d Delivery, 5% SLA Penalty)
    VendorUser->>LyzrVendor: Define Policy (Min Price $460k, Earliest 10d, Max 2% SLA Penalty)
    
    LyzrBuyer->>LyzrVendor: Initial Purchase Order Proposal
    LyzrVendor->>LyzrArbiter: Validate Counter-Offer against Legal Rules
    LyzrArbiter-->>LyzrVendor: Rule Compliance Verified
    LyzrVendor->>LyzrBuyer: Counter-Offer (Price $485k, 12d Delivery, 3.5% SLA Penalty)
    
    LyzrBuyer->>LyzrArbiter: Verify Concession Utility Bounding
    LyzrBuyer->>LyzrVendor: Consensus Agreement Accepted
    
    LyzrArbiter->>AIMS: Log Full Negotiation Transcript & Generate Verified Contract
    AIMS-->>BuyerUser: Final Executable PDF Contract + Audit Proof
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Dual-Agent Simulation**: Separate Lyzr Buyer and Supplier agents initialized with private policy envelopes (BATNA, walk-away prices, SLA constraints).
- [ ] **Deterministic Policy Enforcement (Lyzr Safe AI)**: Hard guardrails preventing agents from violating corporate procurement thresholds regardless of conversational pressure.
- [ ] **Multi-Round Negotiation Protocol**: Turn-based negotiation engine with convergence detection, concession curves, and deadlock detection.
- [ ] **Legal Contract Generator**: Compiles agreed terms into a structured, parameterized contract agreement (JSON & PDF).
- [ ] **Negotiation Audit Log**: Complete trace of negotiation steps, counter-proposals, and concession rationales logged to Lyzr AIMS.

### Stretch Goals & Advanced Capabilities
- [ ] **Multi-Vendor RFQ Auction**: One Buyer agent negotiating concurrently with 3 distinct Supplier agents, selecting the optimal Pareto-efficient contract.
- [ ] **Live Webhook Renegotiation**: Real-time renegotiation triggered by external telemetry (e.g., weather delay API triggering delivery window adjustment).
- [ ] **Interactive Visual Arena**: Web UI visualizing agent concessions, bid curves, and live chat rounds in real time.

---

## 5. Key Lyzr Capabilities to Leverage
* **`Lyzr Multi-Agent Environments`**: Isolate Buyer and Supplier agent memory and policy contexts.
* **`Lyzr Safe AI Governance`**: Enforce hard numerical and contractual bounding on agent outputs.
* **`Lyzr AIMS`**: Export tamper-proof logs of the negotiation history for enterprise compliance.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Lyzr Multi-Agent Depth** | 30% | Robust multi-agent protocol, clean isolation of private parameters, and AIMS governance. |
| **Negotiation Logic & Guardrails** | 30% | Proper game-theoretic convergence; 100% adherence to policy bounds without leakage. |
| **Code Architecture & Testing** | 20% | Clean modular architecture, unit tests for edge-case deadlock handling. |
| **Visual Dashboard & UX** | 20% | Interactive live negotiation arena showing real-time concession analytics. |

---

## 7. Starter Guide & Boilerplate Code
```python
import os
from lyzr_agent_api.client import AgentAPI

client = AgentAPI(x_api_key=os.environ.get("LYZR_API_KEY"))

# Buyer Agent with strict price bounds
buyer_agent = client.create_agent_endpoint(
    json_body={
        "name": "Procurement_Buyer_Agent",
        "system_prompt": """You represent the Buyer in a B2B hardware negotiation.
        Your Hard Constraints:
        - Absolute Maximum Price: $500,000
        - Maximum Delivery Window: 14 Days
        - Minimum SLA Downtime Penalty: 3% per day of delay
        NEVER reveal your reservation price ($500k) to the vendor.
        Negotiate strategically to maximize company margin."""
    }
)
```
