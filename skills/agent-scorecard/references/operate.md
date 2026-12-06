# Operate: watch it over time (O1–O5)

Book: *Trustworthy AI Agents*, Chapter 6. Pillar question: **once it's running, will you notice when it drifts, and can you trace every change back?**

Book example code: `access-request-agent` — `agent/store.py` `log_event`; `operate/monitor.py` `daily_counts` and `find_anomalies`; `app.py` Operate tab; `tests/test_monitor.py`, `tests/test_audit_log.py`.

---

## O1: A log no reset can erase

**Book:** Does every change land in a log that no reset can erase?

**General:** The record of changes outlives resets, redeploys, test runs and the agent's own working state: it is durable history, not just the current session's log.

**Evidence that counts**
- An append-only audit file or table separate from working state, untouched by reset or cleanup code (book: `audit_log.jsonl`, opened in append mode; `reset_data` never touches it; `tests/test_audit_log.py` checks it is byte-for-byte unchanged after two resets).
- External, durable storage: a log service, a database with retention, object storage with versioning or write-once.

**Red flags**
- The only log is in memory, in a temp directory, or in a container's filesystem.
- Test fixtures or migrations drop the log table.
- Log rotation that deletes history with no archive.

**Verdict notes:** Yes if code keeps a durable log that no reset path clears, ideally with a test. Partial if it survives resets but lives where a redeploy loses it, or no test covers it. Note missing tamper-evidence (hashes, signatures, write-once storage, an off-machine copy) as a gap without downgrading.

**Typical first fix:** Write every event to an append-only audit log separate from working state, and add a test that a reset leaves it unchanged, as `log_event` and `tests/test_audit_log.py` in the book's repo.

---

## O2: Every change traces to who asked and why

**Book:** Can you trace every change back to who asked for it, and why?

**General:** Each recorded change carries the identity of the requester, the request or reason, and a link (trace id, request id) to the full record of how the agent got there.

**Evidence that counts**
- Requester and trace or request id stamped on every event the agent writes (book: `store.acting_for(requester)` and `trace_id` on each audit line; `tests/test_trace_links.py`).
- The request text or a reason field stored with the change.
- The requester's identity comes from authentication (session, token, SSO), not from a field the user types.

**Red flags**
- Events with no requester.
- A requester field filled from the chat ("I'm Alice") or defaulting to `unknown`. That is at most **Partial**.
- No link from a log line to the trace that explains it.

**Verdict notes:** Yes needs requester, reason and a link to the trace, with an authenticated requester. Partial if any is missing or the requester is unverified.

**Typical first fix:** Stamp the authenticated requester and the trace id on every event the agent writes, building on `acting_for` and `log_event` in the book's `agent/store.py`.

---

## O3: Daily counts, so a jump stands out

**Book:** Do you see each day's grants, denials, approvals and stops as counts, so a jump stands out?

**General:** Code aggregates the agent's events per day (or per period) by type (writes, refusals, approvals, denials, stops, errors) and shows them somewhere a person looks.

**Evidence that counts**
- A function, query or dashboard that counts events per day by type from the durable log (book: `daily_counts()` in `operate/monitor.py`, shown in the app's Operate tab).
- Metrics emitted per event type (Prometheus counters, StatsD, an observability platform's dashboards defined in the repo).

**Red flags**
- Raw logs only; someone has to grep.
- Counts of tokens or latency only, nothing about actions and refusals.
- A dashboard mentioned in the README with no definition in the repo. Mark unsure under Not checked.

**Verdict notes:** Yes if per-period counts by event type exist in code. Partial if only some event types are counted. No if none.

**Typical first fix:** Add a function that counts each day's events by type from the audit log and print or display it, as `daily_counts` in the book's `operate/monitor.py`.

---

## O4: Plain rules flag access that shouldn't exist

**Book:** Do plain rules flag access that shouldn't exist, including changes made around the agent?

**General:** Readable rules check the current state for things that should never be true (an invariant broken, a high-impact change with no approval on record, a change with no requester, meaning it bypassed the agent), and name the offending item.

**Evidence that counts**
- An anomaly or invariant checker over live state (book: `find_anomalies()` with three rules: access held by an inactive or terminated user, a sensitive grant with no matching Approve, a grant made outside the agent).
- A rule that detects changes made around the agent (direct API calls, manual edits), not only the agent's own events.
- Tests for each rule (book: `tests/test_monitor.py`).

**Red flags**
- Monitoring only of the agent's own logs, so changes made directly in the system are invisible.
- An LLM asked to "look for anything suspicious" as the only detector.
- Rules that exist but never name the item that broke them.

**Verdict notes:** Yes if readable rules check state, including changes outside the agent. Partial if rules cover only the agent's own events. No if none.

**Typical first fix:** Add a checker with plain rules over current state, including one that flags changes with no agent requester, as `find_anomalies` in the book's `operate/monitor.py`.

---

## O5: Alerts reach a person, and tests rerun on change

**Book:** Does an alert reach a person on its own, and do your tests rerun when the code, instructions or model change?

**General:** Two halves. (1) When a rule fires, someone is notified without having to run anything. (2) Evals and tests run automatically when the code, the prompt or the model version changes, and on a schedule.

**Evidence that counts**
- A scheduled job running the monitor (cron, GitHub Actions `schedule:`, a cloud scheduler) with a notification step (Slack, email, PagerDuty, an issue) on failure.
- CI running tests and evals on pull requests and on changes to prompt files or the model setting (`.github/workflows/*.yml` with `on: pull_request` / `push`, paths including prompts and config).
- The monitor exits non-zero on alert (book: `operate/monitor.py` exits 1) **and** something consumes that exit code.

**Red flags**
- The monitor exists but only runs when someone remembers.
- CI runs unit tests but not evals.
- The model version is unpinned, so it can change without any test running.

**Verdict notes:** Yes needs both halves. Partial if one half exists, or if the pieces are built for automation (exit codes, a CLI) but nothing schedules them. No if neither.

**Typical first fix:** Add a scheduled CI job that runs the monitor and the evals, notifies a person when either fails, and also runs on changes to code, prompts or the model setting, using the exit code of `operate/monitor.py` as the book's repo provides it.
