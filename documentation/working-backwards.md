# pytest-agent-bdd — Working Backwards

*Date: November 2026 — Version 1.0*
*Author: Bernard Paques*

---

## 1. Verdict and next actions

**Verdict: Test first.**

The problem is real, the architecture is sound, the positioning is differentiated. The critical assumption — that Python developers who have deployed agentic systems feel the behavioral contract gap acutely enough to change their testing workflow — is unvalidated. Run the 10-conversation test before the next development sprint.

**Next 3 actions:**

1. **This week** — Publish `pytest-agent-bdd` placeholder to PyPI. Lock the name. A minimal `pyproject.toml`, a README pointing to the GitHub repository, version `0.0.1`. Thirty minutes of work. Non-negotiable.
2. **Within 2 weeks** — Have 10 conversations in the pytest-bdd and Pydantic AI communities. Use the press release as the pitch artifact, not the README and not the code. Ask one question: *"Would you add this to your CI pipeline? What would stop you?"* Record every answer. If fewer than 3 say yes unambiguously, return to Stage 2 and revisit the customer definition before writing more code.
3. **Within 4 weeks** — Complete the LangGraph adapter tested against a real agent in CI. Send one message to the Strands developer relations team referencing the AgentCore certification and asking for a conversation about testing patterns for agentic deployments.

---

## 2. Customer questions

| # | Question | Answer | Confidence |
|---|---|---|---|
| **Who** | Python developer or tech lead at a team that has deployed at least one agentic system in production. Writes pytest today. Responsible for CI and behavioral correctness. 2–20 engineers, no dedicated QA team. Already uses or is evaluating pytest-bdd. | Assumption |
| **Problem** | When an agent changes — prompt rewritten, model swapped, tool renamed — there is no executable specification to catch behavioral regressions before production. No shared, enforced contract between agents in multi-agent systems. The gap between TDD practice and agentic reality is real but unaddressed by any existing tool. | Anecdote + literature |
| **Benefit** | Write a `.feature` file that expresses how the agent must behave, get the team to agree on it, and run it in CI. Regressions are caught before deploy. The same file is the contract the agent is held to — readable by non-engineers, writable by AI agents, executable by pytest. | Assumption |
| **Evidence** | RealPython `tdd-ai-agents` (2026): a developer rebuilt the pytest-agent-bdd scaffold by hand, with ad hoc scripts — classic unmet-need signal. Academic literature (ABTest, τ-bench, TRAJECT-Bench) confirms the problem. Zero direct customer conversations — this is the critical gap to close in the next 2 weeks. | Weak |
| **Experience** | Install the plugin, wrap the agent in `CallableAdapter`, copy a template scenario from the library, run pytest. First behavioral contract in under 10 minutes, no API key, no new test runner to learn. | Assumption |
| **Success metrics** | 5 real-agent beta users in 6 weeks. At least 1 regression caught in CI before production per beta user. Time to first passing test < 10 minutes for 80% of testers. Kill criterion: after 10 serious conversations with target developers, fewer than 3 say they would add this to their CI pipeline. | Assumption |

---

## 3. Press release

*Draft 2 — requires a real adopter quote before publication. Target publication: May 2027.*

---

**pytest-agent-bdd — Bring Your Agentic Systems Under CI Control With the Gherkin and pytest Tools You Already Know**

*For Python teams that have deployed agentic systems and need behavioral contracts that run in CI*

---

**Paris, May 2027** — Today, `pytest-agent-bdd` reaches its first stable release on PyPI. The plugin extends pytest and pytest-bdd to cover AI agents: teams write Gherkin scenarios to express how an agent must behave — which tools it calls, in what order, with what arguments — and pytest enforces those contracts in CI alongside existing tests.

No new test runner. No separate evaluation platform. No API key required to get started.

**The problem it solves**

Python teams that build agentic systems have inherited strong testing practices. They write pytest. Some write Gherkin. But when an agent changes — a prompt rewritten, a model swapped, a tool renamed — nothing in the existing stack catches a behavioral regression before production. The gap between TDD and agentic systems is real, and it shows up as silent failures: an eligibility check skipped, a tool called in the wrong order, a refund processed without authorization.

The best teams solve this by hand: custom assertion helpers, bespoke scripts, ad hoc fixtures. Each team rebuilds the same scaffold. None of it is shared, versioned, or readable outside the engineering team.

**What pytest-agent-bdd provides**

A `.feature` file becomes the behavioral contract for an agent. Writing the scenario is the first act of alignment — it forces the team to agree on what the agent must do before testing whether it does it. Agents can draft feature files from requirements. Humans refine them. pytest enforces them in CI. The file lives in the repository, versioned alongside the code it specifies.

