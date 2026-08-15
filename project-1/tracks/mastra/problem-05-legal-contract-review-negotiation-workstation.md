# Problem Statement 05: Autonomous Legal Contract Review & Negotiation Workstation

## 1. Challenge Overview
* **Track**: Mastra (TypeScript AI Framework & Workflows)
* **Challenge ID**: `PS-MASTRA-05`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: LegalTech / Enterprise Contracts / Compliance

---

## 2. Executive Summary & Problem Context
Corporate legal teams are inundated with standard vendor contracts (Master Service Agreements, Non-Disclosure Agreements, Data Processing Addendums). Reviewing a 30-page enterprise MSA requires identifying non-standard indemnity clauses, checking uncapped liability terms, verifying governing law, and generating redlined counter-proposals adhering to corporate playbooks.

Current legal AI tools suffer from:
1. **Unstructured Review Outputs**: Raw chat suggestions are hard for legal counsel to incorporate into Microsoft Word/PDF redlines.
2. **Missing Risk Scoring & Evals**: Legal counsel needs quantifiable risk metrics across specific clause categories (e.g., Intellectual Property, Confidentiality, Warranties) rather than vague summaries.
3. **Complex Multi-Step DAGs**: Contract analysis requires parallel extraction of separate clause categories, cross-referencing against internal legal policy guidelines, and generating structured diffs.

### The Opportunity
Build an autonomous legal contract review and redlining workstation powered by **Mastra Workflows**, **Zod-typed Tools**, and **Mastra Live Evals**. The application parses raw PDF/DOCX contracts, executes parallel clause extraction, scores risk severity against company legal policies, generates track-changes redlines, and provides an interactive side-by-side legal review interface.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    ContractDoc[Raw Contract PDF / DOCX] --> IngestionStep[Mastra Ingestion & Section Chunking]
    
    subgraph Mastra Legal Analysis Workflow
        IngestionStep --> ParallelExtract[Step: .parallel - Extract & Classify Clauses]
        
        ParallelExtract --> IndemnityStep[Indemnity & Liability Reviewer]
        ParallelExtract --> IPStep[IP & Ownership Reviewer]
        ParallelExtract --> PrivacyStep[GDPR / Data Privacy Reviewer]
        
        IndemnityStep --> RiskAggregator[Step: Aggregate Risk Matrix & Compare against Playbook]
        IPStep --> RiskAggregator
        PrivacyStep --> RiskAggregator
        
        RiskAggregator --> RedlineGenerator[Step: Generate Precise Track-Changes Redlines]
        
        RedlineGenerator --> MastraEval[Step: Mastra Evals - Legal Precision & Clarity Scorer]
    end
    
    MastraEval --> LegalPortal[Interactive Legal Workstation & Redline Exporter]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Mastra Legal Workflow (DAG)**: Orchestrate parallel clause extraction and analysis using `@mastra/core` workflows.
- [ ] **Playbook Rule Matcher**: Compare contract clauses against a configurable corporate legal playbook (e.g., "Mutual Indemnification required; Liability capped at 2x Annual Contract Value").
- [ ] **Type-Safe Clause Extraction Tools**: Zod schemas structuring extracted clauses (clause type, extracted text, risk score 1-5, risk explanation, proposed replacement language).
- [ ] **Track-Changes Redline Generator**: Generate clear redline diffs (deleted text vs inserted replacement text) for high-risk clauses.
- [ ] **Mastra Legal Precision Scorer**: Custom evaluator scoring proposed redline clauses for grammatical precision and standard legal terminology.

### Stretch Goals & Advanced Capabilities
- [ ] **DOCX Track-Changes Export**: Export a genuine `.docx` document with embedded Microsoft Word track-changes markup.
- [ ] **Interactive Side-by-Side Reviewer UI**: Split-screen web interface showing original contract on the left, identified risks in the center, and interactive redline acceptance on the right.
- [ ] **Negotiation Email Drafter**: Automatically draft a polite, professional negotiation email to opposing counsel summarizing key pushbacks and redlines.

---

## 5. Key Mastra Capabilities to Leverage
* **`Mastra Parallel Workflows`**: Run simultaneous clause extraction agents for different legal domains.
* **`Zod-Typed Schemas`**: Guarantee strict structural output for legal diffs and risk scorecards.
* **`Mastra Evals`**: Benchmark the quality of generated replacement clauses against legal standards.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Mastra Workflow & Tool Depth** | 30% | Deep use of Mastra parallel DAG workflows, typed Zod tools, and eval scorers. |
| **Legal Precision & Redline Quality**| 30% | Accurate identification of high-risk clauses; commercially sound redline proposals. |
| **Code Architecture & TypeScript Quality** | 20% | Clean codebase, robust document parsing, and extensible playbook configuration. |
| **Legal Workstation UX** | 20% | Professional side-by-side review interface with instant redline preview and export. |

---

## 7. Starter Guide & Boilerplate Code
```typescript
import { createTool, Step, Workflow } from "@mastra/core";
import { z } from "zod";

// Zod Schema for Legal Clause Analysis
export const ClauseAnalysisSchema = z.object({
  clauseCategory: z.enum(["INDEMNIFICATION", "LIMITATION_OF_LIABILITY", "IP_OWNERSHIP", "TERMINATION"]),
  originalText: z.string(),
  riskLevel: z.enum(["LOW", "MEDIUM", "HIGH", "CRITICAL"]),
  violationReason: z.string(),
  proposedRedline: z.string()
});

export const evaluateClauseTool = createTool({
  id: "evaluate-clause",
  description: "Evaluates a legal clause against corporate playbook guidelines",
  inputSchema: z.object({ rawClause: z.string(), category: z.string() }),
  outputSchema: ClauseAnalysisSchema,
  execute: async ({ context }) => {
    // Evaluation logic
    return {
      clauseCategory: "LIMITATION_OF_LIABILITY",
      originalText: context.rawClause,
      riskLevel: "HIGH",
      violationReason: "Contains uncapped indemnification carveout contrary to company policy.",
      proposedRedline: "In no event shall either party's aggregate liability exceed the total fees paid under this Agreement in the preceding 12 months."
    };
  }
});
```
