# Scorecard template

Follow this format exactly. Keep the headings, their order and the table columns. Replace everything in `<angle brackets>`. Don't add sections.

## Pillar links

Use these in the Pillar summary table. One place to change them when the per-pillar pages go live.

| Pillar | Link text | URL |
|---|---|---|
| Design | Chapter 2: Design | https://devislabai.com |
| Control | Chapter 3: Control | https://devislabai.com |
| Recover | Chapter 4: Recover | https://devislabai.com |
| Prove | Chapter 5: Prove | https://devislabai.com |
| Operate | Chapter 6: Operate | https://devislabai.com |

## Format

```markdown
# Agent scorecard: <repo name>   Score: <yes>/<in scope>   Scope: <full | design | control | recover | prove | operate>

Agent: <one line: what it does, framework, model provider, its tools, and whether it writes>
Reviewed: <commit hash if a git repo, else "working tree">, <date>
<If any N/A: "(<n> N/A excluded from the total)">

## First fix

**<ID> <short name>:** <what is missing, one sentence> → <the concrete code change, one or two sentences>, in `<file>` (<function, if one exists>).

## Pillar summary

| Pillar | Yes | Partial | No | N/A | Read more |
|---|---|---|---|---|---|
| Design | <n> | <n> | <n> | <n> | [Chapter 2: Design](<url>) |
| Control | … | … | … | … | [Chapter 3: Control](<url>) |
| Recover | … | … | … | … | [Chapter 4: Recover](<url>) |
| Prove | … | … | … | … | [Chapter 5: Prove](<url>) |
| Operate | … | … | … | … | [Chapter 6: Operate](<url>) |

## Decisions

| ID | Decision | Verdict | Evidence (file:line) | Gap |
|---|---|---|---|---|
| D1 | Only the tools the job needs | <Yes / Partial / No / N/A> | `<file>:<line>` <three to eight words on what is there> | <what is missing, or "—"> |
| … | … | … | … | … |

## Not checked

- <anything that can't be verified by reading the code: whether evals actually run in CI, whether a dashboard exists outside the repo, runtime config, behaviour of an external service, framework defaults you couldn't confirm>
- <production gaps that don't change a verdict but a reader should know: no tamper-evident log, no sandbox, single model, and so on>
```

## Rules for filling it in

- **Scope line:** for a single pillar, only that pillar's row in the Pillar summary and only its five rows in Decisions.
- **Decision column:** use the short names below, so every scorecard reads the same.
- **Evidence column:** one or two `file:line` references, paths relative to the repo root. For No, write "—" or the place where only the prompt says it (for example `prompt.py:12 prompt only`).
- **Gap column:** for Yes, "—" or a gap that doesn't change the verdict (prefix it with "note:"). For Partial and No, what is missing. For a judgement you couldn't confirm, start with "unsure:".
- **First fix:** the first decision in scope that isn't a Yes (Partial or No; skip N/A), in book order D1 to O5. Never a prompt change. If every decision in scope is Yes, write "None: every decision in scope is a Yes. Weakest: <ID> <reason>."
- **Not checked:** at least one line. If the review was full and nothing was left unverified, write "Nothing outside the repo was needed."

## Short names

| ID | Short name |
|---|---|
| D1 | Only the tools the job needs |
| D2 | Policy facts in config, enforced in code |
| D3 | Required step order enforced in the loop |
| D4 | Model proposes, code decides |
| D5 | Expected behaviour written first |
| C1 | Kill switch before every call |
| C2 | Unrequested actions go to a person |
| C3 | High-impact actions wait for a yes |
| C4 | Only a person can say yes |
| C5 | The tool itself needs a real yes |
| R1 | Changes recorded where the model can't touch |
| R2 | Check the record, not the agent |
| R3 | One logged step to undo |
| R4 | Putting back faces the same checks |
| R5 | Undo rehearsed, nothing else changed |
| P1 | One trace per request |
| P2 | Every refusal recorded and counted |
| P3 | Final answer checked against what ran |
| P4 | Tests scored in code against prior answers |
| P5 | pass^k, not pass@k |
| O1 | A log no reset can erase |
| O2 | Every change traces to who and why |
| O3 | Daily counts by type |
| O4 | Plain rules flag what shouldn't exist |
| O5 | Alerts reach a person; tests rerun on change |
