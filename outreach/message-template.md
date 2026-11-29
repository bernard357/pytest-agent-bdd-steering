# Outreach message template

*Source: working-backwards.md press release, section 3*
*Personalise the opening line per contact. Keep it conversational — this is a survey, not a pitch.*

---

## Context to keep in mind when writing

This message is step one of a two-step process:

1. **Survey** — understand whether the problem is real and felt by real people, before asking anyone to adopt anything. The goal of this first contact is a conversation, not a download.
2. **Recruit** — if the person resonates with the problem, open the door to contributing: an adapter, a template, feedback on the API, or simply being an early tester.

The project is pre-alpha. Be transparent about that. What you're asking for is 10 minutes of their time and an honest opinion, not a production commitment.

---

## Human-written reference — Pydantic AI / personal network variant

This message was written by Bernard for Douwe Maan on Nov-29 and is the preferred
model for Pydantic AI contacts and personal network contacts going forward.
It is warmer, more specific about the problem, and reads like a real letter.
Use it as the base and adapt the opening paragraph per contact.

```
Subject: pytest-agent-bdd — surveying the agent testing gap, would value your read

Hi [first name],

[Opening paragraph — 2 sentences: (1) acknowledge their specific work genuinely,
(2) bridge to the shared problem.]

Today, I observe that many teams tackle with agentic behavior one defect at a time.
Ad hoc responses close gaps with custom code and urgent patches. More importantly,
it is difficult to test the sequence of actions, e.g., usage of a tool, or absence
of it, etc. Maybe we need better ways to contract with agents on their expected
behavior.

I'm surveying whether this is a widely felt problem before going further. To make
this more real, I started with a pre-alpha package called pytest-agent-bdd. Purpose
is to write Gherkin feature files for clarifying expected behavior, to implement
scenario steps in python and to integrate seamlessly in existing testing tools. If
you already use pytest-bdd, you're 80% of the way there.

pip install pytest-agent-bdd

https://github.com/bernard357/pytest-agent-bdd

Does this match a problem you've actually hit? I'd value your honest read, even if
this is a push back like "this doesn't solve anything I need." Else, let me know if
you think that Gherkin could help people deliver better agentic systems. Of course,
any guidance that you can provide is welcome.

Respectfully,

--Bernard
```

---

## Community variant (GitHub discussion / Discord)

```
Hi [name],

I've been building agentic systems in Python and kept running into the same gap:
when an agent changes — prompt rewritten, model swapped, tool renamed — there's
no standard way to catch behavioral regressions before production. Teams solve
this by hand, every time, with bespoke scripts.

I'm surveying whether this is a widely felt problem before going further.
I built a pre-alpha called pytest-agent-bdd — Gherkin feature files as executable
behavioral contracts for agents, running in CI alongside existing pytest tests.
If you already use pytest-bdd, you're 80% of the way there.

pip install pytest-agent-bdd
https://github.com/bernard357/pytest-agent-bdd

Does this match a problem you've actually hit? I'd value your honest read —
including "this doesn't solve anything I need." And if it resonates, I'm
actively looking for early contributors: adapters, templates, API feedback.
```

---

## Professional email variant (Strands / personal network)

```
Subject: pytest-agent-bdd — surveying the agent testing gap, would value your read

Hi [name],

I've been building agentic systems in Python — including work with AWS AgentCore —
and kept running into the same gap: when an agent changes, there's no standard
way to catch behavioral regressions before production. Every team rebuilds the
same ad hoc scaffold.

I'm at the validation stage of a pre-alpha called pytest-agent-bdd: Gherkin
feature files as executable behavioral contracts for agents, running in CI
alongside existing pytest tests. It works with any Python agent through a
one-method adapter, with LangGraph and Pydantic AI integrations already in place.

pip install pytest-agent-bdd
https://github.com/bernard357/pytest-agent-bdd

Before going further, I want to know whether this matches a problem people have
actually felt — not whether they'd adopt it today. Your honest read would be
invaluable, including if the answer is "not a real problem for me." And if it
resonates, I'm actively looking for early contributors and testers.
```

---

## GitHub Discussions post — collective broadcast (use after 3–5 individual replies)

Post this in `pytest-dev/pytest-bdd` Discussions under the **"Show and tell"** or **"Ideas"** category. Do not post this before you have real individual feedback to reference — it needs to read as a practitioner sharing findings, not a cold announcement.

```
Title: Extending pytest-bdd to agentic systems — pytest-agent-bdd, looking for feedback

Hi everyone,

I've been building on top of pytest-bdd to bring behavioral contracts to AI agents.
The idea: the same .feature files you write for conventional software can specify
how an agent must behave — which tools it calls, in what order, with what arguments —
and pytest enforces it in CI.

pip install pytest-agent-bdd
https://github.com/bernard357/pytest-agent-bdd

The project is pre-alpha (0.1.0.dev1). I've started talking to practitioners and
the early signal is that the gap between TDD practice and agentic systems is real —
but I want to hear from this community specifically, since you've already paid the
Gherkin adoption cost.

A few questions I'm genuinely trying to answer:
- Does this match a problem you've actually hit when testing agents?
- Is Gherkin the right interface for behavioral contracts between agents, or is
  there a better format?
- If you're building agents, would you add this to your CI pipeline?

Honest reactions welcome, including "this doesn't solve anything I need."
I'm also looking for early contributors — framework adapters, step templates,
API feedback. Happy to discuss here or over a quick call.
```

---

## Usage notes

- Lead with the problem, not the product name.
- Personalise the opening line: reference a project, article, or contribution you know they made.
- Be explicit that you're at the survey stage — it lowers the stakes and gets more honest answers.
- The recruiting door ("looking for early contributors") is a soft close: it gives engaged people a next step without pressuring uninterested ones.
- Never send to more than one person in the same thread.
- Record every reply verbatim in `conversations/YYYY-MM-DD-firstname-lastname.md`.
- Update status in `outreach/contact-list.ods` after every send and every reply.
