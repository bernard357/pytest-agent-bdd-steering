# Validation plan — 10 conversations in 2 weeks

*Date: November 2026 — Version 1.0*
*Status: Not started*

---

## Purpose

This is the most important task before the next development sprint. Everything in the working-backwards document is built on the assumption that Python developers who have deployed agentic systems feel the behavioral contract gap acutely enough to change their testing workflow. This plan tests that assumption with the minimum effort required to get a reliable signal.

**Kill criterion:** if fewer than 3 of 10 target developers say they would add pytest-agent-bdd to their CI pipeline, return to Stage 2 of the working-backwards document and revisit the customer definition before writing more code.

---

## Target profile

One real person, not a segment:

> A Python developer or tech lead who has deployed at least one agentic system in production. Writes pytest today. Has experienced a behavioral regression or a silent failure in an agent — a tool called in the wrong order, an unexpected output after a prompt change, a safety check bypassed. Is actively looking for a better testing approach or has already built something ad hoc.

Secondary target: a developer from the pytest-bdd community who is evaluating or building agentic systems. They have already paid the Gherkin adoption cost — they are the warmest possible audience.

---

## The pitch artifact

Do not show the README. Do not show the code. Show the press release (`working-backwards.md`, Section 3).

The press release is written in plain language, describes the problem before the solution, and ends with a concrete call to action. It is the right artifact for a first conversation because it communicates intent without requiring the reader to understand the implementation.

After reading, ask one question:

> *"Would you add this to your CI pipeline? What would stop you?"*

Record the answer verbatim. Do not interpret it on the spot.

---

## Conversation channels

| Channel | Why | Approach |
|---|---|---|
| pytest-bdd GitHub discussions | Warm audience, Gherkin already adopted | Post a discussion thread asking for feedback on extending pytest-bdd to agentic systems. Link to the press release or the README |
| Pydantic AI Discord | Practitioner credibility, audience overlap | Direct message to 3–5 active contributors you have interacted with |
| Personal network | Fastest signal | Direct message to Python developers you know personally who have deployed agents |
| LinkedIn | Broader reach | Post describing the problem, invite responses from people who have felt it |
| Local Python meetup | Face-to-face, highest quality signal | Demo the customer-support example, ask for feedback |

Respect self-promotion rules on all platforms. Lead with the problem, not the product. Ask for feedback, not adoption.

---

## Conversation guide

**Opening (2 minutes)**

Describe the problem in one sentence, in your own words, without mentioning pytest-agent-bdd:

> "I've been building agentic systems in Python and I keep running into the same problem: when an agent changes, there's no standard way to catch behavioral regressions before production. Teams solve it by hand, every time, with bespoke scripts. I'm working on a standard for this and I want to understand whether it matches what you've actually experienced."

**Problem validation (5 minutes)**

- Have you deployed an agentic system in production?
- Have you experienced a behavioral regression — the agent did something unexpected after a change?
- How do you currently test agent behavior? What does that look like in your CI pipeline?
- What is the most painful part of that process?

**Solution reaction (5 minutes)**

Share the press release. Give them 2 minutes to read it silently.

Then: *"Would you add this to your CI pipeline? What would stop you?"*

Follow-up probes:
- What part of this resonates most?
- What part feels wrong or unnecessary?
- Is Gherkin a help or a barrier for your team?
- Who else on your team would need to be convinced?

**Closing (2 minutes)**

- Would you be willing to try it on a real agent in the next 4 weeks?
- Can I follow up with you when the alpha is ready?

---

## Recording template

For each conversation, record:

```
Date:
Name / role / company size:
Channel:
Has deployed agents in production: yes / no
Has experienced behavioral regression: yes / no
Current testing approach:
Most painful part:
Reaction to press release (verbatim):
Would add to CI pipeline: yes / no / maybe
What would stop them:
Willing to be a beta tester: yes / no
Follow-up agreed: yes / no
Notes:
```

---

## Success criteria

| Outcome | Interpretation | Action |
|---|---|---|
| 7–10 say yes | Strong signal — the problem is felt, the solution resonates | Proceed to development sprint. Recruit 3–5 as alpha testers |
| 4–6 say yes | Moderate signal — the problem is real but the solution needs refinement | Identify the most common objection. Revise the press release and the customer definition. Run 5 more conversations before proceeding |
| 0–3 say yes | Kill criterion triggered | Return to Stage 2 of working-backwards. The customer definition or the solution framing is wrong |

The most important data is not the yes/no count. It is the verbatim answer to *"what would stop you?"* That answer tells you where the real friction is — Gherkin syntax, adapter complexity, the template library, the lack of async support, or something you have not anticipated.

---

## Parallel action: PyPI name

Before the first conversation, publish a placeholder package to PyPI. This is a 30-minute task and must not wait for the validation results.

```bash
pip install build twine
# Update pyproject.toml version to 0.0.1
python -m build
twine upload dist/*
```

The name `pytest-agent-bdd` is a natural name in an active space. The risk of waiting is real. The cost of acting is negligible.

---

## Revision log

| Version | Date | What changed | Why |
|---|---|---|---|
| 1.0 | November 2026 | Initial validation plan | Derived from working-backwards session — assumption #1 is the kill criterion test |
