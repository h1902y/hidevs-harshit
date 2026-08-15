# Problem Statement 05: Sponge Attack & LLM Resource Exhaustion (DoS) Defense Shield

## 1. Challenge Overview
* **Track**: Enkrypt AI (LLM Security & Guardrails)
* **Challenge ID**: `PS-ENKRYPT-05`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Cloud Infrastructure / AI FinOps / API Security

---

## 2. Executive Summary & Problem Context
Unlike traditional web servers where a Denial of Service (DoS) attack requires flooding millions of packets (HTTP floods), Large Language Models can be brought down or bankrupt by a few dozen carefully crafted **Sponge Attacks** (also known as Energy-Latency Exhaustion attacks).

A sponge attack exploits the quadratic complexity of transformer attention mechanisms and token generation loops:
1. **Algorithmic Complexity Abuse**: Prompts designed to force the LLM to output maximum token limits ($4,096+$ tokens) of repetitive or computationally intensive text (e.g., self-referential paradoxes, endless recursive code loops).
2. **KV-Cache Exhaustion**: Long-context prompts filled with random entropy that prevent KV-cache sharing and GPU memory reuse across tenants.
3. **Financial Denial of Service (FDoS)**: Attackers bankrupt an enterprise by burning hundreds of dollars in API credits within minutes.

### The Opportunity
Build an intelligent LLM Denial-of-Service and Sponge Attack firewall powered by **Enkrypt AI Sanguard Security Suite** and **Algorithmic Resource Metering**. The firewall analyzes prompt entropy, attention-sink patterns, token-expansion potential, and semantic rate-limits in real-time, throttling or defusing malicious compute-draining queries before they hit expensive GPUs.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    IncomingTraffic[Incoming LLM Requests Stream] --> ShieldProxy[Enkrypt DoS & Sponge Shield]
    
    subgraph Multi-Layer Resource Defense
        ShieldProxy --> EntropyAnalyzer[Prompt Entropy & Repetition Analyzer]
        ShieldProxy --> EnkryptSentry[Enkrypt AI: Sponge & Abuse Detector]
        
        EntropyAnalyzer --> RiskScorer[Algorithmic Cost & Latency Predictor]
        EnkryptSentry --> RiskScorer
        
        RiskScorer --> DecisionGate{Resource Risk Score}
        
        DecisionGate -->|Critical Sponge Exploit| Drop[Block Request & Ban IP / Tenant Key]
        DecisionGate -->|Suspicious Token Loop| Clamp[Clamp Max Output Tokens & Throttle]
        DecisionGate -->|Standard Query| Forward[Forward to Upstream LLM Pool]
    end
    
    Forward --> UpstreamLLM[(Cloud GPU Cluster / Upstream API)]
    Clamp --> UpstreamLLM
    
    UpstreamLLM --> OutputMeter[Live Token Meter & Early Loop Terminator]
    OutputMeter --> EndUser[Safe Response]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Enkrypt AI Sponge Detection Integration**: Intercept prompts using Enkrypt AI guardrails configured with sponge and resource-exhaustion policies.
- [ ] **Heuristic Entropy & Loop Analyzer**: Calculate Shannon entropy, character repetition ratios, and token-to-computation expansion ratios on incoming text.
- [ ] **Adaptive Token Clamping**: Dynamically adjust `max_tokens` and enforce hard timeouts for high-risk prompts.
- [ ] **Early Loop Terminator**: Streaming middleware that detects repeating n-grams or runaway output loops mid-generation and terminates the stream early.
- [ ] **FinOps Telemetry Dashboard**: Real-time display of estimated cloud compute costs saved, blocked sponge attacks, and tenant token burn rates.

### Stretch Goals & Advanced Capabilities
- [ ] **Semantic Rate-Limiting**: Rate-limit based on semantic prompt similarity (catching botnets varying small surface tokens to bypass IP rate-limits).
- [ ] **Synthetic Sponge Attack Benchmark**: Benchmark suite simulating 10 different energy-latency exhaustion vectors (e.g., multi-lingual chain reactions, markdown table explosions).
- [ ] **Cloud Cost Alarm Webhook**: Automatically notify Slack/PagerDuty when an organization's token burn velocity spikes by $>300\%$.

---

## 5. Key Enkrypt AI Capabilities to Leverage
* **`Enkrypt Sponge Attack Classifier`**: Specifically trained models detecting compute-exhaustion intent.
* **`Sanguard Real-Time Evaluation`**: Sub-100ms inspection before expensive GPU inference starts.
* **`Risk Score API`**: Granular numeric scoring of prompt adversarial intent.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Enkrypt AI Sponge Defense Depth** | 30% | Proper utilization of Enkrypt sponge detection APIs and adaptive throttling. |
| **Cost & Latency Protection** | 30% | Demonstrated protection against runaway token generation and KV-cache exhaustion. |
| **Throughput & Low Overhead** | 20% | High-speed proxy architecture with minimal added latency on legitimate user queries. |
| **FinOps Visuals & UX** | 20% | Clear cost-savings analytics dashboard with real-time attack logs and policy controls. |

---

## 7. Starter Guide & Boilerplate Code
```python
import os
import requests

ENKRYPT_API_KEY = os.environ.get("ENKRYPT_API_KEY")

def evaluate_sponge_risk(user_prompt: str):
    response = requests.post(
        "https://api.enkryptai.com/v1/guardrails/evaluate",
        headers={"Authorization": f"Bearer {ENKRYPT_API_KEY}"},
        json={
            "prompt": user_prompt,
            "policies": ["SPONGE_ATTACK", "RESOURCE_EXHAUSTION", "PROMPT_LOOP_ABUSE"],
            "mode": "VALIDATE"
        }
    ).json()

    # If sponge risk is elevated, calculate adaptive throttling
    is_sponge = response.get("status") == "VIOLATION" or "SPONGE_ATTACK" in response.get("risk_categories", [])
    return is_sponge, response
```
