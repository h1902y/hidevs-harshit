# Enkrypt AI Hackathon Track: LLM Security, Guardrails & Red Teaming

Welcome to the **Enkrypt AI Track** of the Hidevs Builder Hackathon. This track challenges developers to build robust, hardened AI security architectures, proactive vulnerability scanners, and real-time defense layers using Enkrypt AI's security platform.

---

## 🎯 Track Focus & Vision
As enterprises deploy generative AI and autonomous agents into mission-critical systems, securing LLM workloads is paramount:
1. **Real-Time Guardrails (<100ms)**: Intercepting direct/indirect prompt injections, jailbreaks, toxicity, and malicious tool invocations at runtime.
2. **Dual Operational Modes**: Enforcing deterministic blocking via *Validation Mode* and dynamic data anonymization via *Mutation Mode* (30+ PII/PHI categories).
3. **Automated Multi-Modal Red Teaming**: Proactively stress-testing text, vision, and audio foundation models to uncover hidden vulnerabilities before production rollout.
4. **Prompt Hardening**: Automatically generating mathematically optimized, exploit-resilient system prompts.
5. **Denial-of-Service & Sponge Attack Defense**: Protecting cloud infrastructure and AI gateways against resource-exhaustion exploits.

---

## 🚀 Track Problem Statements

| ID | Problem Statement | Domain | Complexity |
|---|---|---|---|
| **PS-ENKRYPT-01** | [Zero-Latency AI Gateway & Real-Time Prompt Injection Firewall](./problem-01-realtime-prompt-injection-firewall-gateway.md) | DevSecOps / Cloud Security | Advanced |
| **PS-ENKRYPT-02** | [Autonomous Multi-Modal Red Teaming & Adaptive Exploit Fuzzer](./problem-02-autonomous-multimodal-red-teaming-fuzzer.md) | AI Safety / MLOps | Hardcore |
| **PS-ENKRYPT-03** | [Zero-Trust Healthcare & FinTech PII Scrubbing & DLP Gateway](./problem-03-zero-trust-pii-scrubber-dlp-gateway.md) | Privacy / Compliance | Intermediate |
| **PS-ENKRYPT-04** | [Autonomous Agent Privilege Escalation & Tool Hijack Sandbox](./problem-04-agentic-privilege-escalation-defense-shield.md) | AI Agent Security | Advanced |
| **PS-ENKRYPT-05** | [Sponge Attack & LLM Resource Exhaustion (DoS) Defense Shield](./problem-05-llm-sponge-attack-resource-dos-shield.md) | Cloud Infrastructure / FinOps | Intermediate |

---

## 🛠️ Enkrypt AI Tech Stack & Capabilities to Leverage
- **Enkrypt Sanguard Guardrails API**: Real-time evaluation of inputs and outputs with $<100\text{ms}$ latency.
- **Validation vs. Mutation Engines**: Block attacks or mutate sensitive PII payloads dynamically.
- **Automated Red Teaming APIs**: Multi-modal vulnerability discovery across text, vision, and agent tools.
- **Prompt Hardening Engine**: Algorithmic generation of resilient system prompts.
- **Security Audit & Compliance Logs**: Mapping vulnerabilities to NIST AI RMF and EU AI Act standards.

---

## 📦 Starter Quickstart
```bash
pip install enkryptai-sdk fastapi httpx uvicorn
```

Explore the problem statements above to start building.