```gherkin
Scenario: Process an authorized refund
  Given the agent input field "confirmed" is "yes"
  When I ask "Please refund order ORD-123"
  Then the agent should invoke the "process_refund" tool
  And the "check_eligibility" tool should be invoked before the "process_refund" tool
  And the "process_refund" tool should be called with "amount" equal to "100"
```

When a scenario fails, the error report shows the expectation, the actual tool calls in order, and a trace excerpt — not a Python stack trace. The team sees immediately what the agent did, what it was supposed to do, and where it diverged.

**Why Gherkin, not Python or JSON**

Python expresses implementation. JSON expresses data. Gherkin expresses behavior — what must be true, not how to achieve it. It is the only format that a non-engineer can review, an AI agent can generate, and a test runner can execute from the same file without translation. For agentic systems where behavior is the contract, that property is not a convenience. It is the point. BDD is also the most mature approach for aligning domain language with software behavior — Domain-Driven Design practitioners have known this for 15 years. For agentic systems, anchoring the contract in domain vocabulary rather than code is what makes it survive model and framework changes.

**What early adopters said**

*(Real adopter quote — to be added before publication)*

**Getting started**

```bash
pip install pytest-agent-bdd
```

First behavioral contract in under 10 minutes. A template library covers the most common agent patterns — tool call assertions, execution ordering, state validation, semantic evaluation via custom judges. LangGraph, Pydantic AI, and OpenAI Agents SDK integrations ship in the box. An adapter for any other Python agent takes an afternoon.

Documentation, a worked example with a deterministic agent (no API key needed), and an adapter guide are available at [github.com/bernardpaques/pytest-agent-bdd]. MIT license.

---

## 4. External FAQ

**Q1: I already write pytest for my agents. Why do I need this?**

You probably have assertion helpers that check whether a tool was called, whether the response contains a keyword, whether the execution succeeded. pytest-agent-bdd does not replace those — it gives them a standard vocabulary, a shared fixture layer, and a Gherkin interface that makes the behavioral contract readable outside the test file. The difference between a bespoke `assert_tool_called("process_refund")` buried in a test function and a Gherkin scenario is not technical. It is the difference between a test that proves something to the CI pipeline and a contract that communicates something to the whole team.

**Q2: Do I need to know Gherkin to use this?**

No. The template library covers the most common agent patterns — tool call assertions, execution ordering, state validation, semantic evaluation. Most teams start by copying a template and editing the scenario text. Gherkin is learnable in 20 minutes; the investment pays back the first time a non-engineer reads a scenario and catches a misspecified behavior before it is built. The best feature files are anchored in domain vocabulary, which is also what makes them a natural fit for Domain-Driven Design practices.

**Q3: Which agent frameworks does it support?**

The core works with any Python callable — no framework dependency, no API key required. LangGraph, Pydantic AI, and OpenAI Agents SDK integrations ship in the box. Writing an adapter for another framework means implementing one method: `run(input) -> AgentExecution`. The adapter guide covers it in detail. Third-party adapters register via entry points.

**Q4: How does it handle non-deterministic agent behavior?**

Deterministic assertions — tool called, tool not called, argument value, execution order — are exact. For semantic assertions, register a judge: any object with `evaluate(input, actual, expected) -> Judgment`. The judge can be an LLM, a Python function, or a human workflow. The plugin validates judge reliability separately, against human-labelled datasets, so you know whether to trust its verdicts before you gate CI on them.

**Q5: What does a failing scenario look like?**

The error report shows the expectation, the actual tool calls in order with their arguments, and a trace excerpt. It does not show a Python stack trace. The goal is that a developer who did not write the scenario can read the failure and understand immediately what the agent did versus what it was supposed to do.

**Q6: Can I run only agent tests, or only judge validation tests?**

```bash
pytest -m agent_bdd          # agent acceptance tests only
pytest -m judge_validation   # judge validation only
```

Both markers are registered by the plugin. Agent tests and conventional pytest tests coexist in the same suite with no configuration.

**Q7: What does it cost?**

MIT license. Free. No hosted service, no telemetry, no account required.

---

## 5. Internal FAQ

**Q1: Why now?**

The inflection point is 2025–2026. Agentic systems moved from experiments to production. Teams that deployed agents are now running into behavioral drift, silent regressions, and the absence of any standard way to specify what an agent must do. The RealPython `tdd-ai-agents` article — published in 2026 by a serious Python publication — shows a developer rebuilding the pytest-agent-bdd scaffold by hand, from scratch, without knowing a standard exists. That is the clearest signal that the market is ready and the standard does not yet exist.

