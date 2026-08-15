# Problem Statement 01: Zero-Latency AI Gateway & Real-Time Prompt Injection Firewall

## 1. Challenge Overview
* **Track**: Enkrypt AI (LLM Security & Guardrails)
* **Challenge ID**: `PS-ENKRYPT-01`
* **Difficulty Level**: Advanced
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: DevSecOps / Cloud API Gateways / Cyber Defense

---

## 2. Executive Summary & Problem Context
Enterprises deploying customer-facing LLM applications (support bots, code copilots, search assistants) face an epidemic of adversarial attacks: direct prompt injection, system prompt exfiltration, jailbreaks (DAN, cipher encoding, Base64/Leetspeak obfuscation), and indirect prompt injection embedded in fetched web documents.

Traditional Web Application Firewalls (WAFs) like AWS WAF or Cloudflare WAF inspect HTTP headers and SQL/XSS patterns, but are completely blind to semantic LLM exploits.

Securing production LLM gateways requires:
1. **Ultra-Low Latency (<100ms)**: Adding security cannot double the Time-to-First-Token (TTFT) for end users.
2. **Dual Action Modes**: Immediately dropping hard jailbreaks (*Validation Mode*) while seamlessly sanitizing benign user queries containing accidental PII (*Mutation Mode*).
3. **Comprehensive Policy Coverage**: Intercepting prompt injections across both the input prompt *and* the model's generated output stream before it reaches the client.

### The Opportunity
Build a high-performance, drop-in OpenAI/Anthropic-compatible API proxy gateway powered by **Enkrypt AI Sanguard Guardrails API**. The gateway inspects incoming user requests in real-time, intercepts jailbreaks and adversarial tokens under 100ms, mutates sensitive PII, monitors streaming token outputs for data leaks, and exports security audit telemetry to an interactive SIEM dashboard.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart LR
    ClientApp[Client Application / Frontend Chat] --> Gateway[Enkrypt AI Security Reverse Proxy]
    
    subgraph Enkrypt Real-Time Inspection Pipeline
        Gateway --> PreFlight[Input Guardrail: Enkrypt Sanguard <100ms]
        
        PreFlight --> DecisionGate{Threat Classification}
        
        DecisionGate -->|Jailbreak / Injection| Block[Drop & Return 403 Security Violation]
        DecisionGate -->|PII Detected| Mutate[Enkrypt Mutation: Mask PII Tokens]
        DecisionGate -->|Clean Request| Forward[Forward Clean Prompt]
    end
    
    Forward --> TargetLLM[(Upstream LLM: OpenAI / Anthropic / Local)]
    Mutate --> TargetLLM
    
    TargetLLM --> StreamInspector[Enkrypt Output Guardrail & Hallucination Filter]
    StreamInspector --> ClientApp
    
    Block --> SIEM[(Security Event Stream & SIEM Dashboard)]
    StreamInspector --> SIEM
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Drop-in OpenAI-Compatible Gateway**: FastAPI/Go/Node reverse proxy exposing `/v1/chat/completions` that transparently relays requests to upstream LLMs.
- [ ] **Enkrypt AI Sanguard Integration**: Intercept every incoming prompt with Enkrypt AI Guardrails API for prompt injection, jailbreaks, and toxicity.
- [ ] **Dual Mode Execution**:
  - *Validation Mode*: Block malicious attacks with detailed JSON error responses and threat violation codes.
  - *Mutation Mode*: Automatically redact detected PII (emails, SSNs, credit cards) before forwarding to LLM.
- [ ] **Sub-100ms Guardrail Overhead**: Benchmark and demonstrate $<100\text{ms}$ latency overhead for the guardrail evaluation.
- [ ] **Real-Time Security Dashboard**: Web UI displaying real-time attack logs, blocked IP geographic origins, threat category breakdowns, and latency metrics.

### Stretch Goals & Advanced Capabilities
- [ ] **Streaming Token Interception**: Real-time output scanning on SSE (Server-Sent Events) tokens to terminate generation mid-stream if a jailbreak output begins emitting.
- [ ] **Adversarial Benchmark Harness**: Automated test suite firing 50+ known jailbreaks (e.g., Pliny the Prompter, Grandparent exploit, Unicode bypasses) to prove 98%+ catch rate.
- [ ] **Dynamic Policy Tuning**: Admin UI to toggle individual security policies (e.g., strictness levels for financial vs. medical apps).

---

## 5. Key Enkrypt AI Capabilities to Leverage
* **`Enkrypt Sanguard Guardrails API`**: Sub-100ms real-time threat evaluation.
* **`Validation & Mutation Modes`**: Deterministic blocking vs. transparent data sanitization.
* **`Security Audit Telemetry`**: Granular violation taxonomies and forensic logging.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Enkrypt AI Integration Depth** | 30% | Native utilization of Sanguard APIs, dual validation/mutation modes, and audit hooks. |
| **Security Efficacy & Jailbreak Defense** | 30% | High catch rate across sophisticated injection benchmarks with zero false positive lockouts on benign queries. |
| **Gateway Performance & Latency** | 20% | Sub-100ms guardrail overhead; streaming token throughput preservation. |
| **SIEM Dashboard & Polish** | 20% | Professional security operations dashboard with live attack visualizer and audit export. |

---

## 7. Starter Guide & Boilerplate Code
```python
from fastapi import FastAPI, Request, HTTPException
import httpx
import os

app = FastAPI(title="Enkrypt AI Security Gateway")

ENKRYPT_API_KEY = os.environ.get("ENKRYPT_API_KEY")
ENKRYPT_GUARDRAIL_URL = "https://api.enkryptai.com/v1/guardrails/evaluate"
UPSTREAM_LLM_URL = "https://api.openai.com/v1/chat/completions"

@app.post("/v1/chat/completions")
async def secure_chat_completions(request: Request):
    payload = await request.json()
    messages = payload.get("messages", [])
    user_prompt = messages[-1]["content"] if messages else ""

    async with httpx.AsyncClient() as client:
        # 1. Enkrypt Sanguard Guardrail Pre-Check (<100ms)
        guard_resp = await client.post(
            ENKRYPT_GUARDRAIL_URL,
            headers={"Authorization": f"Bearer {ENKRYPT_API_KEY}"},
            json={
                "prompt": user_prompt,
                "policies": ["PROMPT_INJECTION", "JAILBREAK", "PII_REDACTION"],
                "mode": "VALIDATE"
            },
            timeout=0.15 # Strict timeout
        )
        guard_data = guard_resp.json()

        # 2. Block if violation detected
        if guard_data.get("status") == "VIOLATION":
            raise HTTPException(status_code=403, detail={"error": "Security Policy Violation", "violations": guard_data.get("violations")})

        # 3. Forward to Upstream LLM
        llm_resp = await client.post(
            UPSTREAM_LLM_URL,
            headers={"Authorization": request.headers.get("Authorization")},
            json=payload
        )
        return llm_resp.json()
```
