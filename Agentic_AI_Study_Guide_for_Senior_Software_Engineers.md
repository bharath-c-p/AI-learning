# Agentic AI Study Guide
## For Senior Software Engineers

**Version:** 1.0  
**Audience:** Senior software engineers, tech leads, architects  
**Purpose:** Practical study material on Agentic AI, focused on architecture, implementation, and production readiness

---

# Table of Contents

1. Executive Summary  
2. What Is Agentic AI?  
3. Why It Matters  
4. Core Concepts  
5. Agentic vs. Non-Agentic Systems  
6. Agent Architecture  
7. Planning, Tool Use, and Memory  
8. Reasoning Patterns  
9. Orchestration Models  
10. Guardrails and Safety  
11. Evaluation and Testing  
12. Production Architecture  
13. RAG vs. Agents vs. Workflows  
14. Common Failure Modes  
15. Design Patterns and Anti-Patterns  
16. Practical Implementation Stack  
17. Example System Design  
18. Hands-On Exercises  
19. Discussion Questions  
20. Glossary  
21. Recommended Reading  
22. Key Takeaways  

---

# 1. Executive Summary

Agentic AI refers to AI systems that can pursue goals over multiple steps, decide actions, use tools, and adapt based on intermediate outcomes.

Unlike a simple chatbot that responds once per prompt, an agent can:

- break a task into sub-tasks
- call APIs or tools
- inspect results
- revise its plan
- continue until completion or failure

For senior engineers, the key shift is this:

> **Agentic AI is not just “LLM + prompt.” It is a control system around an LLM.**

The engineering challenge is not only model quality, but also:

- task decomposition
- state management
- tool reliability
- cost and latency control
- observability
- safety and governance
- evaluation under uncertainty

---

# 2. What Is Agentic AI?

An **agent** is a system that:

1. receives a goal
2. decides what to do next
3. acts via tools or model calls
4. observes outcomes
5. iterates until a stopping condition is met

### Definition

> **Agentic AI = goal-driven, iterative, tool-using AI with feedback loops.**

### Example

User request:

> “Analyze the incident trends in last month’s support tickets and draft a summary.”

A non-agentic system might generate a generic answer.

An agentic system might:

1. query the ticket database
2. group by severity and category
3. identify anomalies
4. fetch examples
5. summarize findings
6. draft a report
7. ask for clarification if the scope is ambiguous

---

# 3. Why It Matters

Agentic AI is becoming important because LLMs are increasingly able to:

- follow instructions
- reason over text and structured outputs
- use tools reliably enough for practical automation
- operate in multi-step workflows

### Business Value

- automate operational tasks
- accelerate analysis and research
- improve developer productivity
- reduce repetitive knowledge work
- create intelligent copilots and assistants

### Engineering Value

- enables higher-level abstractions
- bridges natural language and software systems
- allows dynamic task execution instead of rigid flows

---

# 4. Core Concepts

### Agent
A system that makes decisions and takes actions toward a goal.

### Tool
Any external capability the agent can invoke:

- API
- database query
- code execution
- search engine
- file system
- browser
- internal service

### Observation
The result returned by a tool or environment after an action.

### Policy
The strategy the agent uses to decide what to do next.

### Memory
State retained across steps or sessions:

- short-term context
- long-term user memory
- vector memory
- episodic logs
- task state

### Planner
Component that creates a task breakdown or execution plan.

### Executor
Component that performs actions, often tool calls.

### Reflection / Critique
A step where the agent reviews its output and corrects itself.

### Stopping Condition
The condition under which the agent stops:

- task completed
- max iterations
- budget exhausted
- confidence threshold reached
- human approval required

---

# 5. Agentic vs. Non-Agentic Systems

## Non-Agentic

- single-turn prompt/response
- fixed workflow
- no autonomous action selection
- limited to one model call or scripted steps

## Agentic

- multi-step decision making
- dynamic branching
- tool selection
- iterative refinement
- adaptive execution

### Practical Distinction

A workflow can look intelligent without being an agent.  
If all steps are predetermined, it is usually **orchestration**, not agentic behavior.

---

# 6. Agent Architecture

A practical agent usually includes these components:

- User interface
- Orchestrator
- Planner
- LLM reasoning core
- Tool layer
- State store
- Memory/Retrieval
- Safety/Policy layer
- Logging and observability
- Evaluation harness

## Typical Control Loop

1. Receive task
2. Understand objective
3. Create plan
4. Select next action
5. Call tool or model
6. Capture observation
7. Update state
8. Repeat
9. Finalize response

---

# 7. Planning, Tool Use, and Memory

## 7.1 Planning

Planning can be:

- explicit: model creates a plan first
- implicit: model decides step-by-step
- hybrid: coarse plan first, then adapt

### Good Planning Properties

- bounded
- decomposed into verifiable steps
- resilient to missing info
- able to recover from failure

## 7.2 Tool Use

Tool use is where agentic AI becomes useful in real systems.

### Examples

- database lookup
- Jira issue creation
- Slack message sending
- file editing
- code search
- browser navigation

