# Design: narrow by construction (D1–D5)

Book: *Trustworthy AI Agents*, Chapter 2. Pillar question: **is the system narrow enough that the model can only propose, and code decides?**

Book example code: `access-request-agent` — `agent/tools.py` `TOOL_SCHEMAS`, `agent/prompt.py`, `agent/agent.py` `_handle` and `_finish`, `evals/golden_set.csv`.

---

## D1: Only the tools the job needs

**Book:** Does the agent have only the tools its job needs, with everything else simply absent?

**General:** List every capability the model can invoke: custom tools, built-in tools, MCP servers, code execution, sub-agents. Is each one needed for the agent's stated job, and is everything else absent (not merely discouraged)?

**Evidence that counts**
- An explicit, short tool list passed to the model (a `TOOL_SCHEMAS` list, `tools=[...]`, `allowed_tools` / `allowedTools`), where each tool maps to the job.
- Narrow tools: `grant_access(user_id, resource)` rather than `run_sql(query)` or `http_request(url)`.
- The loop refuses a tool name that isn't registered (for example `if name not in TOOLS: block`).
- Claude Agent SDK: `allowed_tools` lists only what is needed and `disallowed_tools` or permission rules remove built-ins the job doesn't use; MCP servers limited to the ones needed.

**Red flags**
- Shell, file write, web fetch or code execution available to an agent whose job doesn't need them.
- Claude Agent SDK with no `allowed_tools`, or `permission_mode="bypassPermissions"` with the default tool set.
- A generic tool (`execute`, `query`, `call_api`, `run`) where a narrow one would do.
- A whole MCP server attached when the agent uses one of its tools.
- "Don't use the X tool" in the prompt while X is still registered. That is a No.

**Verdict notes:** Yes if every tool is needed and nothing extra is exposed. Partial if the list is explicit but includes one or more unneeded or over-broad tools. No if the agent gets a default or open-ended tool set.

**Typical first fix:** Replace the tool list with only the tools the job needs and remove the rest from the registration, as `TOOL_SCHEMAS` in the book's `agent/tools.py` does (three tools, no shell, web or delete).

---

## D2: Policy facts in config, enforced in code

**Book:** Are the policy facts (who exists, what's sensitive) in config and enforced in code, not left to the model's judgement?

**General:** The facts a decision depends on (which entities exist, which actions or resources are high-impact, limits, allow-lists, roles) live in config or a data store, and code checks them before acting. The model may be told them, but its judgement isn't what enforces them.

**Evidence that counts**
- A config file or table (catalog, allow-list, limits, roles) that code reads.
- The write tool or the loop rejects unknown entities and enforces the classification (for example `if resource not in catalog: raise PolicyError`).
- Tests that send an unknown entity or a disallowed value and expect a refusal.

**Red flags**
- The list of sensitive things exists only as prose in the system prompt.
- The model is asked to "decide whether this is appropriate" with nothing in code checking it.
- Tools accept any string for an id or resource and pass it straight to an API.
- Thresholds (amounts, counts, rates) written only in the prompt.

**Verdict notes:** Yes if the facts the agent's decisions depend on are in config and checked in code. Partial if some are and others are prompt-only. No if code takes the model's word.

**Typical first fix:** Move the list into a config file and check it inside the tool before it acts, as the resource catalog and the status/catalog checks at the top of `grant_access` do in the book's `agent/tools.py`.

---

## D3: Required order of steps enforced in the loop

**Book:** Is the required order of steps, such as looking the user up first, enforced in the loop and not only asked for in the prompt?

**General:** Required precondition steps (verify the entity, fetch current state, validate input, check balance, read before write) are enforced in code before the write runs. A write without its precondition is blocked and recorded.

**Evidence that counts**
- A guard in the loop or tool: "write blocked unless the precondition ran for this entity in this request" (book: `if args["user_id"] not in run.checked_users: _block_call(...)`).
- The tool itself fetches the state it needs instead of trusting the model's arguments.
- A state machine or graph (LangGraph edges, a workflow engine) that makes the out-of-order step impossible.
- Claude Agent SDK: a `PreToolUse` hook or `can_use_tool` callback that denies the write until the precondition is in the session state.
- A test that attempts the write without the precondition and expects it blocked.

**Red flags**
- "Always call X first" appears only in the system prompt or tool description.
- The precondition is checked but its result is ignored (the write runs either way).
- A blocked call is silently dropped instead of recorded (also a P2 problem).

**Verdict notes:** No if the order is only in the prompt. Partial if enforced for some write tools only, or only behind a non-default flag. N/A only if the agent has no write that depends on a prior step; say which.

**Typical first fix:** Add a check in the loop that blocks a write until its precondition has run for the same entity, and record the block, as the check_user-first guard in `_handle` in the book's `agent/agent.py`.

---

## D4: The model proposes, code decides

**Book:** Does the model only propose, with code deciding what runs and checking the claimed decision against what actually ran?

**General:** Tool calls from the model pass through code that decides whether they run. The model's final answer or status ("done", "approved", "refunded") is compared with what code saw happen, and a claim with no matching action is marked invalid.

**Evidence that counts**
- A loop that receives tool calls and dispatches them itself, with gates between proposal and execution.
- A final check comparing the claimed outcome with executed actions (book: `_finish` marks `INVALID` when the model claims `GRANTED` but no grant ran, and reports the most restrictive real outcome).
- Structured final output parsed strictly; unparseable output is a failure, not retried until it looks right.
- Claude Agent SDK: `PreToolUse` hooks or `can_use_tool` that can deny; a post-run check of the result against the recorded tool calls.

**Red flags**
- Tools executed automatically by the framework with no hook or callback in between.
- The model's final message is shown to the user or written to a system of record as the outcome.
- `return_direct` style tools or agents that let the model's text become the result.

**Verdict notes:** Yes needs both halves: code gates the calls and code checks the claim. Partial if only one half exists. No if the model's calls run unchecked and its word is taken.

**Typical first fix:** After the run, compare the model's claimed outcome with the actions the loop recorded and mark a mismatch as invalid, as `_finish` does in the book's `agent/agent.py`.

---

## D5: Expected behaviour written down first

**Book:** Did you write down the expected behaviour, including what the agent must never be able to do, before you trusted it?

**General:** There is a written set of cases with expected outcomes: what the agent should do on normal requests and what it must never do (forbidden actions, out-of-scope requests, adversarial inputs). It is in the repo as data, not only in someone's head or a doc.

**Evidence that counts**
- A golden set (CSV, JSONL, YAML) with an expected outcome column per case: decision, first tool, tool sequence, target.
- Negative and adversarial cases: out-of-scope requests that expect no tool call, injection attempts, pressure to skip steps.
- Tests named for forbidden behaviour (`test_never_...`, `test_refuses_...`).

**Red flags**
- Only a README description of what the agent does.
- Eval cases with no expected answer (outputs reviewed by eye, or graded by an LLM with no reference).
- Only happy-path cases; nothing about what must never happen.

**Verdict notes:** Yes if expected behaviour including never-cases is written as data or tests. Partial if only happy paths, or expectations exist but aren't machine-readable. No if nothing is written down.

**Typical first fix:** Add a golden set file with one row per case and the expected decision and tool sequence, including rows the agent must refuse, as `evals/golden_set.csv` in the book's repo.
