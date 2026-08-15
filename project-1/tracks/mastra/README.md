# Mastra Hackathon Track: Full-Stack TypeScript AI Agents & Workflows

Welcome to the **Mastra Track** of the Hidevs Builder Hackathon. This track challenges developers to build deterministic, type-safe, and observable AI workflows using the TypeScript-native **Mastra** framework (`mastra.ai`).

---

## 🎯 Track Focus & Vision
Mastra brings rigorous engineering standards to generative AI development in TypeScript:
1. **Deterministic Workflows (DAGs)**: Combining autonomous LLM reasoning with strict, graph-based execution pipelines (`.then()`, `.branch()`, `.parallel()`).
2. **Type-Safe Tool Integration**: Defining structured tools using Zod schemas with automatic end-to-end type inference.
3. **Live Evaluations & Scorers**: Treating AI evaluation as code with continuous scoring of tone, hallucination, and tool selection accuracy stored directly in relational databases.
4. **Full-Stack JavaScript Synergy**: Seamlessly integrating AI agents and background workflows into Next.js, Node.js, and modern web applications.

---

## 🚀 Track Problem Statements

| ID | Problem Statement | Domain | Complexity |
|---|---|---|---|
| **PS-MASTRA-01** | [Deterministic Enterprise Financial Reconciliation & Audit Graph](./problem-01-deterministic-financial-reconciliation-graph.md) | FinTech / Accounting | Advanced |
| **PS-MASTRA-02** | [Autonomous DevOps Migration & Code Refactor Orchestrator](./problem-02-autonomous-devops-migration-orchestrator.md) | Developer Tools / Full-Stack | Advanced |
| **PS-MASTRA-03** | [Continuous Live-Evaluation & Real-Time Agent Quality Regression Suite](./problem-03-continuous-live-eval-agent-regression-suite.md) | MLOps / AI QA | Intermediate |
| **PS-MASTRA-04** | [Real-Time Omnichannel Customer Success & Ticket Resolution Engine](./problem-04-omnichannel-customer-success-agent.md) | SaaS / Customer Support | Intermediate |
| **PS-MASTRA-05** | [Autonomous Legal Contract Review & Negotiation Workstation](./problem-05-legal-contract-review-negotiation-workstation.md) | LegalTech | Advanced |

---

## 🛠️ Mastra Tech Stack & Capabilities to Leverage
- **Mastra Core (`@mastra/core`)**: Agent definition, memory stores, and model routing across 40+ providers.
- **Mastra Workflows (`Step`, `Workflow`)**: Deterministic directed acyclic graphs (DAGs) with branching and parallel execution.
- **Type-Safe Tools (`createTool` + Zod)**: Structured inputs/outputs with guaranteed compile-time safety.
- **Mastra Evals (`@mastra/evals`)**: Real-time scorers and offline regression test runners.
- **Mastra Dev Server & Tracing**: Step-by-step telemetry and interactive playground.

---

## 📦 Starter Quickstart
```bash
# Initialize Mastra in a TypeScript project
npm install @mastra/core @mastra/evals zod
npx mastra init
```

Explore the problem statements above to start building.
