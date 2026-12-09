# Trustworthy Agent Scorecard

A Claude Code skill that reviews any AI agent repository against the 25 decisions in *Trustworthy AI Agents* by Devi Priya K, and tells you the one thing to fix first.

> Count a yes only when the answer lives in code or in a record you can show someone. A rule that exists only in the prompt is a no, however well it's written.

## What it does

`/agent-scorecard` reads your agent's code (tools, loop, prompt, config, logs, tests, evals) and answers 25 questions across five pillars:

| Pillar | Asks | Book chapter |
|---|---|---|
| Design | Is it narrow enough that the model only proposes and code decides? | 2 |
| Control | Can a person stop it, and does a person say yes to what matters? | 3 |
| Recover | Can you see what changed and put it back? | 4 |
| Prove | Can you show what it did, every time? | 5 |
| Operate | Will you notice when it drifts? | 6 |

Each decision gets **Yes**, **Partial**, **No** or **N/A**, with the `file:line` that proves it. The score is the count of Yes answers. The first fix is the first decision that isn't a Yes, in book order, described as a change in code, never in the prompt.

The review is read-only. It never edits, runs or installs anything in the repo it reviews.

## How to use it: four steps

### 1. Set up the skill

Copy the skill into your Claude Code skills folder:

```bash
git clone https://github.com/lulu3202/trustworthy-agent-scorecard.git
mkdir -p ~/.claude/skills
cp -r trustworthy-agent-scorecard/skills/agent-scorecard ~/.claude/skills/
```

Or, for one project only, copy it to `.claude/skills/agent-scorecard` in that project.

### 2. Run it and read the scorecard

Open Claude Code in the root of your agent's repo and run:

```
/agent-scorecard              # all 25 decisions
/agent-scorecard control      # one pillar: design, control, recover, prove or operate
/agent-scorecard prove ../my-agent   # one pillar, another folder
```

Read three parts of the result:

- **Score:** the number of Yes answers out of 25.
- **First fix:** the one change to make next, with the file to change.
- **Decisions:** each verdict, with the `file:line` that proves it.

Here is the start of a real result, from the [AI Cost Advisor example](examples/ai-cost-advisor.md):

```markdown
# Agent scorecard: ai-cost-advisor   Score: 4/25   Scope: full

## First fix

**D3 Required step order enforced in the loop:** Only the prompt stops the agent from pricing
its own guesses before the user has checked them. → Have the form post its values as structured
data and store them on the Agent. Then block calculate_cost and compare_models unless their
workload arguments match the stored values, and record the block, in advisor/agent.py (_run_tool).
```

### 3. Fix the gaps

Ask Claude Code to fix them, in code, with tests:

```
Fix the gaps in this scorecard. Put every fix in code, not the prompt, and add a test for each.
Skip anything that needs logins or real-model evals for now.
```

You can fix everything in one round, as in the example, or one gap at a time. One at a time makes it easier to see what each fix changed.

A rule that's only in the prompt still counts as a No.

### 4. Run it again

Start a fresh Claude Code session, so the review doesn't rely on what it saw earlier, and run `/agent-scorecard` again. Check that its `Reviewed:` line names your latest commit.

Fixed decisions should now be Yes, and the scorecard names the next first fix. Repeat steps 3 and 4 when you're ready.

In the example, one round of fixes took the score from **4/25 to 15/25**. The second run also found a bug in one of the fixes and made it the next first fix.

## Frameworks

The method works on any framework because it reads code. The pillar files include specific evidence patterns for:

- custom Python or TypeScript agent loops,
- the Claude Agent SDK (allowed tools, permission modes, `can_use_tool`, hooks).

LangGraph, the OpenAI Agents SDK, CrewAI and others are best effort: the scorecard marks a verdict "unsure" when it depends on a framework default it couldn't confirm. Pull requests that add evidence patterns for more frameworks are welcome; add them to the matching file in `skills/agent-scorecard/references/`.

## Repo layout

```
skills/agent-scorecard/
  SKILL.md                    # the review method
  references/
    design.md control.md recover.md prove.md operate.md   # 5 decisions each
    scorecard-template.md     # the output format
examples/                     # real scorecards, with a worked example
tests/expected/               # answer keys used to calibrate the skill
```

## How it was calibrated

Against the book's own agent, [access-request-agent](https://github.com/lulu3202/access-request-agent), whose containment map (the book's Appendix B) is the answer key in [`tests/expected/access-request-agent.md`](tests/expected/access-request-agent.md). Each review is run at least twice and must give the same verdicts both times: the book's pass^k rule, applied to the skill itself.

## The book

The 25 questions are adapted from *Trustworthy AI Agents* by Devi Priya K. Read the free ebook at [devislabai.com](https://devislabai.com).

## License

The checklist is adapted from *Trustworthy AI Agents* by Devi Priya K; this repo is MIT; the book is not. The ebook keeps its own terms: free to share in full, not to sell or edit. See [LICENSE](LICENSE).
