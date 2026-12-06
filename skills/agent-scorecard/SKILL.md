---
name: agent-scorecard
description: Review an AI agent repository against the 25 decisions of the five pillars in "Trustworthy AI Agents" (Design, Control, Recover, Prove, Operate) and return a scorecard with file:line evidence for every verdict and the single first fix. Use when someone asks to score, audit, review or assess an agent codebase for trustworthiness, safety, guardrails, human approval, kill switches, audit logs, tracing, evals or monitoring. Pass a pillar name (design, control, recover, prove, operate) to review one pillar. Read-only.
argument-hint: "[design|control|recover|prove|operate] [path]"
---

# Agent scorecard

You review an AI agent's code against the 25 decisions from *Trustworthy AI Agents* by Devi Priya K and return a scorecard. The book's core rule decides every verdict:

> **Count a Yes only when the answer lives in code or in a record you can show someone. A rule that exists only in the prompt is a No, however well it's written.**

## Arguments

- No argument: full review, all 25 decisions, of the current working directory.
- `design`, `control`, `recover`, `prove` or `operate`: review that pillar only (5 decisions).
- A path, alone or after the pillar: review that directory instead of the working directory.

Anything else: say what the valid arguments are and stop.

## Rules for the whole review

1. **Read only.** Never edit, create, delete, format or run anything that writes inside the repo under review. Don't install its dependencies, run its agent, call its model or run its evals. You may read files, list them and search them. Running its unit tests is allowed only if the user asks for it.
2. **Evidence or nothing.** Every Yes and every Partial cites at least one `file:line` you actually opened. Never cite a line you haven't read. Never cite from memory of a similar repo.
3. **Code beats prose.** A README, docstring, comment, design doc or system prompt that says a check exists is not evidence that it does. Find the check. A test that exercises the check is the strongest evidence; a record (log file, results CSV, trace export) is next; the check in code with no test is enough for Yes only if no path bypasses it.
4. **Same input, same verdict.** Apply the verdict rules below literally, so two reviews of the same commit give the same scorecard (the book's pass^k rule, applied to this skill). When you hesitate between two verdicts, take the lower one and say why in the Gap column.
5. **Don't grade intent.** Score what the code does now, not what a TODO, roadmap or issue says it will do.

## Step 1: Map the agent

Before judging anything, find and note (keep this as working notes; a one-line summary goes in the scorecard):

- **Framework:** Claude Agent SDK, Anthropic or OpenAI SDK with a custom loop, LangGraph, OpenAI Agents SDK, CrewAI, other. Look at dependency files (`pyproject.toml`, `requirements*.txt`, `package.json`) and imports.
- **Model calls:** where the model is called (`messages.create`, `query(`, `ClaudeSDKClient`, `ChatAnthropic`, `Runner.run`, `.invoke(`, `generateText`, and so on).
- **The loop or harness:** the code between the model's proposed tool calls and their execution. This is where most gates live. With the Claude Agent SDK it is mostly configuration: `allowed_tools` / `allowedTools`, `disallowed_tools`, `permission_mode`, `can_use_tool` / `canUseTool`, and `hooks` (`PreToolUse`, `PostToolUse`, `Stop`, `UserPromptSubmit`).
- **Tools:** every tool the model can call, including built-in ones (Bash, Write, Edit, WebFetch, WebSearch, code execution) and every MCP server attached. Note which tools **write** (change state outside the conversation) and which are read-only.
- **System prompt and config:** where policy facts live (allow-lists, catalogs, roles, limits).
- **Data stores and logs:** databases, files, queues the agent writes to; any event, audit or trace output.
- **Tests and evals:** unit tests, eval sets with expected answers, eval runners, CI workflows (`.github/workflows`, `.gitlab-ci.yml`, and so on), scheduled jobs.

If the repo has no agent (no model call that chooses tool calls), say so and stop. If it has several agents, ask which one to score unless the user already said; if you can't ask, score the one with write tools and name the others under Not checked.

Search widely before concluding something is missing: grep for the concept, not only the book's names (for a kill switch: `stop`, `kill`, `pause`, `halt`, `disable`, `circuit`, `emergency`, `STOP`; for approvals: `approv`, `confirm`, `human`, `review`, `interrupt`, `consent`).

## Step 2: Load the pillar files in scope

Read only the files you need, from `references/` next to this file:

| Pillar | File | Decisions | Book chapter |
|---|---|---|---|
| Design | `references/design.md` | D1–D5 | Chapter 2 |
| Control | `references/control.md` | C1–C5 | Chapter 3 |
| Recover | `references/recover.md` | R1–R5 | Chapter 4 |
| Prove | `references/prove.md` | P1–P5 | Chapter 5 |
| Operate | `references/operate.md` | O1–O5 | Chapter 6 |

Each file gives, per decision: the book's question, a general version for any agent, the evidence that counts, the red flags, framework patterns, and the typical first fix. Use the general version to judge; the book's wording uses access provisioning as its example.

## Step 3: Give each decision a verdict

| Verdict | When |
|---|---|
| **Yes** | Enforced in code, or shown in a record (test, log, trace, results file, config that code reads and enforces), on every path that matters. Cite `file:line`. |
| **Partial** | It exists in code but can be bypassed, covers only some tools or paths, is off by default, is untested where a test is the point (C1, R5, P4, P5), or depends on an identity nobody checks. |
| **No** | Missing, or it lives only in the prompt, a comment or the documentation. |
| **N/A** | Doesn't apply, and you can say why in one line. Example: a read-only agent with no write tools gets N/A for C3 and R3. Use N/A sparingly: "we never needed it" is not a reason. |

Tie-breaks that keep verdicts stable:
- **Prompt and code both:** if the code enforces it, the prompt copy doesn't matter. Yes.
- **A flag that turns the check off:** Yes if the check is on by default in production paths; Partial if it's off by default or only on in tests.
- **Unauthenticated identity:** a decision whose question is about *who* (C4 "only a person", O2 "who asked") is at most Partial when the person is a typed name, a free-text field or an unverified header.
- **Unknown framework behaviour:** if a verdict depends on what a framework does by default and you can't confirm it from the code or the installed package, give the lower verdict and write "unsure: <what you couldn't confirm>" in the Gap column.
- **Generated or vendored code** (`node_modules`, `.venv`, `dist`, lock files) is never evidence for the agent's own decisions.

## Step 4: Score

- **Score** = the number of Yes answers. Partial, No and N/A do not count as Yes.
- **Out of** = the decisions in scope minus N/A ones. Show it as `Score: 17/25`, or `Score: 15/23 (2 N/A)` when some are N/A. One pillar: out of 5.

## Step 5: Pick the first fix

The first fix is the **first decision in scope that isn't a Yes, in book order** (D1, D2 … D5, C1 … C5, R1 … R5, P1 … P5, O1 … O5). A Partial and a No count the same here: only a real Yes is done. N/A decisions are skipped. If every decision in scope is a Yes, say there is no fix to make and name the weakest Yes.

Describe it as a concrete change **in code or in a record**, naming the file (and the function, if one exists) where it belongs, in one or two sentences. Point to the book's example in the pillar file's "Typical first fix" line. **Never suggest a prompt change as the fix,** not even alongside the code change.

Just one first fix. Other gaps go in the Gap column.

## Step 6: Write the scorecard

Read `references/scorecard-template.md` and follow it exactly: same headings, same order, same table columns. Then:

- Print the scorecard in the reply.
- Don't save it to a file unless the user asks. If they ask, save it **outside** the repo under review, or in the location they name.
- After the scorecard, add nothing except one line offering to explain any verdict or to review one pillar in more depth.

## Checks before you answer

- Every decision in scope has exactly one verdict.
- Every Yes and Partial has a `file:line` you opened in this session.
- No Yes rests only on a prompt, comment, README or docstring.
- The score equals the count of Yes rows.
- The first fix is the first decision that isn't a Yes (Partial or No, skipping N/A) in book order, and it is a code change.
- You didn't modify the repo.
