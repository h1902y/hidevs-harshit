# Problem Statement 05: Safe Wealth Advisory & Governed Portfolio Rebalancer

## 1. Challenge Overview
* **Track**: Lyzr (Enterprise-Governed Agentic AI)
* **Challenge ID**: `PS-LYZR-01` -> `PS-LYZR-05`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: WealthTech / FinTech / Private Banking

---

## 2. Executive Summary & Problem Context
Registered Investment Advisors (RIAs) and wealth managers manage thousands of client portfolios, balancing personalized risk tolerance (KYC), tax-loss harvesting opportunities, asset allocation models, and strict regulatory compliance (FINRA / SEC Suitability Rules).

Deploying autonomous agents in wealth management is restricted by major industry roadblocks:
1. **Unsuitability & Fiduciary Liability**: Recommending high-risk or prohibited assets to conservative retirees triggers immediate regulatory action and fiduciary lawsuits.
2. **Deterministic Execution**: Portfolio rebalancing involves real financial trades; allocation rebalancing must obey strict percentage bounds without drift or rounding errors.
3. **Audit Trails**: Every recommendation must feature documented suitability reasoning matched against the client's current Investment Policy Statement (IPS).

### The Opportunity
Build a governed, multi-agent wealth advisory and portfolio rebalancing assistant using **Lyzr Agent API** and **Lyzr Safe AI**. The platform combines KYC profiling, market condition analysis, deterministic tax-aware rebalancing algorithms, and FINRA suitability guardrails to produce auditable trade proposals for human advisor approval.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    ClientProfile[Client IPS, KYC Risk Profile & Current Holdings] --> Ingest[Lyzr Wealth Advisory Environment]
    MarketFeed[Live / Mock Market Prices & Yields] --> Ingest
    
    subgraph Lyzr Governed Wealth Advisory Mesh
        Ingest --> ProfilerAgent[Lyzr Fiduciary Profiler Agent]
        Ingest --> MarketAnalysisAgent[Lyzr Macro & Asset Allocation Agent]
        
        ProfilerAgent --> RebalancerAgent[Lyzr Tax-Aware Rebalance Agent]
        MarketAnalysisAgent --> RebalancerAgent
        
        RebalancerAgent --> MathEngine[Deterministic Quadratic Optimizer Tool]
        MathEngine --> ComplianceAgent[Lyzr FINRA Suitability & Safe AI Agent]
        
        ComplianceAgent --> SuitabilityGate{Passes Strict IPS Bounds?}
        SuitabilityGate -- Pass --> ProposalAgent[Trade Proposal & Rationale Generator]
        SuitabilityGate -- Fail --> RebalancerAgent
    end
    
    ProposalAgent --> AdvisorPortal[RIA Advisor Dashboard + 1-Click Approval]
    ProposalAgent --> AIMS[Lyzr AIMS Compliance Ledger]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Client Profiling & IPS Parsing**: Extract risk scores (1–10), time horizon, liquidity needs, and tax bracket from client profile data.
- [ ] **Deterministic Rebalancing Tool**: Implement a portfolio rebalancing engine that calculates exact buy/sell share orders to match target allocation (Equities, Fixed Income, Commodities, Cash).
- [ ] **Lyzr Safe AI Suitability Guardrails**: Hard policy limits enforcing that:
  - Conservative profiles cannot have >20% equity exposure.
  - Prohibited asset classes (e.g., meme coins, speculative options) are completely blocked.
  - Cash buffers for emergency funds are preserved.
- [ ] **Advisor Briefing & Trade Proposal**: Generate a structured trade recommendation with clear suitability justifications and estimated tax implications.
- [ ] **Lyzr AIMS Audit Trail**: Log complete reasoning chains for regulatory compliance.

### Stretch Goals & Advanced Capabilities
- [ ] **Tax-Loss Harvesting Agent**: Proactively identify positions with capital losses to offset realized capital gains.
- [ ] **Market Shock Stress-Tester**: Agent that stress-tests the proposed portfolio against historical crises (2008 Crash, 2020 COVID shock, 2022 Inflation surge).
- [ ] **Interactive RIA Client Portal**: Web dashboard allowing wealth managers to inspect agent rationales and trigger 1-click trade executions.

---

## 5. Key Lyzr Capabilities to Leverage
* **`Lyzr Safe AI Module`**: Enforce FINRA/SEC financial advisory guardrails and prevent out-of-policy asset recommendations.
* **`Lyzr Agent API`**: Coordinate multi-agent communication between market analysis, client profiling, and compliance checking.
* **`Lyzr AIMS`**: Provide verifiable records for SEC compliance examinations.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Lyzr Framework Integration** | 30% | Native utilization of Lyzr Agent API, Safe AI boundaries, and AIMS audit persistence. |
| **Financial Logic & Suitability Safety** | 30% | Zero violations of client risk parameters; accurate portfolio mathematics. |
| **Code Modularity & Test Coverage** | 20% | Clean codebase, robust unit tests on portfolio math and policy boundary breaches. |
| **Wealth Manager UI/UX** | 20% | Professional RIA interface displaying asset allocations, tax impacts, and audit dossiers. |

---

## 7. Starter Guide & Boilerplate Code
```python
from lyzr_agent_api.client import AgentAPI

client = AgentAPI(x_api_key="YOUR_LYZR_API_KEY")

wealth_env = client.create_environment_endpoint(
    json_body={
        "name": "Wealth_Management_Env",
        "features": [
            {
                "type": "SAFE_AI",
                "config": {
                    "fiduciary_suitability_check": True,
                    "block_high_risk_assets": True,
                    "enforce_deterministic_calculations": True
                }
            }
        ],
        "tools": ["portfolio_optimizer", "tax_harvesting_calculator"]
    }
)
```
