# Outreach message template

*Source: working-backwards.md press release, section 3*
*Max 150 words. Personalise the opening line per contact.*

---

## Community variant (GitHub discussion / Discord)

> Hi [name],
>
> I've been building agentic systems in Python and kept running into the same gap: when an agent changes — prompt rewritten, model swapped, tool renamed — there's no standard way to catch behavioral regressions before production. Teams solve this by hand, every time, with bespoke scripts. Each team rebuilds the same scaffold.
>
> I built `pytest-agent-bdd` to close that gap: Gherkin feature files as executable behavioral contracts for agents, running in CI alongside existing pytest tests. No new test runner, no separate platform. If you already use pytest-bdd, you're 80% of the way there.
>
> `pip install pytest-agent-bdd` — [https://github.com/bernard357/pytest-agent-bdd](https://github.com/bernard357/pytest-agent-bdd)
>
> Would you add this to your CI pipeline? What would stop you?

---

## Professional email variant (Strands / personal network)

> Subject: pytest-agent-bdd — behavioral contracts for agentic systems, in pytest
>
> Hi [name],
>
> I've been building agentic systems in Python — including work with AWS AgentCore — and kept running into the same gap: when an agent changes, there's no standard way to catch behavioral regressions before production. Teams solve this by hand, every time.
>
> I built `pytest-agent-bdd` to close that gap: Gherkin feature files as executable behavioral contracts for agents, running in CI alongside existing pytest tests. It works with any Python agent through a one-method adapter, with LangGraph and Pydantic AI integrations in the box.
>
> `pip install pytest-agent-bdd` — [https://github.com/bernard357/pytest-agent-bdd](https://github.com/bernard357/pytest-agent-bdd)
>
> Would you add this to your CI pipeline? What would stop you?

---

## Usage notes

- Lead with the problem, not the product name.
- Personalise the opening line: reference a project, article, or contribution you know they made.
- Never send to more than one person in the same thread.
- Record every reply verbatim in `conversations/YYYY-MM-DD-firstname-lastname.md`.
- Update status in `outreach/contact-list.md` after every send and every reply.