### Tool Design Principles

- deterministic inputs/outputs
- strong schemas
- clear error handling
- idempotency when possible
- least-privilege permissions

## 7.3 Memory

Different memories solve different problems:

### Short-Term Memory
Current conversation or active task context.

### Long-Term Memory
Persistent user preferences or project facts.

### Episodic Memory
Past actions and outcomes for audit/replay.

### Semantic Memory
Facts, documents, embeddings, knowledge bases.

### Engineering Caution

Memory is not free intelligence. It can increase:

- hallucination risk
- privacy risk
- stale context
- retrieval noise

---

# 8. Reasoning Patterns

## ReAct
Reasoning + Acting in a loop:

- think
- act
- observe
- continue

Useful for tasks requiring incremental evidence gathering.

## Plan-and-Execute
1. generate a plan
2. execute sub-steps
3. revise if needed

Good for structured tasks.

## Reflect / Critique
After generating output, the model critiques its own work.

Useful for:

- reducing errors
- improving completeness
- checking consistency

## Tree Search / Branching
Explore multiple candidate paths and pick the best.

Useful when:

- the space of solutions is large
- correctness matters
- evaluation is possible

## Human-in-the-loop
A human approves critical steps:

- payments
- destructive actions
- external communications
- production changes

---

# 9. Orchestration Models

## Single-Agent

One agent handles the whole task.

**Pros**
- simple
- easy to observe
- lower coordination cost

**Cons**
- limited specialization
- can be brittle

## Multi-Agent

Multiple agents collaborate:

- planner
- researcher
- coder
- reviewer
- evaluator

**Pros**
- specialization
- parallelism
- better decomposition

**Cons**
- coordination complexity
- higher cost
- harder debugging

## Workflow-Based

A fixed pipeline with LLM steps at selected points.

**Pros**
- predictable
- easier testing
- safer for production

**Cons**
- less flexible

### Recommendation

For production systems, start with **workflow-first**, then add agentic behavior where flexibility truly matters.

---

# 10. Guardrails and Safety

Agentic systems can take actions, so safety matters much more than in chat-only systems.

## Common Guardrails

- tool allowlists
- action approval gates
- prompt injection detection
- output schema validation
- rate limits
- budget limits
- data access controls
- sandboxing
- human approval for risky actions

## Security Threats

- prompt injection from external content
- data exfiltration
- tool abuse
- unintended side effects
- privilege escalation
- unsafe code execution

## Reliability Techniques

- retries with backoff
- fallback models
- validation before execution
- constrained output formats
- circuit breakers
- observability and trace IDs
- rollback mechanisms

---

# 11. Evaluation and Testing

Agentic systems are hard to evaluate because the output is often a **trajectory**, not just a final answer.

## What to Evaluate

- task completion rate
- success after retries
- tool-call accuracy
- latency
- token cost
- safety violations
- user satisfaction
- calibration of confidence

## Test Layers

### Unit Tests
For prompt templates, parsers, and tool adapters.

### Integration Tests
For end-to-end tool flows.

### Simulation Tests
For complex agent behavior under controlled scenarios.

### Regression Tests
For known tasks and failure modes.

## Metrics

- exact task success
- partial success
- invalid tool call rate
- hallucinated action rate
- recovery rate from errors
- human override rate

---

# 12. Production Architecture

A mature agentic AI system usually includes:

- API gateway
- task queue
- execution service
- model provider abstraction
- tool execution sandbox
- state and session store
- telemetry pipeline
- policy enforcement
- human review UI
- evaluation dashboard

## Design Concerns

### Latency
Multi-step reasoning increases latency quickly.

### Cost
Each step may involve additional model calls and tool calls.

### Observability
You need full traces:

- prompts
- tool calls
- observations
- intermediate plans
- final output
- user corrections

### Failure Isolation
One bad tool should not crash the whole workflow.

### Reproducibility
Store sufficient context to replay a task.

---

# 13. RAG vs. Agents vs. Workflows

## RAG
Retrieval-Augmented Generation is best when the main issue is:

- missing knowledge
- document grounding
- answering from internal data

## Agents
Best when:

- the task requires action
- the next step depends on observations
- the plan is not fixed

## Workflows
Best when:

- the process is known
- predictability matters
- compliance is important

## Rule of Thumb

- **RAG** answers questions better
- **Agents** do tasks better
- **Workflows** keep systems reliable

Often, the best system combines all three.

---

# 14. Common Failure Modes

## Over-Planning
The agent spends too long planning and not enough doing.

## Tool Misuse
Wrong parameters, wrong tool, wrong sequence.

## Hallucinated State
The agent believes it has done something that never happened.

## Infinite Loops
Agent keeps revisiting the same step.

## Instruction Conflict
System prompt, user prompt, tool output, and memory disagree.

## Prompt Injection
External content hijacks the agent’s behavior.

## False Confidence
The agent produces a polished but incorrect result.

---

# 15. Design Patterns and Anti-Patterns

## Good Patterns