**Q2: Why Gherkin? Why not a Python DSL or a JSON schema?**

Python expresses implementation. JSON expresses data. Gherkin expresses behavior — what must be true, not how to achieve it. It is the only format that a non-engineer can review, an AI agent can generate, and a test runner can execute from the same file without translation. The table below, derived from analysis of three major RealPython tutorials on agent testing, shows the gap:

| Dimension | Agentic Engineering | TDD With AI Agents | LLM Evaluation |
|---|---|---|---|
| Contract form | Natural-language prompt | Prose + first test | JSON rubric + Pydantic |
| Machine-checkable | No | Partially | Partially |
| Contract versioning | None | None | None |
| Formal invariants | No | No | No |
| Agent-writable | No | No | No |

All three treat the behavioral contract as a human communication artifact, never a machine-enforceable specification. None reaches the level of an executable behavioral contract.

**Q3: Why not extend an existing tool — DeepEval, promptfoo, LangSmith?**

Those tools measure output quality or observe execution. They answer "how good was the response?" and "what happened?" pytest-agent-bdd answers "did the agent behave as specified?" The question is different, and the answer belongs in the repository alongside the code, not in a dashboard. The plugin lives inside pytest — the tool Python developers already run in CI — which means zero new infrastructure, zero new accounts, and zero friction for a team that already has a test suite.

**Q4: What is our unfair advantage?**

Two things. First, the pytest-bdd community. Developers who already use pytest-bdd have paid the Gherkin adoption cost — the single largest friction barrier for new users. They already write `.feature` files, understand step definitions, and run Gherkin in CI. pytest-agent-bdd is a natural extension of their existing practice. This community is reachable directly: pytest-bdd GitHub discussions, the pytest Discord, PyCon talks, and the pytest-bdd maintainers themselves. Second, direct practitioner experience with the two most strategically important framework communities — Pydantic AI and AWS Strands/AgentCore — which enables peer-level conversations rather than cold pitches.

**Q5: How big is the opportunity?**

Bottom-up estimate, rough and honest. pytest itself has 300M+ monthly downloads. pytest-bdd has ~1.5M. A realistic 3-year ceiling for a well-maintained pytest plugin in a growing niche is 500K–2M monthly downloads. The addressable population is every Python team that has deployed or is deploying an agentic system — a number growing faster than any other segment in Python right now. This is not a large-market commercial play. It is a high-value infrastructure play: low revenue potential, high influence potential, strong career and credibility return for the maintainer.

**Q6: What are the unit economics?**

Zero marginal cost — MIT open source, no hosted infrastructure. The investment is maintainer time: estimated 7–10 weeks to V1, then 2–5 hours per week ongoing. The return is influence, adoption, and optionality. A hosted CI service, enterprise support, or consulting is possible if adoption reaches scale, but none of that is planned or required for the project to succeed on its own terms.

**Q7: What does it take to build V1?**

Approximately 4,000 lines of production code, 3,000 lines of tests, 30–45 pages of documentation. 7–10 weeks for one experienced Python developer working full-time, or 4–6 months at sustainable part-time pace. The MVP checklist in `docs/roadmap.md` is 80% complete. Critical remaining items: LangGraph adapter tested in CI against a real agent, Pydantic AI adapter, shared adapter contract test suite, template library, and documentation site. None of these are technically hard. All of them require sustained attention.

**Q8: Which frameworks are in scope for V1?**

| Framework | Who builds it | Rationale |
|---|---|---|
| CallableAdapter | Done | Baseline — any Python agent |
| Pydantic AI | First-party | Direct practitioner experience, strong audience overlap, typed contracts align with Pydantic philosophy |
| LangGraph | First-party | Largest existing community, skeleton already exists |
| OpenAI Agents SDK | First-party or contributor | Brand association, broad reach |
| Strands (AWS) | Relationship first, adapter second | AWS backing, AgentCore deployment path, enterprise optionality |
| CrewAI | Community contributor | V2 |
| AutoGen | Community contributor | V2 or later |

Maximum two first-party adapters beyond CallableAdapter for launch. Every additional first-party adapter built in V1 is time not spent on the template library, documentation, and beta user conversations — which matter more.

**Q9: What are the top three risks?**

*Adoption risk:* Gherkin has real friction. Even experienced developers need practice. Mitigation: template library from day one, five-minute quickstart validated with real users before release, deterministic example agent that requires no API key.

