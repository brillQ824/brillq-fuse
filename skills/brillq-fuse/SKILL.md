---
name: brillq-fuse
description: Add budget limits and loop protection to an AI agent with the brillq-fuse library. Use when building or fixing an agent loop, when an agent repeats tool calls, runs too long or costs too much, or when asked to cap tokens, cost, time or steps of a run.
license: Apache-2.0
compatibility: Requires Python 3.10+ and the brillq-fuse package (pip install brillq-fuse).
---

# Protecting an agent loop with brillq-fuse

## Steps

1. Find the agent loop: the place where the model is called and where tools are executed.
2. Create one `Fuse` per run with limits that fit the task:
   ```python
   from brillq_fuse import Fuse, FuseTripped, Limits
   fuse = Fuse(Limits(max_total_tokens=200_000, max_steps=40, max_seconds=600))
   ```
   Add `max_cost` only together with a price table taken from the provider's current price list. Never invent prices. Without the table, `max_cost` is refused.
3. Before every model call run `fuse.before_llm()`; after it run `fuse.record_llm(response)`. Or decorate the function that makes the call with `@fuse.watch`, not both.
4. Around every tool call run `call = fuse.before_tool(name, args)` and `fuse.after_tool(call, result=result)` (or `error=exc`), or decorate tool functions with `@fuse.tool`. Give the arguments that the model wrote: a context object that differs each time would hide every repeat.
5. Catch `FuseTripped` at the top of the run. Stop the run, keep the partial result, and report `stop.trip.reason` and `stop.trip.message` to the user. `stop.ran` tells whether the call that raised it had run.
6. For sub-agents use `fuse.child("name", Limits(...))` so all of them share the parent budget.
7. Optionally add `fuse.budget_note()` to the system prompt each turn.

## Choosing limits

- Start from a recorded run: `brillq-fuse replay run.jsonl --max-steps 30` shows where the run would stop and what that could save. It is a replay, so report the figure as a potential saving, not as one made in production. If it says that lines were not read, look at them first: what is not read is missing in the figures.
- Every call that begins counts, also one that fails, times out or is cancelled. Leave room for retries in `max_steps` and `max_tool_calls`.
- If the agents of the run worked in parallel, the recording needs the time at which each call began and ended: a trace has both, in JSON Lines they are `"start"` and `"time"`.
- Two loop rules are on by default. `max_no_progress` (4) is the number of calls in a row that bring nothing the run has not seen: no other call and no other result. `max_error_streak` (5) is the number of calls in a row that fail, so there is room for four retries. Keep both unless a recorded run that went well trips.
- Name a tool that waits for something, such as a job, in `Limits(may_repeat=("get_job_status",))`, and set `max_seconds`. Do not raise `max_no_progress` for it.
- An agent that talks with people looks up the same record again although the run goes well. Give it `max_no_progress=8`, or a child fuse for each message.

## Checking the work

Write a test that feeds the fuse a fake run with a loop (the same tool call with the same result, five times) and confirm it raises `FuseTripped` with reason `no_progress`. Feed it a run that goes well too, and confirm that it does not trip.

## Measuring what it saves

Let the fuse watch first: `Fuse(limits, raise_on_trip=False)`. At the end of every run append `json.dumps(fuse.report())` to a file. `brillq-fuse savings reports.jsonl` adds up what the runs spent after their trips. This figure is measured, the one of a replay is potential: name them so, and never add them together.

## Show the result to a person

Save it as a page with a picture on top, one file that works offline, and give the person its path:

```bash
brillq-fuse replay run.jsonl --report run.html
```

A name ending in `.svg` saves the picture alone.
