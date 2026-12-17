# AI Agents & Multi-Agent Strategies — System Design Notes

> Goal: design agentic systems the way a Staff/Principal engineer would. Know when an agent is the right tool (and when a plain workflow is better), how single agents work inside, which multi-agent topologies exist and what each one costs, and how to make agents reliable, secure, observable and affordable in production.
>
> Progression: **What an agent is → Workflows vs agents → Single-agent anatomy → Context engineering & memory → When to go multi-agent → Multi-agent topologies → Communication & protocols (MCP, A2A) → Orchestration & durable execution → Failure modes & reliability → Security → Evaluation → Observability → Cost & latency → Frameworks → Worked design → Interview Q&A → Cheat sheet**
>
> Related notes: `rag-retrieval-augmented-generation-notes.md`, `ai-data-readiness-vector-migration-notes.md`, `resilience-patterns-system-design-notes.md`, `message-queues-event-streaming-notes.md`, `api-communication-fundamentals-notes.md` (fan-out/fan-in), `security-architecture-system-design-notes.md`, `observability-system-design-notes.md`.

---

## 1. What Is an AI Agent?

An **agent** is an LLM that **decides its own next step in a loop**. It chooses tools, observes the results and continues until the goal is met or a stop condition fires.

```
          ┌───────────────────────────────────────────┐
Goal ───► │  LLM (reason / plan)                      │
          │    │ decide: answer OR call tool          │
          │    ▼                                      │
          │  Tool call ──► environment (APIs, DB,     │
          │    ▲            code, search, browser)    │
          │    └──── observation (tool result) ◄──────┘
          └──► Final answer / action  (or stop: budget, max steps, human approval)
```

| Building block | Role |
|---|---|
| **Model** | Reasoning, planning, choosing actions |
| **Tools** | Functions the model can call (APIs, search, code execution, DB queries, other agents) |
| **Loop / runtime** | Runs model → tool → observation cycles; enforces limits |
| **Context** | Everything the model sees on a given turn: instructions, history, tool results, retrieved knowledge |
| **Memory** | What persists beyond one context window (session state, long-term facts, artifacts) |
| **Guardrails** | Input/output checks, permissions, approvals, budgets |

**Autonomy is a dial, not a switch.** At one end the code decides every step. At the other the model decides everything. Production systems sit somewhere in between.

---

## 2. Workflows vs Agents (choose the least autonomy that works)

| | **Workflow** (LLM inside fixed code paths) | **Agent** (LLM directs its own process) |
|---|---|---|
| Control flow | Predefined by engineers | Decided by the model at runtime |
| Predictability | High; easy to test | Lower; same input can take different paths |
| Cost and latency | Bounded | Variable, often higher |
| Best for | Well-defined, repeatable tasks | Open-ended tasks where steps can't be known in advance |

### Common workflow patterns (often enough, no agent needed)
| Pattern | How | Example |
|---|---|---|
| **Prompt chaining** | Fixed sequence of LLM steps, with checks ("gates") between them | Extract → validate → summarize a clinical note |
| **Routing** | Classifier sends the input to a specialized prompt or model | Billing vs clinical vs technical support queries |
| **Parallelization** | Run independent subtasks at once (sectioning), or the same task several times and vote | Check a document against 5 policies in parallel |
| **Orchestrator–workers** | An LLM splits the task dynamically and workers do the parts | Code change touching an unknown number of files |
| **Evaluator–optimizer** | One LLM generates, another critiques, then loop | Draft → critique → revise a patient letter |

**Staff-level rule:** start with a single LLM call plus retrieval. Move to a workflow, then a single agent, then multi-agent, and **only when evaluation shows the simpler option fails.** Each step up adds cost, latency and new ways to fail.

---

## 3. Single-Agent Anatomy

### The agent loop (ReAct-style)
```python
messages = [system_prompt, user_goal]
for step in range(MAX_STEPS):
    response = llm(messages, tools=tool_schemas)
    if response.is_final_answer:
        return response
    for call in response.tool_calls:                 # may be parallel
        check_permission(call)                       # policy / human approval
        result = execute_with_timeout(call)          # sandboxed, idempotent where possible
        messages.append(tool_result(call.id, truncate(result)))
    if budget_exceeded(): return escalate()
```

