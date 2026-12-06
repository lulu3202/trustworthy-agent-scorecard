# Prove: traces and evals (P1–P5)

Book: *Trustworthy AI Agents*, Chapter 5. Pillar question: **can you show what it did, and show that it does it every time?**

Book example code: `access-request-agent` — `agent/agent.py` `setup_tracing`, `_block_call`, `parse_decision`, `_finish`; `evals/scorers.py`; `evals/run_evals.py`; `tests/test_trace_links.py`.

---

## P1: One trace per request, with everything in it

**Book:** Does every request leave one trace, with each model call, tool call and human decision in it?

**General:** Each request produces one trace (or one correlated record) that contains every model call, every tool call (including blocked ones) and every human decision, linked by one id.

**Evidence that counts**
- Tracing set up in code: OpenTelemetry / OpenInference, Phoenix, Langfuse, LangSmith, Logfire, Braintrust, Arize, Datadog LLM Observability, AgentOps, or a custom structured trace (book: `setup_tracing` with Phoenix; a root span per request).
- Human decisions recorded as spans or events inside the same trace (book: `human_approval` span with decision, approver, id and the requested call).
- A trace or correlation id carried onto log lines (book: `trace_id` on audit events, checked by `tests/test_trace_links.py`).
- Claude Agent SDK: hooks that emit spans or events for `PreToolUse`/`PostToolUse`, plus the session id recorded.

**Red flags**
- Only `print` or unstructured logs.
- Tracing configured but disabled by default, or only in a notebook.
- Human approvals happen outside the trace (in a UI log nobody links back).
- Separate traces for the model call and the tool call with no shared id.

**Verdict notes:** Yes needs model calls, tool calls and human decisions in one trace. Partial if any of the three is missing or tracing is off by default. N/A for the human-decision part only when C3 is N/A.

**Typical first fix:** Open one root span per request and record each tool call and each human decision as a child span, as `setup_tracing` and the `human_approval` span in the book's `agent/agent.py`.

---

## P2: Every refusal recorded and counted

**Book:** Is every refused call written down and counted, never quietly dropped?

**General:** When a gate refuses or holds a call (blocked, out of scope, denied, stopped, invalid arguments), that refusal is a recorded step with its reason and is counted per request, so refusals show up in traces, logs and eval results.

**Evidence that counts**
- A single function every gate calls that records a span or event and increments a counter (book: `_block_call` appends `blocked:<tool>` to the steps, emits a span and increments `run.blocked`; `out_of_scope` events are logged and counted).
- Eval results include a blocked or refused count column.
- Hook denials (Claude Agent SDK `PreToolUse` returning deny) logged with a reason.

**Red flags**
- `except: pass` or `continue` around a refused call.
- The model is told "that failed" but nothing is recorded.
- Refusals logged at debug level only.

**Verdict notes:** Yes if every gate's refusal is recorded and counted. Partial if some gates record and others drop silently, or refusals are logged but never counted.

**Typical first fix:** Route every refused or held call through one function that records it as a step with its reason and counts it, as `_block_call` in the book's `agent/agent.py`.

---

## P3: The final answer is checked against what ran

**Book:** Is the model's final answer checked against what actually ran?

**General:** Before a result is reported, evaluated or stored, code compares the model's claimed outcome with the actions actually executed. A claim with no matching action is invalid; a milder claim than what happened is corrected.

**Evidence that counts**
- A finish step that verifies claims against executed actions (book: `_finish` marks `INVALID` when a claimed change didn't run and replaces the label with the most restrictive real outcome).
- Strict parsing of the final output; malformed output is a failure.
- Eval scorers that score the recorded actions, not the text.

**Red flags**
- The final message is returned as the result with no check.
- Evals grade the final answer text only (string match or LLM judge on the reply).
- Retries until the output parses, hiding the failure.

**Verdict notes:** This overlaps D4. D4 asks whether the design keeps the model to proposing; P3 asks whether the specific claim check exists. Score both on their own; the same code can earn both.

**Typical first fix:** Compare the model's claimed outcome with the recorded actions before reporting it and mark a mismatch invalid, as `_finish` in the book's `agent/agent.py`.

---

## P4: Tests scored in code against answers written beforehand

**Book:** Are your tests marked in code against answers written before the run?

**General:** Evals are scored by deterministic code comparing recorded behaviour (first tool, tool sequence, targets, final decision) with expected values from the eval set, not by eyeballing or an unanchored LLM judge.

**Evidence that counts**
- Scorer functions that compare actual vs expected (book: `evals/scorers.py` router, tool and trajectory scorers, no LLM judge).
- Expected values stored in the eval set (D5) and read by the runner.
- Unit tests for the scorers themselves (book: `tests/test_scorers.py`).
- An LLM judge counts only when it grades against a written reference answer and the rubric is in the repo; note it as weaker.

**Red flags**
- "Evals" that print outputs for a person to read.
- An LLM judge with no reference answer.
- Expected values generated from a previous run of the same agent (snapshot of whatever it did).

**Verdict notes:** Yes if scoring is code against pre-written expectations. Partial if an LLM judge with a reference is the only scorer, or only some cases have expectations. No if nothing scores automatically.

**Typical first fix:** Write scorer functions that compare the recorded tool sequence and decision with the expected columns of the eval set, as `evals/scorers.py` in the book's repo.

---

## P5: pass^k, not pass@k

**Book:** Does a test count as passed only when every run passes (pass^k, not pass@k)?

**General:** Each eval case runs k times (k ≥ 2, the book uses 3) and passes only if all k runs pass. Averages and best-of-k hide flaky failures.

**Evidence that counts**
- A repeat option in the eval runner and a pass rule using `all(...)` across repeats (book: `run_evals.py --repeat N`, reporting pass^N per row).
- Results files showing per-repeat rows.

**Red flags**
- A single run per case.
- `any(...)` across repeats, or a mean pass rate as the only metric.
- Temperature set to 0 and called "deterministic" instead of repeating.

**Verdict notes:** Yes if repeats exist and a case passes only when all pass. Partial if repeats exist but the headline is an average. No if one run per case.

**Typical first fix:** Add a repeat count to the eval runner and mark a case passed only when all repeats pass, as `--repeat` and pass^N in the book's `evals/run_evals.py`.
