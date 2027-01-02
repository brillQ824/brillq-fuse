# Changelog

## 0.1.0 (2 January 2027)

First public release.

- Budgets for input, output and total tokens, cost, time, model calls, tool calls, calls per tool and input tokens per call. Limits, prices and reports are checked when they are given.
- Loop rules: calls in a row that bring nothing new, in whatever order, and error streaks. A tool that waits for something can be named and is left alone.
- A call is known by its arguments as they were before the tool ran: `before_tool` gives a ticket that `after_tool` takes.
- Every call that begins counts, however it ends: with a result, an error, a timeout or a cancelled task, in plain and async functions, generators and threads. One model call is one step, however many watched functions it passes through. What is under way when the fuse trips still gives its result to the program.
- Usage reading for OpenAI Chat Completions and Responses, Anthropic, Gemini and Amazon Bedrock.
- Price tables with glob patterns and cached input and cache write prices.
- Child fuses with a shared parent budget, warnings, a mode that only watches, budget note for prompts, report.
- `brillq-fuse replay` for JSON Lines event logs and OTLP JSON traces, also of agents that work in parallel: calls under way at the stop count as spent, and what had not begun is shown as a potential saving. What a recording holds besides the calls is counted and named.
- Savings in production: a fuse that only watches measures what is spent after the trip, a fuse that stops the run counts the calls it refuses. `brillq-fuse savings` and `sum_reports` add up the reports of many runs and keep the two kinds apart.
- Measured on recorded runs of tau-bench, tau2-bench and AgentDojo, and on loops that people marked, next to `DetectLoops` and `UsageLimits` of Pydantic AI (`validation/`).
- Agent Skill in `skills/brillq-fuse`.
- `brillq-fuse demo`: a tour on built-in sample data that needs no setup, and an overview when the command is run without arguments.
- Coloured output on terminals (switched off by `NO_COLOR`), one-line messages instead of tracebacks for wrong input, and `python -m brillq_fuse` as a second way to start the tool.
- Visual reports: `brillq-fuse replay run.jsonl --report run.html` saves the result as an animated picture (`.svg`) or a self-contained page (`.html`), in light and dark.
