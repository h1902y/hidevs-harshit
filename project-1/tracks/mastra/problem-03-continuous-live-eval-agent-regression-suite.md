# Problem Statement 03: Continuous Live-Evaluation & Real-Time Agent Quality Regression Suite

## 1. Challenge Overview
* **Track**: Mastra (TypeScript AI Framework & Workflows)
* **Challenge ID**: `PS-MASTRA-03`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: MLOps / AI Quality Engineering / Continuous Integration (CI/CD)

---

## 2. Executive Summary & Problem Context
Unlike traditional software where unit tests are binary ($pass/fail$), evaluating non-deterministic LLM agents in production is difficult. Teams struggle when:
1. **Prompt Regression**: Modifying a prompt to fix one customer bug quietly breaks 5 other edge cases.
2. **Model Provider Drift**: Upstream LLM updates (e.g., OpenAI or Anthropic updating model checkpoints) alter agent tone, tool-calling precision, or token efficiency without notice.
3. **Delayed Feedback**: Offline batch evaluation happens too late—teams need **Live Evaluations** executing asynchronously in real time alongside live production traffic, storing quantitative scores in their SQL database.

### The Opportunity
Build a continuous, real-time agent evaluation and regression testing framework powered by **Mastra Live Evals (`@mastra/evals`)**, **Custom TypeScript Scorers**, and **Database Metric Stores**. The system runs unit-test-like assertion suites in CI/CD, executes live asynchronous scorers on production agent runs, detects metric drift, and triggers automated alerts if agent quality degrades.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    subgraph Production Traffic / CI Test Runner
        LiveAgentRuns[Production Agent Executions] --> AsyncEvaluator[Mastra Live Eval Runner]
        CIPullRequest[CI/CD Pull Request] --> OfflineTestSuite[Mastra Regression Test Suite]
    end
    
    subgraph Mastra Evals Engine
        AsyncEvaluator --> ScorerPool[Custom TypeScript Scorer Pool]
        OfflineTestSuite --> ScorerPool
        
        ScorerPool --> HallucinationScorer[Scorer: Hallucination & Factuality]
        ScorerPool --> ToolAccuracyScorer[Scorer: Tool Selection Precision]
        ScorerPool --> ToneScorer[Scorer: Tone & Politeness]
        ScorerPool --> CompletenessScorer[Scorer: Goal Completion Metric]
    end
    
    HallucinationScorer --> TelemetryStore[(Postgres / LibSQL Evaluation Database)]
    ToolAccuracyScorer --> TelemetryStore
    ToneScorer --> TelemetryStore
    CompletenessScorer --> TelemetryStore
    
    TelemetryStore --> DriftDetector{Quality Drift > 10% Drop?}
    DriftDetector -- Yes --> Alert[Slack / GitHub PR Block Warning]
    DriftDetector -- No --> Dashboard[Real-Time MLOps Quality Dashboard]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Mastra Eval Test Suite**: Write an executable evaluation test suite (`mastra.eval.ts`) testing target agents across 20+ realistic golden test cases.
- [ ] **Custom TypeScript Scorers**: Implement at least 3 custom scorers:
  - *Tool Choice Scorer*: Evaluates whether the agent selected the optimal tool with valid Zod arguments.
  - *Hallucination Scorer*: Measures factual alignment against ground truth context documents.
  - *Tone / Politeness Scorer*: Quantifies response sentiment and adherence to brand guidelines.
- [ ] **Live Asynchronous Eval Hook**: Run evals in the background of active agent conversations without adding latency to the user response.
- [ ] **Database Metric Persistence**: Store scores, latency, token count, and execution traces in Postgres/LibSQL via Mastra storage.
- [ ] **CLI & Web Quality Reporter**: Command-line test runner (similar to `vitest`) showing pass/fail status and average scores per category.

### Stretch Goals & Advanced Capabilities
- [ ] **Automated GitHub Action**: Block PR merges if an agent's average quality score drops below 85% compared to the `main` branch baseline.
- [ ] **Interactive Prompt Sandbox with Live Scoring**: Web playground where developers can edit system prompts and immediately see real-time score diffs across test suites.
- [ ] **LLM Cost-Performance Frontier**: Plot Pareto curves comparing model performance vs. token cost across 5 different LLM providers.

---

## 5. Key Mastra Capabilities to Leverage
* **`@mastra/evals`**: Framework for defining test suites and live evaluation pipelines.
* **`Custom Scorers`**: Building quantitative scoring logic in native TypeScript.
* **`Mastra Telemetry & Storage`**: Native integration with LibSQL / Postgres for metric persistence.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Mastra Evals Framework Depth** | 30% | Idiomatic use of `@mastra/evals`, live async hooks, and custom scorer architecture. |
| **Scorer Rigor & Statistical Validity** | 30% | Meaningful, calibrated scorers with low variance and high correlation to human judgment. |
| **Architecture & CI/CD Integration** | 20% | Seamless developer ergonomics, fast asynchronous execution, and clean DB schema. |
| **Quality Analytics UX** | 20% | Polished dashboard displaying quality trends over time, regressions, and score distributions. |

---

## 7. Starter Guide & Boilerplate Code
```typescript
import { createScorer } from "@mastra/evals";
import { z } from "zod";

// Define a custom Tool Precision Scorer
export const toolPrecisionScorer = createScorer({
  name: "ToolPrecisionScorer",
  description: "Measures whether the agent invoked the expected tool with valid parameters",
  inputSchema: z.object({
    expectedTool: z.string(),
    actualTool: z.string().optional(),
    argumentsValid: z.boolean()
  }),
  score: async ({ input }) => {
    if (!input.actualTool) return 0.0;
    if (input.expectedTool === input.actualTool && input.argumentsValid) return 1.0;
    if (input.expectedTool === input.actualTool) return 0.5;
    return 0.0;
  }
});
```
