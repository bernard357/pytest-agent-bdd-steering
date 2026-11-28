# Positioning and messaging

*Date: November 2026 — Version 1.0*

---

## Core positioning statement

**pytest-agent-bdd is to agentic systems what pytest-bdd is to conventional software.**

Python developers adopt it because it fits their existing stack. The readable Gherkin scenarios are a side effect that naturally pulls in product managers and domain experts over time. The adoption path follows pytest-bdd exactly: engineer installs it, writes scenarios, shows them to a non-engineer, non-engineer starts contributing vocabulary. The two-layer scheme — engineer adopts, stakeholder collaborates — emerges from use, not from marketing.

---

## The differentiated claim

> Gherkin is the only format that is simultaneously readable by non-engineers, writable by AI agents, and executable as a test. It is a shared behavioral language across the entire team — human and agent alike.

This claim is not made by any competitor. It is defensible because:

- Python expresses implementation, not behavior
- JSON expresses data, not behavior
- Natural-language prompts are human-readable but not machine-enforceable
- Dashboard-based tools (LangSmith, Weights & Biases) are observable but not contractual
- Gherkin is the only format that all three constituencies — non-engineers, AI agents, and test runners — can read, write, and act on from the same file

---

## Positioning by audience

### Primary audience: Python developer / tech lead

**They feel:** "I need to bring my agent under CI control before it fails in production again."

**We say:** "Extend the pytest and Gherkin tools you already know to cover agent behavior. No new test runner, no new account, no API key. First behavioral contract in 10 minutes."

**Key message:** Closing the gap between TDD and agentic systems, using the tools you already know.

### Secondary audience: pytest-bdd community

**They feel:** "I know Gherkin and pytest-bdd, I'm starting to build agentic systems, I don't know how to test them."

**We say:** "If you already use pytest-bdd, you are 80% of the way there. pytest-agent-bdd adds the fixtures, step library, and adapter layer for agents."

**Key message:** A natural extension of your existing BDD practice.

### Tertiary audience (emerges over time): product managers and domain experts

**They feel:** "I want to understand what the agent is supposed to do, and I want to contribute to the specification."

**We say:** "The `.feature` file is written in plain language. You can read it, comment on it, and contribute scenario text without writing a line of Python."

**Key message:** Feature files your whole team can read and contribute to.

---

## Message hierarchy

| Priority | Message | Where it appears |
|---|---|---|
| 1 | Bring agentic systems under CI control with tools you already know | Headline, subheading, PyPI description |
| 2 | Closing the gap between TDD and agentic systems | Press release body, README lead |
| 3 | Writing the scenario is the first act of alignment | Press release body, documentation |
| 4 | Gherkin: the shared language of humans and agents | Press release differentiation section, conference talks |
| 5 | BDD is the most mature approach for DDD — now for agentic systems | Internal FAQ, technical blog posts |

---

## What not to say

- Do not lead with "industry standard" — it sounds like a manifesto before you have adoption
- Do not lead with "agent contracting" — too abstract for a developer evaluating a pip package
- Do not say "no API key required" as the headline — it is a reassurance, not a benefit
- Do not compare to LangSmith or DeepEval by name in public materials — it invites a feature comparison you do not need and positions you as a challenger rather than a category creator
- Do not use the word "enterprise" anywhere near V1 — it sets expectations the project cannot meet

---

## Competitive differentiation

| Tool | What it answers | What it does not answer |
|---|---|---|
| LangSmith | What happened? | Did the agent behave as specified? |
| DeepEval | How good was the response? | Did the agent follow the behavioral contract? |
| promptfoo | How does the response compare across variants? | Was the execution sequence correct? |
| pytest (bare) | Did the code run without errors? | Did the agent invoke the right tools in the right order? |
| pytest-bdd (bare) | Did the application behave as described in Gherkin? | Was this an agent, with tools, traces, and state? |
| **pytest-agent-bdd** | Did the agent behave as specified, including tools, order, arguments, and state? | Output quality metrics (use a judge for that) |

The plugin does not replace any of these tools. It answers a question none of them answer. That is the differentiation.

---

## The adoption story (to be told at launch)

The press release requires a real adopter quote. The quote should describe:

1. What they were doing before (hand-rolled scripts, bespoke assertions, ad hoc fixtures)
2. What they tried pytest-agent-bdd on (a real agent, in a real CI pipeline)
3. What it caught (a specific regression — a tool called in the wrong order, a safety check bypassed)
4. What changed in their workflow

The quote is not about features. It is about the moment they realized the behavioral contract caught something that would have reached production.

---

## Revision log

| Version | Date | What changed | Why |
|---|---|---|---|
| 1.0 | November 2026 | Initial positioning document | Derived from working-backwards session |
