# Problem Statement 01: Deterministic Enterprise Financial Reconciliation & Audit Graph

## 1. Challenge Overview
* **Track**: Mastra (TypeScript AI Framework & Workflows)
* **Challenge ID**: `PS-MASTRA-01`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: FinTech / Corporate Accounting / Enterprise ERP

---

## 2. Executive Summary & Problem Context
Every month-end close, enterprise finance teams spend hundreds of hours reconciling transactions across disparate systems: Stripe merchant feeds, bank settlement statements, ERP general ledgers (NetSuite/QuickBooks), and supplier PDF invoices. Discrepancies (missing line items, currency exchange variances, duplicate fees) require tedious multi-step investigation.

Pure autonomous LLM loops fail at accounting because:
1. **Lack of Determinism**: Finance processes require strict state machine control flow—steps must execute in a precise order, with mathematical proofs and schema guarantees.
2. **Type-Safety Gaps**: Untyped LLM outputs cause runtime errors when injecting amounts into ledger databases.
3. **Audit Compliance**: Every journal adjustment must be justified with an immutable execution trace and human sign-off if variance exceeds approval thresholds.

### The Opportunity
Build a deterministic financial reconciliation pipeline powered by **Mastra Workflows (`Workflow`, `Step`)**, **Zod-typed Tools**, and **Mastra Live Evals**. The application orchestrates parallel invoice extraction, executes multi-way ledger matching, conditionally branches on variance thresholds, and requests human confirmation before publishing journal entries.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    RawData[Bank Statement CSV + Stripe API + Supplier Invoices PDF] --> Ingestion[Mastra Workflow Trigger]
    
    subgraph Mastra Deterministic DAG Workflow
        Ingestion --> ParallelExtraction[Step: .parallel - Extract Bank & Invoice Data]
        
        ParallelExtraction --> ReconciliationStep[Step: Multi-Way Ledger Reconciliation]
        
        ReconciliationStep --> VarianceBranch{Step: .branch - Variance > $500?}
        
        VarianceBranch -- Yes: High Discrepancy --> HumanApproval[Step: Human-in-the-Loop Webhook Gate]
        VarianceBranch -- No: Match / Minor Variance --> AutoAdjust[Step: Zod-Typed Auto Journal Entry]
        
        HumanApproval -- Approved by Controller --> AutoAdjust
        HumanApproval -- Rejected --> FlagFraud[Step: Escalate to Internal Audit]
        
        AutoAdjust --> EvalStep[Step: Mastra Live Eval - Audit Completeness Score]
    end
    
    EvalStep --> FinalReport[Audited Monthly Financial Close Packet + DB Persistence]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Mastra Workflow Implementation**: Build a DAG using `@mastra/core` with `.parallel()` (extracting bank & invoice feeds) and `.branch()` (variance conditional logic).
- [ ] **Type-Safe Zod Tools**: Define tools for ledger database queries, currency conversions, and journal postings with strict Zod input/output schemas.
- [ ] **Multi-Way Reconciliation Engine**: Detect missing transactions, timing differences, and amount mismatches.
- [ ] **Human-in-the-Loop Gate**: Suspend workflow execution and generate a secure interactive review link when a variance exceeds the threshold ($500).
- [ ] **Mastra Evals Integration**: Implement a custom scorer evaluating the generated audit commentary for clarity, completeness, and GAAP compliance.

### Stretch Goals & Advanced Capabilities
- [ ] **Live ERP Webhooks**: Simulate live webhook sync with mock QuickBooks/Xero APIs.
- [ ] **Multi-Currency Arbitrage & FX Detector**: Automatically calculate realized/unrealized foreign exchange gain/loss using live FX rates.
- [ ] **Full-Stack Next.js Financial Command Center**: Dashboard allowing CFOs to visualize the live Mastra workflow DAG, inspect step traces, and approve pending entries.

---

## 5. Key Mastra Capabilities to Leverage
* **`Mastra Workflow Engine`**: Fluent DAG API with `.then()`, `.branch()`, `.parallel()`, and `.step()`.
* **`createTool with Zod`**: Compile-time and runtime type safety on financial parameters.
* **`Mastra Evals & Scorers`**: Real-time evaluation of LLM-generated reconciliation rationales.
* **`Mastra Dev Server & Tracing`**: Step-level visual telemetry and inspection.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Mastra Workflow & Architecture Depth** | 30% | Deep use of Mastra Workflows (parallel, branching, suspend/resume), tools, and evals. |
| **Financial Determinism & Type Safety** | 30% | Zero numerical hallucinations; 100% Zod schema validation; reliable reconciliation logic. |
| **Code Modularity & TypeScript Idioms** | 20% | Clean, idiomatic TypeScript architecture, robust error handling and type inference. |
| **Finance Controller UI/UX** | 20% | Polished Next.js/React interface showing live workflow state and reconciliation reports. |

---

## 7. Starter Guide & Boilerplate Code
```typescript
import { createTool, Step, Workflow } from "@mastra/core";
import { z } from "zod";

// 1. Define type-safe reconciliation tool
export const recordJournalEntryTool = createTool({
  id: "record-journal-entry",
  description: "Records a verified adjusting journal entry into the General Ledger",
  inputSchema: z.object({
    debitAccount: z.string(),
    creditAccount: z.string(),
    amount: z.number().positive(),
    currency: z.string().length(3),
    reconciliationReference: z.string().uuid(),
    notes: z.string().min(10)
  }),
  outputSchema: z.object({
    journalEntryId: z.string(),
    status: z.enum(["POSTED", "PENDING_APPROVAL"])
  }),
  execute: async ({ context }) => {
    // Database write logic
    return { journalEntryId: "JE-2026-908", status: "POSTED" };
  }
});

// 2. Build deterministic Mastra Workflow
export const reconciliationWorkflow = new Workflow({ name: "month-end-reconciliation" })
  .step(new Step({ id: "ingest-feeds", execute: async () => ({ status: "ingested" }) }))
  .then(new Step({ id: "reconcile-discrepancies", execute: async () => ({ variance: 650 }) }))
  .branch(
    async (context) => (context.variance > 500 ? "hitl-approval" : "auto-post"),
    {
      "hitl-approval": new Step({ id: "hitl-approval", execute: async () => ({ approved: true }) }),
      "auto-post": new Step({ id: "auto-post", execute: async () => ({ posted: true }) })
    }
  );
```
