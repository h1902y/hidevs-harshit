# Problem Statement 03: Enterprise Cloud Incident Triage & Runbook Remediation Agent

## 1. Challenge Overview
* **Track**: Lyzr (Enterprise-Governed Agentic AI)
* **Challenge ID**: `PS-LYZR-03`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: DevOps / SRE / Cloud Infrastructure

---

## 2. Executive Summary & Problem Context
When a P1 outage strikes a major cloud platform, Site Reliability Engineers (SREs) are overwhelmed with thousands of noisy alerts across Datadog, CloudWatch, PagerDuty, and Kubernetes logs. Outages cost Fortune 500 enterprises an average of $300,000 per hour.

Traditional automated scripts fail during complex outages because:
1. **Dynamic Root Causes**: Microservice cascading failures require probabilistic hypothesis testing across distributed telemetry.
2. **Dangerous Remediation Actions**: Autonomous scripts without safety guardrails could accidentally drop a production database or kill critical ingress pods.
3. **Post-Mortem Overhead**: Generating thorough, blame-free post-mortem root cause analysis (RCA) reports takes engineers days after an incident.

### The Opportunity
Build an autonomous, governed multi-agent SRE team using **Lyzr Automata** and **Lyzr Agent API**. The system receives raw alerts, correlates logs across microservices, tests diagnostic hypotheses, proposes safe remediation runbooks with human approval gates, and publishes an end-to-end RCA report.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    Alert[PagerDuty / Prometheus Alert] --> Ingest[Lyzr Telemetry Ingest Environment]
    
    subgraph Lyzr Incident Commander Mesh
        Ingest --> TriageAgent[Lyzr Triage & Deduplication Agent]
        TriageAgent --> DiagnosticAgent[Lyzr Distributed Root Cause Diagnostician]
        
        DiagnosticAgent --> LogTool[(Kubernetes Logs & Traces)]
        DiagnosticAgent --> RunbookAgent[Lyzr Remediation Plan Agent]
        
        RunbookAgent --> SafetyGate{Lyzr Safe AI: Is Action Destructive?}
        
        SafetyGate -- Yes --> HITL[Human SRE Approval Gateway]
        SafetyGate -- No --> ExecAgent[Lyzr Runbook Executor Agent]
        HITL -- Approved --> ExecAgent
        
        ExecAgent --> PostMortemAgent[Lyzr Blameless Post-Mortem Generator]
    end
    
    PostMortemAgent --> Slack[Slack / Teams Outage Channel]
    PostMortemAgent --> AIMS[Lyzr AIMS Immutable Audit Trail]
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Alert Ingestion & Correlation**: Ingest mock Prometheus/Kubernetes alerts, clustering related anomalies to prevent alert fatigue.
- [ ] **Lyzr Multi-Agent Triad**:
  - *Triage Agent*: Filters noise and classifies severity (P1 to P4).
  - *Diagnostic Agent*: Queries mock logs and identifies root cause (e.g., memory leak, database deadlock, bad deployment).
  - *Remediation Agent*: Selects or generates the appropriate remediation runbook.
- [ ] **Safety & Permission Bounding (Lyzr Safe AI)**: Actions classified as destructive (e.g., `DELETE`, `DROP`, `REBOOT`) automatically enforce human confirmation.
- [ ] **Automated Post-Mortem Generator**: Generates an incident timeline, root cause summary, and prevention recommendations.

### Stretch Goals & Advanced Capabilities
- [ ] **Live Kubernetes Sandbox**: Execute non-destructive kubectl commands (`kubectl describe pod`, `kubectl rollout undo`) against a live local Kind/Minikube cluster.
- [ ] **Voice-Activated SRE Assistant**: Voice briefing agent using Lyzr Voice integration to deliver real-time incident status audio updates.
- [ ] **AIMS Decision Graph**: Visual node graph of the agent's diagnostic reasoning steps.

---

## 5. Key Lyzr Capabilities to Leverage
* **`Lyzr Automata`**: Asynchronous multi-agent execution pipeline.
* **`Lyzr Safe AI Guardrails`**: Classify and block unsafe infrastructure mutation commands.
* **`Lyzr AIMS`**: Store the exact chronological sequence of commands, queries, and outputs for compliance.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Lyzr Agent Orchestration** | 30% | Clear multi-agent task distribution, robust tool calling, and state persistence. |
| **DevOps Safety & Reliability** | 30% | Reliable root-cause diagnosis without dangerous hallucinated shell commands; clear HITL gating. |
| **Code Quality & Architecture** | 20% | Clean codebase, mock telemetry generator, dockerized setup. |
| **SRE Experience & UI** | 20% | Real-time incident dashboard with live log streaming and action execution logs. |

---

## 7. Starter Guide & Boilerplate Code
```python
from lyzr_automata import Agent, Task, Workflow
from lyzr_automata.ai_models.openai import OpenAIModel

open_ai_model = OpenAIModel(api_key="OPENAI_API_KEY", parameters={"model": "gpt-4o"})

triage_agent = Agent(
    role="SRE Triage Lead",
    prompt_persona="Senior SRE expert at analyzing distributed telemetry and Kubernetes alerts."
)

triage_task = Task(
    name="Alert Triaging",
    agent=triage_agent,
    output_type="json",
    input_type="raw",
    instructions="Analyze the incoming JSON alert bundle, group related microservice errors, and identify severity."
)

workflow = Workflow()
workflow.add_task(triage_task)
```