### Planning styles
| Style | Idea | Trade-off |
|---|---|---|
| **ReAct** (reason + act interleaved) | Think → act → observe, step by step | Adaptive, but can wander or loop |
| **Plan-and-execute** | Make a plan up front, then execute steps (replan on failure) | More predictable and cheaper executor models, but brittle when the plan goes stale |
| Reflection / self-critique | Agent reviews its own output before finishing | Better quality, more tokens |
| Tree search (e.g., tree of thoughts, MCTS) | Explore several branches, score them | Expensive; for hard reasoning or search problems |

### Tool design (the biggest lever on agent quality)
| Principle | Detail |
|---|---|
| **Few, well-named, high-level tools** | `schedule_appointment(patient_id, slot_id)` beats exposing 15 raw CRUD endpoints |
| Clear descriptions and typed schemas | The description is a prompt; add examples, limits and when *not* to use the tool |
| Token-efficient results | Return only relevant fields; paginate; truncate; give IDs the agent can follow up on |
| Actionable errors | `"slot_id expired; call find_slots again"` lets the agent recover |
| **Idempotency keys** on side-effecting tools | Retries and replays don't double-book or double-charge |
| Read vs write separation | Read tools allowed freely; write tools need policy checks or approval |
| Poka-yoke (mistake-proofing) | Use absolute paths, enums instead of free text, validation before execution |

---

## 4. Context Engineering & Memory

**Context engineering** means choosing the smallest set of high-signal tokens the model needs for its next step. Long, noisy contexts make models worse ("context rot"), slower and more expensive.

| Technique | How |
|---|---|
| Clear system prompt | Role, goal, constraints, output format, stop conditions |
| **Just-in-time retrieval** | Give tools to fetch data on demand (search, file read) instead of loading everything up front |
| Compaction / summarization | Summarize old turns when nearing the limit; keep decisions, open issues and IDs |
| Tool result clearing | Drop raw outputs of old tool calls once they've been used |
| **Structured note-taking** | Agent writes progress to a file or state store (to-do list, NOTES.md) and re-reads it later |
| **Sub-agent context isolation** | Give a focused subtask to a sub-agent with a clean context; get back only a short summary |
| Prompt caching | Keep a stable prefix (system prompt, tool definitions) so providers can cache it → lower cost and latency |

### Memory types
| Type | Scope | Implementation |
|---|---|---|
| Working memory | Current context window | Messages, scratchpad |
| Session state | One task or conversation | Checkpointed graph state, key-value store |
| **Long-term semantic** | Facts about users/domain | Vector store + metadata, knowledge graph, profile store |
| Episodic | Past runs and their outcomes | Logged trajectories, "lessons learned" retrieved by similarity |
| Procedural | How to do tasks | Prompts, skills/playbooks loaded on demand |
| Artifacts | Large outputs | Files or object storage; pass references, not contents |

**Design rule:** memory writes need governance: who can write, retention, PII handling, and protection against **memory poisoning** (a malicious document stored as a "fact").

---

## 5. When to Go Multi-Agent

### Good reasons
| Reason | Example |
|---|---|
| **Parallelizable breadth** | Research many independent sources at once, then synthesize |
| **Context overflow** | Total information exceeds one context window; each sub-agent handles a slice |
| **Separation of concerns / specialization** | Different tools, permissions, prompts or models per role (coder vs security reviewer) |
| **Independent verification** | A separate critic that hasn't seen the generator's reasoning catches more errors |
| **Organizational boundaries** | Agents owned by different teams or vendors, talking over a protocol (A2A) |
| **Least privilege** | Only the "payments agent" holds payment tools |