*Timing risk:* A well-resourced competitor — LangSmith, DeepEval, or a framework vendor — ships a pytest plugin before V1 reaches stability. Mitigation: publish the PyPI package immediately to lock the name; reach V1 within 6 months; the Gherkin positioning is a moat that a metrics-focused tool cannot easily replicate.

*Maintainer risk:* Solo project. If the maintainer loses interest or capacity, the project stalls. Mitigation: recruit 3–5 active contributors before V1; one maintainer per integration; design for contributor-friendliness from the first commit.

**Q10: What are we deliberately not doing in V1?**

No hosted service. No proprietary evaluation platform. No automatic agent detection. No universal trace format. No multi-turn conversation fixtures. No async adapter protocol. No browser or UI agent support. All of these are real needs; none are required for the first useful behavioral contract to run in CI.

**Q11: What has to be true for this to succeed?**

Three things, in order. First: at least 5 developers run it on a real agent in the first 6 weeks and report that it caught something they would have missed. Second: the template library is good enough that a new user does not start from a blank file. Third: at least 2 external contributors own an integration before V1 — the project cannot be one person's side project by launch day.

**Q12: What would make us stop?**

After 10 serious conversations with target developers — people who have deployed agentic systems in Python — fewer than 3 say they would add this to their CI pipeline. Or: a major framework vendor ships an equivalent pytest plugin with their brand behind it before we reach alpha. Either is a signal to reassess honestly, not necessarily to stop.

**Q13: What are the alternatives, including doing nothing?**

Doing nothing: each team continues building bespoke assertion scaffolds. The cost is duplicated effort and no shared vocabulary — the status quo the RealPython articles document. Existing tools: DeepEval and promptfoo are the closest — both support pytest, both do semantic evaluation. Neither does behavioral contracts in Gherkin, neither lives natively in the pytest ecosystem, neither addresses tool call ordering or execution sequencing. The real alternative is a future version of one of those tools adding a Gherkin layer. That risk is real and the mitigation is speed and community depth.

---

## 6. User guide

### Getting started — first 10 minutes

**Prerequisites:** Python 3.10+, pytest 8+, an existing Python agent or the customer-support example.

```bash
pip install pytest-agent-bdd
```

No API key. No account. No configuration file required to start.

**Step 1 — Wrap your agent.**

In `conftest.py`, register your agent using `CallableAdapter`. Any Python callable that takes an input and returns an output works:

```python
import pytest
from pytest_agent_bdd import CallableAdapter
from my_app import my_agent

@pytest.fixture
def agent():
    return CallableAdapter(my_agent)
```

**Step 2 — Write your first scenario.**

Create `features/my_agent.feature`. Start from a template — copy the closest pattern from the template library and edit the scenario text to match your agent's domain:

```gherkin
Feature: My agent handles requests

  Scenario: Agent responds successfully
    When I ask "What is the return policy?"
    Then the agent should respond successfully
    And the response should mention "30 days"
```

**Step 3 — Bind the feature file and run.**

```python
# test_my_agent.py
from pytest_bdd import scenarios

scenarios("features")
```

```bash
pytest
```

The first run confirms the agent responds. When it fails, the report shows what the agent said, what was expected, and why the assertion failed — not a stack trace.

---

### Core tasks

**Task 1 — Assert tool calls**

```gherkin
Then the agent should invoke the "check_eligibility" tool
And the agent should not invoke the "process_refund" tool
```

**Task 2 — Assert execution order**

```gherkin
Then the "check_eligibility" tool should be invoked before the "process_refund" tool
```

This catches the most dangerous class of agent regression: a safety check bypassed or a tool called out of sequence.

**Task 3 — Assert tool arguments**

```gherkin
Then the "process_refund" tool should be called with "amount" equal to "100"
```

**Task 4 — Semantic evaluation via a judge**

```python
@pytest.fixture
def judges():
    return {"factuality": MyFactualityJudge()}
```

```gherkin
Then the response should pass evaluation by "factuality" against "the return policy is 30 days"
```

**Task 5 — Run agent tests in CI**

```bash
pytest -m agent_bdd
```

Add this to your CI pipeline alongside existing test runs. No new infrastructure required.

---

### Key concepts

**AgentAdapter** — the only boundary between the plugin and your agent. Implement `run(input) -> AgentExecution` to integrate any framework. The normalized `AgentExecution` carries output, tool calls, trace, state, status, and error.

**AgentExecution** — a single run of the agent. Function-scoped: nothing leaks between scenarios. Derived fixtures (`agent_result`, `tool_calls`, `agent_trace`, `agent_state`) read from it.

