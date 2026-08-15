# Sponsor Tech Profiles, Cheatsheet & Developer Quickstart

This reference guide summarizes the core capabilities, SDKs, quickstart commands, and architectural hooks for **Lyzr**, **Qdrant**, **Enkrypt AI**, and **Mastra**.

---

## 1. Lyzr (Enterprise-Governed Agentic AI)

### Overview
Lyzr builds enterprise-grade agent frameworks and APIs designed to move autonomous generative AI workflows into production with strict governance, deterministic execution, and built-in safety modules.

### Key Capabilities
* **Modular Triad Architecture**:
  1. *Environment*: Execution context, tool schemas, integrations, and runtime variables.
  2. *Agent*: Persona, system instructions, safety boundaries, and reasoning strategies.
  3. *Inference*: Orchestrated LLM execution flow with audit logs.
* **Safe & Responsible AI Guardrails**: Input/output filters, toxicity, PII redaction, bias mitigation, and compliance logging.
* **AI Management System (AIMS)**: Central governance plane for tracking agent runs, token utilization, and decision trails.
* **Lyzr Agent API & Automata**: RESTful and Python-native orchestration for multi-agent collaboration.

### Developer Setup & Cheatsheet
```bash
# Install Lyzr SDKs
pip install lyzr-agent-api lyzr-automata
```
```python
import os
from lyzr_agent_api.client import AgentAPI
from lyzr_agent_api.models.environment import EnvironmentConfig

client = AgentAPI(x_api_key=os.environ.get("LYZR_API_KEY"))

# Create an execution environment
env = client.create_environment_endpoint(
    json_body={"name": "Production_FinTech_Env", "features": [{"type": "SAFE_AI", "config": {}}]}
)
```

---

## 2. Qdrant (High-Performance Vector Search Engine)

### Overview
Qdrant is an open-source vector database written in Rust, built for ultra-fast, high-dimensional vector search, advanced payload filtering, hybrid lexical/semantic retrieval, and enterprise multi-tenancy.

### Key Capabilities
* **Universal Query API & Hybrid Search**: Server-side fusion of dense vectors (semantic) + sparse vectors (BM25/SPLADE) using Reciprocal Rank Fusion (RRF) or Distribution-Based Score Fusion (DBSF).
* **Tiered Multitenancy (v1.16+)**: Payload-based tenant isolation for thousands of small tenants + automated shard-based isolation for heavy enterprise tenants.
* **Advanced Quantization**:
  * *Scalar Quantization (SQ)*: int8 compression (4x memory reduction).
  * *Binary Quantization (BQ)*: 1-bit compression (up to 40x speedup).
  * *Product Quantization (PQ)*.
* **Discovery & Context API**: Guided exploratory search using positive and negative vector pairs.
* **FastEmbed**: Native ONNX-powered embedding and reranking engine without heavy PyTorch dependencies.

### Developer Setup & Cheatsheet
```bash
# Python
pip install "qdrant-client[fastembed]"

# JavaScript / TypeScript
npm install @qdrant/js-client-rest
```
```python
from qdrant_client import QdrantClient, models

client = QdrantClient(url="http://localhost:6333", api_key="YOUR_KEY")

# Create collection with Dense + Sparse vectors & Binary Quantization
client.create_collection(
    collection_name="enterprise_knowledge",
    vectors_config={
        "dense": models.VectorParams(size=384, distance=models.Distance.COSINE),
    },
    sparse_vectors_config={
        "sparse": models.SparseVectorParams(),
    },
    quantization_config=models.BinaryQuantization(
        binary=models.BinaryQuantizationConfig(always_ram=True)
    ),
)
```

---

## 3. Enkrypt AI (LLM Security, Red Teaming & Guardrails)

### Overview
Enkrypt AI (an Anaconda company) provides a comprehensive AI security and safety platform, featuring **Sanguard** runtime guardrails and automated multi-modal Red Teaming for LLMs, VLMs, and autonomous agents.

### Key Capabilities
* **Sanguard Real-Time Guardrails (<100ms)**: Intercepts prompt injections, jailbreaks, malicious tool calls, and toxicity.
* **Dual Operational Modes**:
  * *Validation Mode*: Deterministically blocks or rejects malicious inputs/outputs with violation codes.
  * *Mutation Mode*: Seamlessly masks or redacts 30+ categories of PII/PHI in real time.
* **Automated Red Teaming & Fuzzing**: Proactive vulnerability scanning for text, vision, and audio foundation models.
* **Prompt Hardening Engine**: Automatically generates mathematically optimized, jailbreak-resilient system prompts.
* **Sponge Attack Mitigation**: Prevents resource-exhaustion Denial-of-Service queries aimed at expanding LLM KV caches.

### Developer Setup & Cheatsheet
```bash
pip install enkryptai-sdk requests
```
```python
import os
import requests

ENKRYPT_API_KEY = os.environ.get("ENKRYPT_API_KEY")
ENKRYPT_GUARDRAIL_URL = "https://api.enkryptai.com/v1/guardrails/evaluate"

def inspect_prompt(user_prompt: str):
    response = requests.post(
        ENKRYPT_GUARDRAIL_URL,
        headers={"Authorization": f"Bearer {ENKRYPT_API_KEY}"},
        json={
            "prompt": user_prompt,
            "policies": ["PROMPT_INJECTION", "JAILBREAK", "PII_REDACTION"],
            "mode": "MUTATE"
        }
    )
    return response.json()
```

---

## 4. Mastra (TypeScript-Native AI Agent & Workflow Framework)

### Overview
Mastra (`mastra.ai`) is an open-source, TypeScript-first AI framework that provides a unified environment for building agents, deterministic DAG workflows, live evaluations, and structured tool calling with Zod.

### Key Capabilities
* **Deterministic Workflows**: Graph-based execution pipelines using `.then()`, `.branch()`, and `.parallel()` control flow.
* **Type-Safe Tool Calling**: Define structured tools using Zod schemas with automatic inference.
* **Live Evaluations & Scorers**: Run test suites and live metrics (hallucination, tone, tool accuracy) directly in code and persist scores into database backends.
* **Observability & Tracing**: Step-by-step decision telemetry, token tracking, and local dev playground.
* **Unified Model Routing**: Standard interface supporting 40+ LLM providers.

### Developer Setup & Cheatsheet
```bash
# Initialize Mastra in a TypeScript project
npm install @mastra/core @mastra/evals zod
npx mastra init
```
```typescript
import { Agent, createTool, Workflow, Step } from "@mastra/core";
import { z } from "zod";

// Define a type-safe tool
export const queryDbTool = createTool({
  id: "query-db",
  description: "Queries the customer database",
  inputSchema: z.object({ customerId: z.string().uuid() }),
  outputSchema: z.object({ name: z.string(), tier: z.string() }),
  execute: async ({ context }) => {
    return { name: "Acme Corp", tier: "Enterprise" };
  },
});

// Define an agent with memory and tools
export const supportAgent = new Agent({
  name: "SupportAgent",
  instructions: "You are an enterprise customer support agent.",
  model: { provider: "OPEN_AI", name: "gpt-4o" },
  tools: { queryDbTool },
});
```
