# GitHub issue template — pytest-bdd contributor outreach

*One issue per person. Open each on `bernard357/pytest-agent-bdd`, not on the target's repository.*
*Change only the @mention and the personalised opening line. Everything else stays the same.*

---

## Title

```
Extending pytest-agent-bdd to agentic systems — feedback from a pytest-bdd contributor
```

---

## Body

```
Hi @[github-username],

[Personalised opening line — one sentence referencing their specific contribution or role.]

I've been building agentic systems in Python and kept running into the same gap:
when an agent changes — prompt rewritten, model swapped, tool renamed — there's
no standard way to catch behavioral regressions before production. Teams solve
this by hand, every time, with bespoke scripts.

I built pytest-agent-bdd to close that gap: Gherkin feature files as executable
behavioral contracts for agents, running in CI alongside existing pytest tests.
If you already use pytest-bdd, you're 80% of the way there.

pip install pytest-agent-bdd
https://github.com/bernard357/pytest-agent-bdd

I'm at the survey stage — not asking anyone to adopt anything today. A few
questions I'm genuinely trying to answer:

- Does this match a problem you've actually hit when testing agents?
- Is Gherkin the right interface for this, or is there a better format?
- What would stop you from adding this to your CI pipeline?

Honest reactions welcome, including "this doesn't solve anything I need."
I'm also looking for early contributors — framework adapters, step templates,
API feedback — if that's of interest.
```

---

## Personalised opening lines per contact

| Person | @mention | Opening line |
|---|---|---|
| Alessio Bogon | `@youtux` | I came across your contributions to pytest-bdd (you're the top contributor with 697 commits) and wanted to reach out directly. |
| Oleg Pidsadnyi | `@olegpidsadnyi` | As the original author of pytest-bdd, your perspective on this would mean more than almost anyone else's. |
| Kieran Ryan | `@kieran-ryan` | I noticed your recent contributions to pytest-bdd and thought you'd have an interesting perspective on this. |
| Pierre Sassoulas | `@Pierre-Sassoulas` | I've seen your work across pytest-bdd and pylint — you clearly care about developer tooling quality. |

---

## Rules

- Open **one issue per person** — never tag multiple people in the same issue.
- Use the label `feedback` or `community` if you have one; otherwise no label.
- Leave the issue **open** after sending — it becomes the conversation thread.
- Record the issue URL in the corresponding `conversations/wave-1/` file under **Reply**.
- If no reply within 10 days, try the backup channel noted in the conversation file.
- Close the issue only when the conversation is complete or the person explicitly declines.
