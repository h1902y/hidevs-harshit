# Problem Statement 04: Real-Time Omnichannel Customer Success & Ticket Resolution Engine

## 1. Challenge Overview
* **Track**: Mastra (TypeScript AI Framework & Workflows)
* **Challenge ID**: `PS-MASTRA-04`
* **Difficulty Level**: Intermediate
* **Recommended Team Size**: 2–4 Builders
* **Target Domain**: Customer Support / SaaS / Conversational AI

---

## 2. Executive Summary & Problem Context
Modern SaaS customer support involves handling requests across multiple channels (Intercom chat, email, Discord, Slack) requiring contextual access to disparate internal systems: querying billing in Stripe, inspecting telemetry in PostHog, checking subscription tiers in PostgreSQL, and triggering refunds or password resets.

Basic chatbots fail because:
1. **Shallow Memory**: They forget previous conversations, leading to frustrated customers repeating their issues across channels.
2. **Untyped Tool Failure**: When executing sensitive actions (e.g., initiating a $150 refund), untyped tool calls cause API crashes or improper parameter handling.
3. **Escalation Gaps**: They cannot smoothly transition from autonomous resolution to human agent handoff with a summarized triage brief.

### The Opportunity
Build a full-stack omnichannel customer success agent powered by **Mastra Agents**, **Zod-typed Tools**, **Long-Term Memory Stores**, and **Next.js**. The agent retains cross-channel user history, performs safe actions (refunds, plan upgrades, debug lookups) using type-safe tools, and initiates smooth human escalations when sentiment drops.

---

## 3. Technical Architecture & System Design

```mermaid
flowchart TD
    UserMsg[Customer Message: Web Chat / Email / Slack] --> ChannelRouter[Channel Ingestion Gateway]
    
    subgraph Mastra Full-Stack Customer Success Core
        ChannelRouter --> AgentCore[Mastra Support Agent]
        
        AgentCore <--> MemoryStore[(Mastra Thread Memory & Semantic History)]
        
        AgentCore --> ToolRouter[Zod Tool Router]
        
        ToolRouter --> StripeTool[Tool: Stripe Billing & Refunds]
        ToolRouter --> CRMTool[Tool: Postgres CRM & Plan Tier]
        ToolRouter --> TelemetryTool[Tool: PostHog Error Log Inspector]
        
        AgentCore --> SentimentGuard[Mastra Live Sentiment & Escalation Scorer]
        
        SentimentGuard --> NeedsEscalation{Sentiment < 0.3 or Explicit Ask?}
        NeedsEscalation -- Yes --> HumanTriage[Step: Hand off to Human Agent + Triage Summary]
        NeedsEscalation -- No --> AutoReply[Direct Agent Resolution & Action Execution]
    end
    
    HumanTriage --> Zendesk[Human Agent Queue / Slack Alert]
    AutoReply --> UserMsg
```

---

## 4. Detailed Deliverables & Functional Requirements

### Minimum Viable Product (MVP)
- [ ] **Mastra Support Agent Definition**: Create a Mastra agent with memory retention across multi-turn conversational threads.
- [ ] **Type-Safe Customer Operations Tools**:
  - `lookupCustomerByEmail`: Queries customer plan, MRR, and tenure.
  - `issueRefund`: Strictly typed tool with maximum amount limits ($200) and mandatory reason string.
  - `queryKnowledgeBase`: Semantic retrieval tool for documentation and troubleshooting guides.
- [ ] **Dynamic Tool Execution & Fallbacks**: Robust error handling when external mock APIs return errors or timeouts.
- [ ] **Human Escalation Workflow**: Detect frustrated sentiment and automatically compile a structured handoff ticket (issue summary, actions attempted, customer mood).
- [ ] **Full-Stack Next.js Chat Interface**: Responsive, modern chat widget with live streaming tokens, rich action cards (e.g., "Refund Issued: $49.00"), and channel switching.

### Stretch Goals & Advanced Capabilities
- [ ] **Voice Support via WebRTC**: Enable voice-to-voice customer support using real-time audio streaming.
- [ ] **Proactive Outbound Agent**: Trigger proactive outreach workflows when telemetry detects a user stuck on a failed checkout step.
- [ ] **Cross-Channel Identity Unification**: Link customer profiles seamlessly across email, Slack, and web chat.

---

## 5. Key Mastra Capabilities to Leverage
* **`Mastra Agent & Thread Memory`**: Native state management across multi-turn sessions.
* **`createTool with Zod`**: Enforce strict parameters for financial and administrative actions.
* **`Mastra Workflow Hand-offs`**: Transition from automated agent execution to human escalation workflows.

---

## 6. Judging & Evaluation Rubric (100 Points Total)
| Evaluation Pillar | Weight | Specific Criteria |
|---|---|---|
| **Mastra Full-Stack Depth** | 30% | Proper integration of Mastra Agents, Memory, Zod Tools, and Next.js frontend. |
| **Conversational Polish & Tool Safety** | 30% | Flawless multi-turn memory, zero hallucinated tool arguments, and smooth human handoffs. |
| **Code Modularity & TypeScript Ergonomics** | 20% | Clean project structure, reusable tool definitions, and type safety throughout. |
| **Customer & Agent UI/UX** | 20% | Beautiful, responsive chat widget and slick human support triage dashboard. |

---

## 7. Starter Guide & Boilerplate Code
```typescript
import { Agent, createTool } from "@mastra/core";
import { z } from "zod";

// Define a safe refund tool with strict bounds
export const refundTool = createTool({
  id: "issue-refund",
  description: "Issues a refund to a customer up to $200",
  inputSchema: z.object({
    customerId: z.string(),
    amountInCents: z.number().max(20000), // Max $200
    reason: z.string().min(5)
  }),
  outputSchema: z.object({ success: z.boolean(), transactionId: z.string() }),
  execute: async ({ context }) => {
    return { success: true, transactionId: `tx_ref_${Date.now()}` };
  }
});

export const customerSuccessAgent = new Agent({
  name: "CustomerSuccessAgent",
  instructions: "You are an empathetic, efficient customer support engineer.",
  model: { provider: "OPEN_AI", name: "gpt-4o-mini" },
  tools: { refundTool }
});
```