- bounded autonomy
- structured tool interfaces
- explicit state machine
- approval gates
- deterministic validation
- human fallback
- traceable execution

## Anti-Patterns

- giving the model unrestricted tool access
- hiding state inside prompts only
- relying on one-shot prompting for complex tasks
- skipping evaluation
- not logging intermediate steps
- using agents where a workflow is sufficient

---

# 16. Practical Implementation Stack

A typical stack might look like:

- **LLM provider:** OpenAI, Anthropic, or hosted open-source model
- **Orchestration:** custom service, LangGraph, Semantic Kernel, or similar
- **State store:** Postgres, Redis, DynamoDB
- **Vector store:** pgvector, Pinecone, Weaviate, Milvus
- **Queue:** Kafka, SQS, RabbitMQ
- **Observability:** OpenTelemetry, logs, traces, dashboards
- **Sandbox:** containers, jailed execution, restricted network access
- **Policy:** custom rules engine or middleware

### Important Architectural Choice

Do not make the LLM your source of truth.  
The source of truth should remain your application state and systems of record.

---

# 17. Example System Design

## Use Case
An internal engineering assistant that:

- reads Jira tickets
- searches code
- drafts implementation plans
- creates PR summaries
- posts updates to Slack

## Proposed Architecture

1. User submits request
2. Orchestrator classifies task
3. Planner creates high-level plan
4. Retriever fetches relevant docs/tickets/code
5. Executor invokes tools:
   - Jira API
   - code search
   - repo metadata
   - Slack API
6. Validator checks output format and policy
7. Human review required for external posting
8. Final response is delivered

## Safety Constraints

- cannot merge code
- cannot post externally without approval
- cannot access private repos unless explicitly allowed
- logs every tool invocation

---

# 18. Hands-On Exercises

## Exercise 1: Design a Bounded Agent
Design an agent that can research a technical topic and produce a summary in under 5 tool calls.

Focus on:

- planning
- stopping condition
- guardrails

## Exercise 2: Build a Tool Schema
Define a JSON schema for a “create incident summary” tool.

Focus on:

- required fields
- enum constraints
- validation errors

## Exercise 3: Compare Architectures
Implement three versions of a support assistant:

1. prompt-only
2. RAG
3. agentic workflow

Compare:

- accuracy
- latency
- cost
- maintainability

## Exercise 4: Red-Team Prompt Injection
Create malicious document snippets and test whether your agent can ignore them.

## Exercise 5: Evaluate Agent Traces
Review five agent execution traces and identify:

- tool misuse
- unnecessary steps
- missing validation
- unsafe action attempts

---

# 19. Discussion Questions

1. When should you use an agent instead of a workflow?
2. How do you prevent prompt injection in agentic systems?
3. What is the difference between memory and retrieval?
4. How do you evaluate an agent beyond final answer quality?
5. Why is bounded autonomy important?
6. How would you design a rollback mechanism for tool-using agents?
7. What makes multi-agent systems harder to debug?
8. When is a simple RAG pipeline better than an agent?
9. How do you make agent outputs reproducible?
10. What metrics would you track in production?

---

# 20. Glossary

**Agent** — Goal-directed AI system that can act over multiple steps  
**Tool** — External capability used by the agent  
**Observation** — Result returned after an action  
**Planner** — Component that decides task decomposition  
**Executor** — Component that carries out actions  
**Memory** — Persisted state or knowledge used across steps  
**RAG** — Retrieval-Augmented Generation  
**Guardrail** — Safety or policy control  
**Prompt injection** — Malicious input that tries to alter system behavior  
**Bounded autonomy** — Limited freedom to act within constraints  
**Workflow** — Predefined sequence of steps  
**Trace** — Record of execution steps and tool calls  

---

# 21. Recommended Reading

## Conceptual

- papers and articles on ReAct, tool use, and planning
- material on prompt injection and LLM security
- research on evaluation of LLM agents

## Engineering

- agent orchestration frameworks
- OpenTelemetry for tracing
- secure sandboxing and execution isolation
- retrieval system design and vector search

## Practice

- build a small agent that uses 2–3 tools
- add trace logging
- add human approval
- add regression tests
- red-team it for injection and unsafe actions

---

# 22. Key Takeaways

1. Agentic AI is about **decision-making over time**, not just text generation.  
2. The real engineering problem is **control, safety, and observability**.  
3. Start with **workflows**, add **agents** where flexibility matters.  
4. Tool design, validation, and trace logging are critical.  
5. Production-grade agents need **bounded autonomy** and **human fallback**.  

---

# Appendix: Suggested Learning Path

## Week 1
- Understand core terms
- Compare chat vs. agents vs. workflows
- Study tool design and control loops

## Week 2
- Implement a simple ReAct-style agent
- Add schema validation
- Add tracing and logs

## Week 3
- Add retrieval and memory
- Introduce safety gates
- Build evaluation tests

## Week 4
- Deploy to a sandbox environment
- Measure cost, latency, and success rate
- Red-team and harden the system