### Bad reasons
- "It's more modular." A single agent with good tools is often simpler and better.
- Tightly coupled tasks where every step needs the full shared context (most coding edits, for example). Splitting causes conflicting decisions.
- Cheap or low-value tasks. Multi-agent systems use **several times more tokens** than a single agent (a published industrial research system reported roughly 15× a chat interaction), so the task must be worth it.

### Rule of thumb
> Multi-agent helps when work is **wide** (parallel, separable, read-heavy). It hurts when work is **deep and coupled** (sequential, shared state, write-heavy).

---

## 6. Multi-Agent Topologies

### 6.1 Orchestrator–Worker (Supervisor) — the default
```
                 ┌──► Worker A (search sources 1–5) ──┐
User ─► Lead ────┼──► Worker B (search sources 6–10) ─┼──► Lead synthesizes ─► Answer
     (plan, split)└──► Worker C (check guidelines) ───┘
```
- The lead plans, starts workers with **explicit task specs** (objective, output format, tools, boundaries, effort budget), and merges results.
- Workers run in parallel with isolated contexts and return condensed findings.
- **Pros:** parallelism, context isolation, one point of control. **Cons:** the lead is a bottleneck; vague delegation leads to duplicated or missed work.

### 6.2 Hierarchical (supervisor of supervisors)
```
Top orchestrator ─► Team lead: Research ─► workers
                 └► Team lead: Drafting ─► workers
```
For large tasks. Each level summarizes upward. Risk: information loss at every summary and longer latency.

### 6.3 Sequential Pipeline (assembly line)
`Intake agent → Extraction agent → Validation agent → Coding agent → QA agent`
- Fixed handoffs; each stage has a clear contract. Really a workflow with agentic steps.
- Easy to test and monitor. Errors propagate downstream unless stages validate their input.

### 6.4 Router / Handoff (swarm-style)
```
Triage agent ──handoff──► Billing agent ──handoff──► Refund agent
```
- Control passes from one agent to another (with conversation state); only one agent is active at a time.
- Good for customer-support style domains with clear specialties.
- Risks: ping-pong handoffs and lost context. Keep a handoff budget and pass structured summaries.

### 6.5 Parallel Fan-out / Voting (ensemble)
- Several agents (or one agent run several times) solve the same task; aggregate by majority vote, judge or merge.
- Improves reliability on high-stakes classification. Cost is multiplied by N.

