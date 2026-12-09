# Worked example: AI Cost Advisor

[AI Cost Advisor](https://github.com/lulu3202/ai-cost-advisor) is a chat agent that recommends the cheapest AI model for a workload and manages customer quotes. It uses a hand-written loop on the OpenAI Responses API, with seven tools that write estimates and quotes to SQLite.

**Result: 4/25 before, 15/25 after one round of fixes.** Each scorecard was run in a fresh Claude Code session.

| Pillar | Before | After |
|---|---|---|
| Design | 2 | 3 |
| Control | 1 | 3 |
| Recover | 1 | 4 |
| Prove | 0 | 2 |
| Operate | 0 | 3 |
| **Score** | **4/25** | **15/25** |

The numbers are Yes answers out of 5 per pillar.

## Before: 4/25

Reviewed at tag [`before`](https://github.com/lulu3202/ai-cost-advisor/tree/before). The agent already had a Confirm button, input checks and 47 passing tests. It still scored 4, because most of its rules lived only in the prompt.

**First fix, D3:** "Never price a guess" was only in the prompt, so nothing in the code stopped the agent pricing values the user hadn't checked.

## The fixes

Two commits, made with Claude Code:

1. [**D3 first fix**](https://github.com/lulu3202/ai-cost-advisor/commit/ce986d6edd902246dc1d080310e4600781b5f83e): the loop refuses to price anything until the user has submitted the form, and the values must match it.
2. [**Quick fixes for the other pillars**](https://github.com/lulu3202/ai-cost-advisor/commit/ee567dd4c7e534816afe7435b81a096da5ec4fe4): a stop switch checked before every tool call, approvals checked inside the publish and withdraw tools, an append-only audit log with one trace per request, every refusal recorded and counted, an operator report with warning rules, and tests that run on every change.

Slow fixes were left out: tests that run the real model several times, logins, and checking that the user asked before a quote is saved.

## After: 15/25

Reviewed at commit [`ee567dd`](https://github.com/lulu3202/ai-cost-advisor/tree/ee567dd4c7e534816afe7435b81a096da5ec4fe4).

**Next first fix, D4:** the scorecard found a bug in one of the fixes. The check on the agent's replies remembered every action for the whole chat. Once any quote was published, the agent could say a different quote was published and the check would let it through.

## Still open

| Decisions | Why they aren't a Yes |
|---|---|
| D4, P3 | The reply check has the bug above |
| D5, P4, P5 | No tests run the real model or repeat each case |
| C2 | Saving a quote isn't checked against what the user asked |
| C4, O2 | No login, so nobody's identity is checked |
| R3 | A wrong draft can't be discarded |
| O5 | Nothing runs the operator report on a schedule |
