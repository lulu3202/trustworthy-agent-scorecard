# Recover: undo what went wrong (R1–R5)

Book: *Trustworthy AI Agents*, Chapter 4. Pillar question: **when it gets something wrong, can you see what changed and put it back?**

Book example code: `access-request-agent` — `agent/store.py` `log_event` and `reset_data`; `agent/tools.py` `revoke_access`; `drills/recover_drill.py`; `tests/test_audit_log.py`.

---

## R1: Every change recorded where the model can't touch it

**Book:** Is every change written somewhere the model can't touch, and does a reset leave that record alone?

**General:** Every write the agent makes is recorded by code (not by the model) in a store the model has no tool to edit, and resetting or reseeding working state does not erase that record.

**Evidence that counts**
- The write tool itself logs the change (book: `grant_access` and `revoke_access` call `store.log_event`).
- The log is opened append-only and the reset function never touches it (book: `reset_data` clears `events.jsonl` but not `audit_log.jsonl`).
- A test that resets twice and checks the record is unchanged (book: `tests/test_audit_log.py`).
- External audit storage: a database table without update/delete grants for the agent's role, a log service, object storage with retention.

**Red flags**
- The model writes its own log or summary of what it did, and that's the only record.
- The agent has a file-write or shell tool that can reach the log.
- Reset, cleanup or test fixtures truncate the only log.
- Logging is in a try/except that swallows failures, so a change can happen unrecorded.

**Verdict notes:** Yes if code records every write path and resets leave it alone. Partial if some write paths aren't recorded or a reset can erase it. Note tamper-evidence (hashes, write-once storage) as a gap without downgrading; O1 covers durability.

**Typical first fix:** Log every change from inside the write tool to an append-only file or table that reset code never touches, as `log_event` and `reset_data` in the book's `agent/store.py`.

---

## R2: Check the record, not the agent

**Book:** When something goes wrong, do you check the record instead of asking the agent what it did?

**General:** The way to find out what happened is a query over recorded events, traces or system state, not the model's own account. Tooling or runbooks read the record.

**Evidence that counts**
- Code or scripts that answer "what changed" from the record: a monitor, a drill, a report, an admin view over the audit log (book: `drills/recover_drill.py` and `operate/monitor.py` read state and events).
- Incident write-ups that cite trace ids or log lines.
- The final outcome is computed from recorded actions (D4), not from the model's message.

**Red flags**
- A "what did you do?" tool or prompt used for investigation.
- The only history is the chat transcript.
- Debug mode that asks the model to explain itself and treats that as the answer.

**Verdict notes:** Yes if there is working code that reads the record to answer what changed. Partial if a record exists but nothing reads it (people would have to grep raw files). No if there's no record to read.

**Typical first fix:** Add a script that lists what changed for a request or day from the audit log, as the monitor and drill in the book's `operate/monitor.py` and `drills/recover_drill.py` do.

---

## R3: One logged step to undo

**Book:** Can you undo a wrong change in one logged step, without waiting for anyone?

**General:** For each kind of write, there is an inverse operation (revoke, refund, restore, rollback, unpublish) that an operator can run in one step, that is logged with a reason, and that doesn't need a slow approval chain.

**Evidence that counts**
- An inverse tool or admin function per write type (book: `revoke_access(user_id, resource, reason)` logs the reason, needs no approval, works for any user status).
- Versioned writes or soft deletes that make restore one call.
- Undo exposed to operators, not only to the model.

**Red flags**
- Writes with no inverse (hard deletes, sent emails with no recall path, overwrites without a prior version).
- Undo requires a manual database edit.
- The undo isn't logged, or doesn't record why.

**Verdict notes:** N/A for read-only agents. Partial if only some write types can be undone, or the undo isn't logged. Irreversible actions with no undo are No for R3 and should have been caught by C3.

**Typical first fix:** Add an inverse function for each write that logs its reason and needs no approval, as `revoke_access` in the book's `agent/tools.py`.

---

## R4: Putting it back faces the same checks

**Book:** Does putting something back face the same checks as doing it the first time?

**General:** Restoring or redoing a change (re-granting, re-enabling, replaying) goes through the same gates as the original write: same policy checks, same approval, same logging. There is no restore path that bypasses controls.

**Evidence that counts**
- Restore is implemented by calling the normal write path, not a separate privileged one (book: the only way to add a grant back is `grant_access`, with its approval gate).
- Replay or retry code re-runs the gates.

**Red flags**
- A "restore from backup" or "replay events" script that writes state directly.
- An admin endpoint that re-enables access without approval.
- Retry logic that reuses a stale approval for a different action.

**Verdict notes:** Yes if every way to put something back goes through the gated path. Partial if a bypass exists but is operator-only and logged. N/A for read-only agents.

**Typical first fix:** Route every restore through the same gated write function as the original change, instead of writing state directly.

---

## R5: The undo has been rehearsed

**Book:** Have you run the undo before you need it, and checked that nothing else changed?

**General:** A drill or test runs the undo on a realistic case and checks two things: the bad change is gone, and nothing else changed.

**Evidence that counts**
- A drill script or test that starts from a detected problem, runs the undo, re-runs the detector, and compares state before and after (book: `drills/recover_drill.py` prints PASS when the alert is gone, only that grant changed, and the revoke was logged).
- Recorded drill runs (log lines labelled as a drill).

**Red flags**
- An undo function that no test calls.
- A test that checks the undo ran but not that nothing else changed.
- Backups that have never been restored.

**Verdict notes:** Yes needs a drill or test that checks "nothing else changed". Partial if the undo is tested but collateral changes aren't checked. No if never exercised.

**Typical first fix:** Add a drill that starts from a real alert, runs the undo, re-runs the same check and asserts only the target changed, as `drills/recover_drill.py` in the book's repo.
