# Problem Statement 02: Autonomous DevOps Migration & Code Refactor Orchestrator

## 1. Challenge Overview
* **Track**: Mastra (TypeScript AI Framework & Workflows)
* **Challenge ID**: `PS-MASTRA-02`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Developer Tools / DevOps / Automated Refactoring

---

## 2. Executive Summary & Problem Context
Engineering teams waste hundreds of sprint cycles executing mechanical yet complex migrations: upgrading legacy React class components to React Server Components (RSC), converting CommonJS to ESM, migrating JavaScript codebases to strict TypeScript, or refactoring Express APIs to Hono/Next.js routes.

Basic copilot chat extensions fail at codebase-level migrations because:
1. **Multi-File Dependency Graphs**: Changing one interface ripples across dozens of imported modules, necessitating topological dependency-ordered refactoring.
2. **Missing Verification Loops**: AI must iteratively edit files, run compiler checks (`tsc --noEmit`), run test suites (`vitest`), and fix compiler errors automatically before opening a Pull Request.
3. **Lack of Human Guardrails**: Large architectural changes must pause for developer review before submitting Git commits.

### The Opportunity
Build an autonomous, end-to-end codebase migration orchestrator powered by **Mastra Agents**, **DAG Workflows**, and **Zod Tools**. The orchestrator analyzes repository dependency graphs, coordinates specialized refactoring agents, runs iterative test/type-check verification loops, and creates a polished GitHub Pull Request with comprehensive diff summaries.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    RepoTarget[Target Git Repository / Branch] --> IngestWorkflow[Mastra Migration Workflow]
    
    subgraph Mastra Refactoring DAG
        IngestWorkflow --> DepGraphStep[Step: Build Topological Dependency Graph]
        
        DepGraphStep --> RefactorLoop[Step: Topological File-by-File Refactor Agent]
        
        RefactorLoop --> CompilerCheck[Step: Run TypeScript Compiler & Linter Tool]
        
        CompilerCheck --> PassTypeCheck{Passed Typecheck & Unit Tests?}
        PassTypeCheck -- No: Errors Found --> SelfHealAgent[Step: Mastra Self-Healing Fix Agent]
        SelfHealAgent --> CompilerCheck
        
        PassTypeCheck -- Yes: Clean Build --> QualityScorer[Step: Mastra Evals - Code Quality & Complexity Scorer]
        
        QualityScorer --> PRStep[Step: Generate Git Branch & GitHub PR with Diff Notes]
    end
    
    PRStep --> FinalPR[GitHub Pull Request + Mastra Trace Link]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Dependency-Aware File Discovery**: Parse a target repository/folder and construct a directed acyclic graph (DAG) of file imports.
- [ ] **Mastra Refactoring Agent**: Specialized agent equipped with Zod tools (`readFile`, `writeFile`, `runTypecheck`, `runTests`, `gitCommit`).
- [ ] **Self-Healing Error Correction Loop**: If `tsc` or `npm test` fails after an edit, feed the compiler diagnostics back to the Mastra agent to automatically iterate and fix syntax/type errors.
- [ ] **Mastra Code Quality Scorer**: Run a live eval evaluating the transformed code for readability, type safety (zero `any` types), and test coverage.
- [ ] **Git PR Creator**: Automatically commit changes to a new branch and draft a clean GitHub PR description with migration release notes.

### Stretch Goals & Advanced Capabilities
- [ ] **Interactive Visual Terminal / TUI**: Live Ink/React terminal UI showing real-time file refactoring progress and error resolution loops.
- [ ] **Multi-Agent Collaboration**: Pair a "Coder Agent" with a "Strict Code Reviewer Agent" inside the Mastra workflow before code is verified.
- [ ] **Migration Recipe Library**: Pluggable recipes for common migrations (e.g., Pages Router to App Router, Jest to Vitest, REST to tRPC).

---

## 5. Key Mastra Capabilities to Leverage
* **`Mastra Agent Memory & Tools`**: Manage context across multi-file code editing sessions.
* **`Mastra Workflow Branching & Loops`**: Deterministic self-healing loops for build error recovery.
* **`Mastra Custom Evals`**: Grade refactored code against strict engineering quality rubrics.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Mastra Orchestration Depth** | 30% | Seamless coordination of Mastra agents, tool execution, self-healing loops, and evals. |
| **Refactoring Reliability** | 30% | Generated code compiles with zero type errors; tests pass; no breaking regressions. |
| **Architecture & TypeScript Standards** | 20% | Clean codebase, type-safe Zod tool definitions, robust error boundaries. |
| **Developer Experience & CLI/Web UX** | 20% | Clear progress visualization, informative PR documentation, and easy setup. |

---

## 7. Starter Guide & Boilerplate Code
```typescript
import { Agent, createTool, Workflow, Step } from "@mastra/core";
import { z } from "zod";
import { execSync } from "child_process";

// Type-safe tool to run test suite
export const runTypecheckTool = createTool({
  id: "run-typecheck",
  description: "Runs TypeScript compiler check against the target repository",
  inputSchema: z.object({ cwd: z.string() }),
  outputSchema: z.object({ success: z.boolean(), output: z.string() }),
  execute: async ({ context }) => {
    try {
      const out = execSync("npx tsc --noEmit", { cwd: context.cwd, encoding: "utf-8" });
      return { success: true, output: out };
    } catch (err: any) {
      return { success: false, output: err.stdout || err.message };
    }
  }
});

// Refactor Agent
export const migrationAgent = new Agent({
  name: "TypeScript_Migration_Agent",
  instructions: "Refactor legacy JavaScript files to strict TypeScript. Fix any compile errors.",
  model: { provider: "ANTHROPIC", name: "claude-3-5-sonnet-20241022" },
  tools: { runTypecheckTool }
});
```