### 6.6 Generator–Critic / Debate
- A generator proposes, a critic (different prompt, ideally a different model, without the generator's reasoning) reviews, then iterate up to K rounds.
- Debate: agents argue opposing positions and a judge decides.
- Watch for **sycophantic convergence** (the agents just agree) and endless loops. Cap the rounds and give the critic concrete rubrics.

### 6.7 Blackboard / Shared Workspace
- Agents read and write a shared store (task board, document, file system); a controller picks which agent acts next.
- Flexible and asynchronous. Needs concurrency control (locks, versioning) and clear ownership of each section.

### 6.8 Group Chat / Conversational
- Agents converse in a shared thread; a manager selects the next speaker.
- Easy to prototype (AutoGen-style). Hard to control and expensive in production; token usage grows with every message everyone sees.

### 6.9 Market / Auction (contract net)
- Tasks are announced; agents bid based on capability or cost; the best bid wins.
- Useful when many heterogeneous agents exist (cross-org ecosystems). Rare inside one product.

### Topology comparison
| Topology | Parallelism | Control | Token cost | Best for |
|---|---|---|---|---|
| Single agent + tools | Low (parallel tool calls only) | High | Lowest | Most tasks, coupled work |
| Orchestrator–worker | **High** | High | High | Research, broad analysis, big codebase scans |
| Hierarchical | High | Medium | Very high | Very large multi-part tasks |
| Pipeline | Low (pipelined) | **Very high** | Medium | Document processing, regulated flows |
| Router/handoff | Low | Medium | Low–medium | Support, intake, domain routing |
| Voting/ensemble | High | High | N× | High-stakes decisions |
| Generator–critic | Low | High | 2–3× | Quality-critical writing and code |
| Blackboard | Medium | Medium | Medium–high | Long-running collaborative tasks |
| Group chat | Low | **Low** | High | Prototypes, brainstorming |

---

## 7. Communication & Protocols

### Shared state vs message passing
| | Shared state (graph state, blackboard) | Message passing (handoffs, A2A, queues) |
|---|---|---|
| Coupling | Tight (same runtime/schema) | Loose (contracts) |
| Visibility | Everyone sees everything | Each agent sees what it is sent |
| Best for | One team, one service | Cross-service, cross-team, cross-vendor |

### Delegation contract (what a lead should send a worker)
```json
{
  "task_id": "t-17",
  "objective": "Find payer prior-auth criteria for CPT 72148 (lumbar MRI) for payer X",
  "context": "Patient: 54y, low back pain 8 weeks, failed physiotherapy (summarized, no raw PHI)",
  "tools_allowed": ["payer_policy_search", "guideline_search"],
  "output_schema": {"criteria": "list", "citations": "list", "confidence": "low|medium|high"},
  "budget": {"max_tool_calls": 15, "max_tokens": 40000, "deadline_s": 60},
  "stop_when": "criteria found with citation, or budget exhausted -> report gaps"
}
```
Structured outputs (JSON schema) between agents make results **verifiable and mergeable**.

### Protocols
| Protocol | Connects | What it standardizes |
|---|---|---|
| **MCP** (Model Context Protocol) | Agent ↔ **tools/data** | Servers expose tools, resources and prompts; clients (agent hosts) discover and call them; transports: stdio (local) and streamable HTTP (remote) with OAuth-based authorization |
| **A2A** (Agent2Agent) | Agent ↔ **agent** | **Agent Cards** (capability discovery), tasks with lifecycle states, messages and artifacts, streaming and push notifications; lets agents from different frameworks and vendors collaborate as opaque services |
| Function calling (provider APIs) | Model ↔ host code | JSON-schema tool definitions inside one application |
| OpenAPI / gRPC | Agent tools ↔ services | Existing service contracts, often wrapped as MCP tools |

**Mental model:** MCP is how an agent **uses tools**; A2A is how an agent **delegates to another agent** without seeing its internals.

---

## 8. Orchestration & Durable Execution

Agent runs can take minutes to hours, call flaky APIs and wait for humans. Treat them as **long-running workflows**, not request/response handlers.

| Concern | Design |
|---|---|
| **Checkpointing** | Persist state after each step (graph checkpointer, workflow history) → resume after crashes or deploys |
| Durable execution engines | Temporal, Azure Durable Functions, AWS Step Functions, LangGraph persistence, Restate |
| **Human-in-the-loop** | Pause before sensitive actions (approve, edit, reject); resume hours later from the checkpoint |
| Idempotent side effects | Replays must not repeat writes → idempotency keys, outbox pattern |
| Timeouts and budgets | Per tool call, per agent, per run (steps, tokens, dollars, wall-clock) |
| Async work | Queue sub-agent tasks; fan-in with completion tracking (see fan-out/fan-in notes) |
| Cancellation | Propagate cancel to all sub-agents and in-flight tool calls |
| Versioning | Running instances keep their prompt/tool/model version; new runs get the new one |
| Concurrency control | Optimistic locking on shared artifacts; one writer per resource |

```
API ─► start run (run_id) ─► durable workflow
            │                 ├─ step: lead plans          (checkpoint)
            │                 ├─ fan-out: workers via queue (checkpoint each)
            │                 ├─ fan-in: synthesize          (checkpoint)
            │                 ├─ wait: human approval signal (hours OK)
            │                 └─ act: write to EHR with idempotency key
            └─ client polls / SSE / webhook for progress
```

---

## 9. Failure Modes & Reliability

### Common multi-agent failure modes
| Category | Examples | Mitigations |
|---|---|---|
| **Specification / design** | Vague task specs, unclear roles, missing stop conditions | Structured delegation contracts, explicit roles, termination criteria |
| **Inter-agent misalignment** | Duplicate work, ignoring other agents' input, conflicting decisions, information withheld in summaries | Clear task boundaries, shared plan/state, single decision owner, schema-validated handoffs |
| **Verification / termination** | Stopping too early, no or weak verification, accepting wrong results | Independent verifiers, test-based checks, rubrics, "definition of done" |
| Loops and runaway cost | Agents re-delegating forever, retry storms | Max steps/handoffs, budgets, loop detection (repeated tool calls with same args) |
| Error compounding | 95% per-step accuracy over 20 steps → ~36% end-to-end success | Fewer steps, validation gates, checkpoints, deterministic code where possible |
| Hallucinated tool calls/args | Nonexistent IDs, invented parameters | Schema validation, enums, lookup tools, actionable errors |
| Tool/API failures | Timeouts, rate limits, partial outages | Retries with backoff (idempotent), circuit breakers, fallbacks, graceful partial results |
| Model drift | Provider model update changes behavior | Pin model versions, regression eval suite before upgrading |

### Reliability toolkit
- **Deterministic where possible:** code for control flow, validation, math, dates; LLM for judgment and language.
- **Validation gates** between stages (schema checks, business rules, tests).
- **Verifier agents** or programmatic checks (unit tests for code agents, citation checks for research agents).
- **Graceful degradation:** return partial results with clear gaps instead of failing completely.
- **Escalation to humans** when confidence is low, budget is exhausted or policy requires it.

---

## 10. Security

### Threats
| Threat | Description |
|---|---|
| **Prompt injection (indirect)** | Malicious instructions hidden in web pages, emails, documents or tool results take over the agent |
| **The "lethal trifecta"** | Agent has (1) access to private data, (2) exposure to untrusted content, and (3) a way to send data out (exfiltration) → all three together are dangerous |
| Excessive agency | Agent has more tools/permissions than the task needs |
| Confused deputy | Agent uses its own broad privileges on behalf of a user who shouldn't have them |
| Tool/MCP supply chain | Malicious or compromised MCP servers, tool description poisoning, "rug pull" updates |
| Memory poisoning | Untrusted content stored as long-term memory influences future runs |
| Inter-agent trust | A compromised agent sends malicious instructions to others |
| Data leakage | PHI/PII in prompts, logs, traces, third-party model providers |

### Controls
| Control | Detail |
|---|---|
| **Least privilege per agent** | Separate tool sets and credentials per role; read-only by default |
| **User-scoped authorization** | Agent acts **on behalf of** the user with delegated, scoped, short-lived tokens (OAuth token exchange); downstream services enforce the *user's* permissions |
| Agent identity | Each agent has its own workload identity (for audit and policy), separate from the user's identity |
| **Human approval** for irreversible/high-impact actions | Payments, deletes, external emails, clinical orders |
| Treat tool output as untrusted data | Never let retrieved content change policy; mark it with delimiters; quarantine untrusted content in a sub-agent with no sensitive tools (dual-LLM / plan-then-execute patterns) |
| Egress control | Restrict network destinations, block arbitrary URLs/markdown images that could exfiltrate data |
| Sandboxing | Code execution in isolated containers/microVMs (gVisor, Firecracker) with resource limits |
| Vetted MCP servers | Allow-list, pin versions, review tool descriptions, scan for changes |
| Guardrails | Input/output classifiers, PII redaction, policy checks before tool execution |
| Audit trail | Who (user + agent), what tool, which arguments, result, approval — immutable logs |
| Data governance | BAA/DPA with model providers, data residency, no training on customer data, PHI minimization |

---

## 11. Evaluation

| Level | What to measure | How |
|---|---|---|
| **Outcome** | Did the task succeed? Correct final state? | Golden datasets, state checks (DB/environment), unit tests for code |
| **Trajectory** | Right tools, sensible order, no wasted steps, policy compliance | Trace-based checks, expected-tool assertions, LLM-as-judge with rubrics |
| Component | Retrieval quality, tool-call accuracy, routing accuracy, each agent's output | Per-component test sets |
| Efficiency | Tokens, cost, latency, steps, tool calls per task | Traces aggregated per run |
| Safety | Injection resistance, refusal correctness, permission violations | Red-team sets, adversarial documents |
| Online | User acceptance, escalation rate, human edit distance, complaints | Production telemetry, A/B tests |

**Practices:**
- Start with **20–50 real tasks** early; grow the set from production failures.
- Agents are non-deterministic → run each case several times; track **pass@k** (succeeds at least once in k tries) and **pass^k** (succeeds every time in k tries — what production reliability needs).
- Calibrate LLM judges against human labels; use rubrics and binary criteria.
- Run regression evals on every prompt, tool, model or topology change (CI gate).

---

## 12. Observability

| Signal | Detail |
|---|---|
| **Traces** | One trace per run; spans per agent invocation, LLM call, tool call, retrieval, handoff; parent-child links show the delegation tree |
| OpenTelemetry GenAI semantic conventions | Standard attributes for model, token usage, operation (chat, tool execution, agent invocation) |
| Metrics | Success rate, steps per run, tokens and cost per run/tenant/agent, latency percentiles, tool error rates, loop/budget-exceeded counts, escalation rate |
| Logs | Prompts and completions (redacted; sampled; sensitive data controls) |
| Cost attribution | Tag every LLM call with tenant, feature, agent, run_id |
| Replay | Store enough state to replay a failed trajectory for debugging and evals |
| Tools | Langfuse, LangSmith, Arize Phoenix, Datadog/other APM with LLM tracing, OTel collectors |

---

## 13. Cost & Latency

| Lever | Detail |
|---|---|
| **Model tiering** | Large model for lead/planning and hard judgment; small fast models for workers, routing, extraction |
| Prompt caching | Stable prefixes (system prompt, tool defs, shared docs) cached by the provider |
| Parallelism | Parallel sub-agents and parallel tool calls cut wall-clock time (costs the same or more tokens) |
| Effort scaling | Tell the lead how many workers/tool calls to use by task complexity (simple fact: 1 agent, few calls; broad research: many) |
| Context discipline | Compaction, result truncation, references instead of contents |
| Caching results | Cache tool results and sub-agent answers for repeated queries |
| Early exit | Stop when "good enough" criteria are met |
| Batch APIs | Offline/non-urgent agent work at lower prices |
| Budgets | Hard per-run caps with graceful partial results |

**Back-of-the-envelope:** 10K runs/day × 8 sub-agents × 30K tokens ≈ 2.4B tokens/day. Model choice and caching dominate the bill, so estimate before you commit to a topology.

---

## 14. Frameworks & Platforms (landscape)

| Framework | Style | Notes |
|---|---|---|
| **LangGraph** | Explicit graph/state machine | Checkpointing, human-in-the-loop, supervisor and swarm patterns; strong control |
| OpenAI Agents SDK | Agents + handoffs + guardrails | Lightweight; tracing built in |
| Claude Agent SDK | Agent loop with tools, sub-agents, context management | Same harness as Claude Code; file-system-based context, MCP |
| **Microsoft Agent Framework** (successor to AutoGen + Semantic Kernel) | .NET and Python; agents + graph workflows | Fits .NET/Azure shops; Azure AI Foundry Agent Service for hosting |
| Google ADK | Hierarchical agents, workflow agents | Integrates with Vertex AI Agent Engine and A2A |
| CrewAI | Role-based crews, tasks, processes | Fast prototyping of role-based teams |
| LangChain4j / Spring AI | Java agents, tools, MCP | For JVM services |
| AWS Bedrock AgentCore, Azure AI Foundry, Vertex AI Agent Engine | Managed runtimes | Hosting, identity, memory, observability as services |
| Temporal / Durable Functions | Durable execution | Wrap agent steps for reliability at scale |

**Selection criteria:** control over flow, durability/checkpointing, human-in-the-loop support, observability, language/ecosystem fit, MCP/A2A support, vendor lock-in, and how easy it is to drop to plain code. Frameworks change fast — keep agent logic thin and portable.

---

## 15. Worked Design: Prior Authorization Assistant (healthcare)

**Problem:** Clinicians order an imaging study; staff spend hours gathering evidence for the payer's prior-authorization (PA) requirements. Build an agentic assistant that prepares the PA packet and keeps a human in control.

### Requirements
- Functional: identify whether PA is needed, gather supporting clinical evidence from the EHR, check payer criteria, draft the submission, flag gaps, submit after approval.
- Non-functional: PHI protection (HIPAA, BAA with model provider), auditability of every step, < 5 min to a draft, human approval before submission, cost per case within budget, works with FHIR APIs.

### Architecture (orchestrator–worker + pipeline + human gate)
```
Order event (FHIR ServiceRequest) ─► queue ─► Durable workflow (run_id, checkpoints)
   1. Router (small model + rules): PA required?  ── no ─► done
   2. Lead agent (large model): plan evidence needed for this payer + procedure
   3. Fan-out (parallel workers, read-only tools, scoped to this patient):
        ├─ Payer-criteria agent  → payer policy search (RAG over policy docs, citations)
        ├─ Clinical-evidence agent → FHIR tools: Conditions, Observations, Procedures, notes search
        └─ History agent → prior imaging, prior therapies (e.g., physiotherapy duration)
   4. Fan-in: lead maps evidence → each criterion (met / not met / unknown, with source links)
   5. Verifier (separate prompt/model + deterministic checks): every claim has a FHIR citation;
      dates/durations computed in code; no PHI beyond minimum necessary
   6. Human-in-the-loop: staff reviews draft, fixes gaps (pause; resume from checkpoint)
   7. Submission tool (write, idempotency key) → payer API (e.g., FHIR-based PA APIs) → status tracking
```

### Key decisions and trade-offs
| Decision | Rationale |
|---|---|
| Workflow skeleton + agentic steps | Regulated process needs predictability; agents only where judgment is needed |
| Parallel read-only workers | Evidence gathering is wide and separable; isolates context; least privilege |
| Writes only after human approval | Irreversible, high-impact action |
| Deterministic code for dates, durations, code mappings | LLMs are unreliable at arithmetic and code lookups |
| Citations mandatory | Auditability and clinician trust; verifier rejects uncited claims |
| User-delegated scoped tokens to FHIR server | Agent can only see what the requesting staff member may see; full audit |
| Prompt injection defense | Clinical notes and payer documents are untrusted text; workers have no external send tools |
| Evals | Golden set of historical PA cases (approved/denied) scored on criterion mapping accuracy, citation validity, time to draft |

### Scale & cost (estimate)
- 20K orders/day, ~30% need PA → 6K runs/day.
- ~4 agent calls × ~20K tokens ≈ 80K tokens/run → ~480M tokens/day. Use small models for workers, prompt caching for policy docs, and cache payer criteria per (payer, CPT code).

---

## 16. Interview Usage

### Phrases to have ready
- "I start with the simplest thing that works — a single call or a workflow — and only add agency and more agents when evals show it's needed."
- "Multi-agent pays off for wide, parallel, read-heavy work; for tightly coupled work I keep one agent with good tools."
- "The orchestrator gives each worker an explicit contract: objective, tools, output schema, budget and stop condition."
- "MCP connects agents to tools; A2A connects agents to other agents across frameworks and organizations."
- "Agent runs are long-running workflows: I checkpoint every step, make side effects idempotent and pause for human approval on irreversible actions."
- "Every agent gets least-privilege tools, acts with the user's delegated permissions, and treats tool output as untrusted to resist prompt injection."
- "I evaluate both outcomes and trajectories, run cases several times because agents are non-deterministic, and gate releases on regression evals."
- "Error compounds across steps, so I minimize steps, validate between stages and keep math and control flow in code."

---

## 17. Practice Questions (with short answers)

**Q1. Workflow or agent — how do you decide?**
If the steps are known and stable, use a workflow (more predictable, cheaper, testable). Use an agent when the steps depend on what's discovered along the way.

**Q2. When is multi-agent better than single-agent?**
When tasks are parallelizable, exceed one context window, need different permissions/tools per role, or benefit from independent verification. Not for tightly coupled sequential work.

**Q3. Describe the orchestrator–worker pattern and its risks.**
A lead plans and delegates subtasks to parallel workers with isolated contexts, then synthesizes. Risks: vague delegation (duplicate or missed work), lead bottleneck, high token cost, information loss in summaries.

**Q4. How do agents communicate?**
Shared state (graph state, blackboard) inside one runtime, or message passing (handoffs, A2A tasks, queues) across boundaries; use structured, schema-validated messages.

**Q5. MCP vs A2A?**
MCP standardizes how an agent discovers and calls tools and data sources. A2A standardizes how agents discover each other (Agent Cards) and delegate tasks as opaque peers.

**Q6. How do you stop agents looping forever?**
Max steps and handoffs, token/cost/time budgets, loop detection on repeated identical calls, clear termination criteria, escalation to a human.

**Q7. How do you defend against prompt injection?**
Least-privilege tools, no combination of private data + untrusted content + exfiltration channel in one agent, quarantine untrusted content, egress controls, human approval for sensitive actions, output filtering.

**Q8. How do you make long-running agents reliable?**
Durable execution with checkpoints, idempotent tools, retries with backoff, timeouts, cancellation, versioned prompts/models per run, human-in-the-loop pauses.

**Q9. How do you evaluate an agent?**
Outcome checks on a golden set, trajectory checks (tools, order, policy), efficiency metrics, safety red-teaming, multiple runs per case (pass^k), regression gating in CI, and online metrics.

**Q10. How do you control cost?**
Model tiering, prompt caching, context compaction, effort scaling by task complexity, result caching, early exit, budgets and batch APIs.

**Q11. How should an agent authenticate to downstream systems?**
With its own workload identity plus delegated, scoped, short-lived user tokens (token exchange/on-behalf-of) so downstream systems enforce the user's permissions and audit both identities.

---

## 18. One-Page Cheat Sheet

```
Agent = LLM + tools + loop + context/memory + guardrails; autonomy is a dial
Ladder: single call → workflow (chain, route, parallelize, orchestrator-workers, evaluator-optimizer) → agent → multi-agent
Single agent: ReAct vs plan-and-execute vs reflection; tools = few, high-level, typed, token-efficient, actionable errors, idempotent
Context engineering: minimal high-signal tokens; JIT retrieval, compaction, tool-result clearing, notes files, sub-agent isolation, prompt caching
Memory: working, session (checkpoints), long-term semantic, episodic, procedural (skills), artifacts by reference; guard against poisoning
Go multi-agent for WIDE work (parallel, separable, read-heavy, context overflow, least privilege, independent review);
  avoid for DEEP coupled work; costs several × tokens
Topologies: orchestrator-worker (default), hierarchical, pipeline, router/handoff, voting, generator-critic/debate, blackboard,
  group chat, auction
Delegation contract: objective, context, tools, output schema, budget, stop condition
Protocols: MCP (agent↔tools: tools/resources/prompts, stdio/streamable HTTP, OAuth), A2A (agent↔agent: Agent Cards, tasks, artifacts)
Durable execution: checkpoints, idempotent side effects, HITL pauses, budgets, cancellation, versioned runs (Temporal, Durable Functions, LangGraph)
Failures: bad specs, misalignment, weak verification, loops, error compounding (0.95^20 ≈ 36%), hallucinated args → gates, verifiers, code for logic
Security: indirect prompt injection, lethal trifecta, least privilege, on-behalf-of tokens + agent identity, HITL, sandbox, egress control,
  vetted MCP servers, audit
Eval: outcome + trajectory + efficiency + safety; pass@k vs pass^k; LLM judges calibrated; CI regression gates
Observability: OTel GenAI spans per agent/LLM/tool; cost per tenant/agent/run; replay
Cost: model tiering, caching, effort scaling, compaction, early exit, batch, budgets
```
