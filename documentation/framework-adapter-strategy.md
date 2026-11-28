# Framework adapter strategy

*Date: November 2026 — Version 1.0*

---

## Decision

Maximum two first-party adapters beyond `CallableAdapter` for the V1 launch. Every additional first-party adapter built in V1 is time not spent on the template library, documentation, and beta user conversations — which matter more for adoption.

---

## Framework landscape

### Tier 1 — First-party, V1

| Framework | Owner | Rationale |
|---|---|---|
| CallableAdapter | Done | Baseline — any Python callable, no framework dependency, no API key |
| Pydantic AI | First-party | Direct practitioner experience, strong audience overlap, typed contracts align with Pydantic philosophy, Pydantic community cares about correctness |
| LangGraph | First-party | Largest existing community, skeleton already exists in codebase |

### Tier 2 — First-party or strong contributor, V1 or immediate V2

| Framework | Owner | Rationale |
|---|---|---|
| OpenAI Agents SDK | First-party or contributor | Brand association, broad reach, large developer base |
| Strands (AWS) | Relationship first, adapter second | AWS backing, AgentCore deployment path, enterprise optionality, direct practitioner experience with AgentCore certification |

### Tier 3 — Community-contributed, V2 or later

| Framework | Owner | Rationale |
|---|---|---|
| CrewAI | Community contributor | Large community but API churn risk, enterprise pivot underway |
| AutoGen (Microsoft) | Community contributor | Research pedigree but Microsoft has a pattern of absorbing tools into larger products |
| Google ADK | Community contributor | Very new, Google has a poor track record of sustaining developer tools |
| Llama Index | Community contributor | Strong in RAG, weaker in agentic loops — thin overlap with target use case |

---

## Strategic principles

**Pydantic AI is the highest-priority first-party adapter.** The audience overlap is exceptional: developers who use Pydantic AI already value correctness, explicit typing, and testability. They are the warmest possible audience for behavioral contracts. Direct practitioner experience enables a peer-level introduction to that community.

**LangGraph ships because the skeleton exists and the community is too large to ignore.** The adapter must be fully working and tested in CI against a real agent before any external user sees the project. A skeleton that claims LangGraph support but fails on real agents destroys credibility faster than having no LangGraph support at all.

**Strands is the enterprise optionality bet.** The goal is a relationship with the Strands team in month one, not an adapter in month two. If the Strands team is interested, they may contribute the adapter themselves — that is the best outcome. One email referencing the AgentCore certification costs nothing.

**Community-contributed adapters need scoped issues before contributors.** The issue template in `docs/contributors.md` covers objective, scope, acceptance criteria, and effort estimate. A contributor cannot own an adapter without a clear definition of done.

---

## The tool call interception problem

The highest-friction point in adapter development is connecting framework-native tool calls to the `ToolRecorder`. Each framework has a different mechanism:

| Framework | Tool call mechanism | Interception approach |
|---|---|---|
| CallableAdapter | Explicit `tools` parameter | `ToolRecorder` passed directly |
| Pydantic AI | Typed tool functions registered on the agent | Wrap tool functions before agent initialization |
| LangGraph | Node execution and edges | Streaming callback or node-level hooks |
| OpenAI Agents SDK | Function calling via OpenAI API | Response parsing and tool call normalization |
| Strands | AgentCore tool registry | AgentCore execution context |

Each adapter must solve this for its framework. The shared adapter contract test suite — a critical remaining MVP item — is what ensures all adapters produce consistent `AgentExecution` objects regardless of how the interception is implemented.

---

## Outreach plan by framework community

| Community | Entry point | Message | Timing |
|---|---|---|---|
| pytest-bdd | GitHub discussions, maintainer direct message | Practitioner extending their ecosystem | Month 1 |
| Pydantic AI | GitHub discussions, Pydantic Discord | Pydantic-core user, pydantic-ai practitioner | Month 1 |
| Strands/AWS | Developer relations email | AgentCore certification, testing patterns for agentic deployments | Month 1 |
| LangGraph | LangChain Discord, GitHub | Most popular framework, first integration | Month 2 |
| OpenAI Agents SDK | OpenAI developer forum | Second integration, broad reach | Month 2–3 |

---

## Revision log

| Version | Date | What changed | Why |
|---|---|---|---|
| 1.0 | November 2026 | Initial framework adapter strategy | Derived from working-backwards session |
