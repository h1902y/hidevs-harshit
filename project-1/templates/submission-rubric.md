# Hidevs Builder Hackathon Judging Rubric & Scorecard

This universal evaluation guide is used by judges, mentors, and technical reviewers to evaluate hackathon submissions across all tracks (Lyzr, Qdrant, Enkrypt AI, Mastra).

---

## Evaluation Pillars (Total 100 Points)

```mermaid
pie title Hackathon Evaluation Breakdown (100 Points)
    "Sponsor Tech Depth & Ecosystem Leverage" : 30
    "Architecture & Technical Execution" : 30
    "Innovation & Practical Impact" : 20
    "Design, UX & Polish" : 20
```

### 1. Sponsor Tech Depth & Ecosystem Leverage (30 Points)
Measures how thoroughly and natively the project utilizes the specific sponsor technology:
- **Lyzr Track**: True multi-agent orchestration, usage of Safe/Responsible AI modules, Agent API / Automata lifecycle management, AIMS audit logging.
- **Qdrant Track**: Advanced retrieval patterns (Hybrid search with RRF/DBSF, Tiered Multitenancy, Binary/Scalar Quantization, Discovery API, FastEmbed ONNX).
- **Enkrypt AI Track**: Real-time Sanguard guardrail interception (<100ms), Mutation vs Validation modes, multi-modal Red Teaming fuzzer, PII DLP masking, Sponge attack mitigation.
- **Mastra Track**: Idiomatic TypeScript-first architecture, complex DAG Workflows (`.then()`, `.branch()`, `.parallel()`), Zod-typed tool execution, Mastra live evals and custom scorers.

### 2. Architecture & Technical Execution (30 Points)
- **Robustness**: Does the application handle edge cases, network failures, bad inputs, and API timeouts gracefully?
- **Code Quality**: Clean, modular, well-documented code with clear directory layout and zero critical security flaws.
- **Performance**: Low end-to-end latency, optimal memory footprint, efficient token usage, and scalable async patterns.
- **Reproducibility**: Works out-of-the-box using the provided `README.md` and environment variables.

### 3. Innovation & Practical Impact (20 Points)
- **Problem Significance**: Does the project solve a painful, real-world industry problem rather than a toy example?
- **Novelty**: Does the solution demonstrate a fresh approach or unlock a capability previously thought difficult?
- **Commercial Viability**: Could this project evolve into a standalone venture, open-source tool, or enterprise product?

### 4. Design, UX & Polish (20 Points)
- **User Interface**: Intuitive, responsive, aesthetically modern UI (web app, CLI, dashboard, or extension).
- **Developer Experience**: Clear API contracts, structured logging, informative error messages, and seamless onboarding.
- **Demo Video & Documentation**: Crisp 2-3 minute video demonstration and comprehensive documentation explaining setup, architecture, and live test cases.

---

## Scorecard Grading Scale

| Score Tier | Range | Qualitative Standard |
|---|---|---|
| **Exceptional (Prize Contender)** | 90–100 | Complete working system, advanced sponsor features, flawless UI/UX, enterprise-grade architecture. |
| **Strong** | 75–89 | Fully functional MVP, good utilization of core sponsor APIs, clear demo, minor edge cases unhandled. |
| **Average** | 50–74 | Partial implementation, basic generic LLM wrappers, limited use of sponsor features, minimal UX. |
| **Incomplete** | 0–49 | Non-functional prototype, broken dependencies, no meaningful sponsor integration. |