**Judge** — anything with `evaluate(input, actual, expected) -> Judgment`. Not required for deterministic assertions. Required for semantic evaluation. Validated separately from the contract it enforces.

**Template library** — a curated set of `.feature` file patterns for common agent behaviors. The starting point for new users. The highest-leverage asset for reducing Gherkin adoption friction.

---

### Troubleshooting and known limits

**"I don't see my tool calls."** The adapter is not recording them. `CallableAdapter` requires that your agent calls tools through the `ToolRecorder` it provides. If your agent calls tools directly, wrap the tool functions before passing them. The LangGraph and Pydantic AI adapters handle this automatically.

**"My agent is non-deterministic and the scenario fails intermittently."** Deterministic assertions should not be non-deterministic if the agent is working correctly. If they are, the agent has a behavioral stability problem the test is correctly surfacing. For genuinely probabilistic assertions, use a judge with a threshold, not a deterministic step.

**"I want to test a multi-turn conversation."** Multi-turn conversation fixtures are not in V1. The current workaround is chained `When I ask` steps feeding state forward through `agent_state`. A `Conversation` fixture is on the roadmap for V2.

**"My framework is not supported."** Implement `AgentAdapter` — one method, `run(input) -> AgentExecution`. Estimated effort: an afternoon for a straightforward framework, a day for one with complex trace extraction.

**Known V1 limits:** no async adapter protocol, no universal trace format, no automatic agent type detection, no multi-turn conversation fixture, no browser or UI agent support.

---

### Experience sketch — the happy path

```
Developer                    pytest-agent-bdd             Agent
    │                               │                        │
    │  pip install                  │                        │
    │  copy template                │                        │
    │  edit scenario text           │                        │
    │  pytest ──────────────────────▶                        │
    │                               │  adapter.run(input) ──▶│
    │                               │                   ◀───│ AgentExecution
    │                               │  assert tool calls     │
    │                               │  assert order          │
    │                               │  assert arguments      │
    │  ◀── PASSED ──────────────────│                        │
    │                               │                        │
    │  [change prompt or model]     │                        │
    │  pytest ──────────────────────▶                        │
    │                               │  adapter.run(input) ──▶│
    │                               │                   ◀───│ AgentExecution
    │  ◀── FAILED ──────────────────│                        │
    │  Expected: check_eligibility  │                        │
    │  before process_refund        │                        │
    │  Actual: process_refund       │                        │
    │  called first. check_         │                        │
    │  eligibility never called.    │                        │
```

**Critical friction point:** Connecting a real agent's tool calls to the `ToolRecorder` is the highest-friction step in onboarding. For agents that call tools through internal mechanisms — LangGraph nodes, Pydantic AI tool calls, OpenAI function calling — the adapter must intercept and normalize those calls. This requires a dedicated troubleshooting section and a worked example for each supported framework before launch. If a developer cannot see their tool calls in the first 10 minutes, they will not reach the first passing scenario.

---

## 7. Open assumptions and tests

| # | Assumption | Risk | Uncertainty | Cheapest test |
|---|---|---|---|---|
| **1** | Python developers who have deployed agents feel the behavioral contract gap acutely enough to change their testing workflow | High | High | 10 conversations in pytest-bdd and Pydantic AI communities within 2 weeks. This is the kill criterion test. Run it before writing more code. |
| **2** | Gherkin friction is manageable with a good template library | High | Medium | Give 5 developers the template library and measure time to first passing test. Target: under 10 minutes for 80%. |
| **3** | Tool call interception works cleanly across Pydantic AI and LangGraph without breaking the onboarding experience | High | Medium | Build both adapters against a real agent, not a mock. Test in CI before claiming framework support. |
| **4** | The pytest-bdd maintainers are receptive to a plugin that extends their ecosystem | Medium | High | One GitHub discussion post or direct message. Low cost, high signal. |
| **5** | Strands/AWS is interested in a testing layer for AgentCore deployments | Medium | High | One email to the Strands developer relations team referencing the AgentCore certification. |
| **6** | 2–3 external contributors will own integrations before V1 | Medium | Medium | Recruit specifically from Pydantic AI and pytest-bdd communities with scoped issues and clear acceptance criteria. |
| **7** | The PyPI name `pytest-agent-bdd` is still available | Low | Low | Check and publish a placeholder package today. 30 minutes. Non-negotiable. |

---

## 8. Revision log

| Version | Date | What changed | Why |
|---|---|---|---|
| 1.0 | November 2026 | Initial Working Backwards document | First pass through all five stages of the working-backwards method |
