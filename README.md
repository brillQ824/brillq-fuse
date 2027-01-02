<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/result-dark.svg">
    <img src="docs/result-light.svg" alt="A replay of a recorded run that loops: a stop at event 12 of 82 would save 95% of the cost" width="100%">
  </picture>
</p>

<h1 align="center">brillQ Fuse</h1>

<p align="center"><b>A circuit breaker for AI agents that loop or overspend.</b></p>

<p align="center">
  <a href="https://pypi.org/project/brillq-fuse/"><img alt="Version on PyPI" src="https://img.shields.io/pypi/v/brillq-fuse?style=flat-square&label=PyPI&labelColor=2A2F35&color=C9971C&logo=pypi&logoColor=white"></a>
  <a href="https://github.com/brillQ-today/brillq-fuse/actions/workflows/ci.yml"><img alt="Status of the tests on Linux, macOS and Windows" src="https://img.shields.io/github/actions/workflow/status/brillQ-today/brillq-fuse/ci.yml?branch=main&style=flat-square&labelColor=2A2F35&logo=github&logoColor=white&label=tests%20on%20Linux%20%C2%B7%20macOS%20%C2%B7%20Windows"></a>
  <a href="https://github.com/brillQ-today/brillq-fuse/tree/coverage"><img alt="Share of the code that the tests run" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2FbrillQ-today%2Fbrillq-fuse%2Fcoverage%2Fbadge.json&style=flat-square&labelColor=2A2F35"></a>
  <a href="validation/README.md"><img alt="Status of the measurement on data made by others" src="https://img.shields.io/github/actions/workflow/status/brillQ-today/brillq-fuse/validation.yml?branch=main&style=flat-square&labelColor=2A2F35&logo=github&logoColor=white&label=measured%20on%20data%20of%20others"></a>
  <br>
  <img alt="Python 3.10 or newer" src="https://img.shields.io/badge/python-3.10%2B-C9971C?style=flat-square&labelColor=2A2F35&logo=python&logoColor=white">
  <img alt="No dependencies" src="https://img.shields.io/badge/dependencies-none-C9971C?style=flat-square&labelColor=2A2F35">
  <img alt="stops: loops · budgets · error streaks" src="https://img.shields.io/badge/stops-loops%20%C2%B7%20budgets%20%C2%B7%20error%20streaks-C9971C?style=flat-square&labelColor=2A2F35">
  <a href="LICENSE"><img alt="Licence: Apache 2.0" src="https://img.shields.io/badge/licence-Apache%202.0-C9971C?style=flat-square&labelColor=2A2F35"></a>
</p>

<p align="center">
  <a href="https://brillq.today"><b>brillq.today</b></a> ·
  <a href="#-quick-start">Quick start</a> ·
  <a href="#-every-result-is-a-picture">Pictures and reports</a> ·
  <a href="#-side-by-side">Side by side</a> ·
  <a href="#-measured-on-data-made-by-others">Measured</a> ·
  <a href="#-usage">Usage</a> ·
  <a href="#-potential-and-real-savings">Savings</a> ·
  <a href="#-the-brillq-family">The brillQ family</a>
</p>

<table>
  <tr>
    <td width="50%" valign="top"><b>🔌 Trips before the money is gone</b><br>Limits for tokens, cost, time, steps and tool calls, checked before the next call is made.</td>
    <td width="50%" valign="top"><b>🔁 Sees loops, not only totals</b><br>Calls that bring nothing new, in whatever order, and tools that keep failing. A call that still brings something may go on.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><b>👥 One budget for a whole team</b><br>Every sub-agent has its own limits, and all of them draw on one shared budget.</td>
    <td width="50%" valign="top"><b>⏪ Says what it is worth</b><br>Replay a recorded log or an OTLP trace and see what could have been saved. Or let it watch in production and measure what is spent after the trip.</td>
  </tr>
</table>

## 🚀 Quick start

```bash
pip install brillq-fuse
brillq-fuse demo
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/demo-dark.svg">
    <img src="docs/demo-light.svg" alt="brillq-fuse demo: the command is typed, then its real output appears" width="100%">
  </picture>
</p>

The demo runs in about a second on built-in sample data, with no API key, no network and no configuration, and the animation shows its real output. The run is a recorded example with example prices; the saving is a potential one, computed by replaying it. If the command is not found, `python -m brillq_fuse demo` does the same.

## 🎨 Every result is a picture

`--report FILE` saves the result as a page you can send to anyone: the animated picture first, then the details in tables. It is one file that works offline, runs no scripts, loads nothing and follows the light or dark setting of the reader. A name ending in `.svg` saves the picture alone, ready for a README or a pull request.

```bash
brillq-fuse replay run.jsonl --max-cost 0.75 --prices prices.json --report run.html
brillq-fuse savings reports.jsonl --report savings.html
brillq-fuse demo --report demo.html
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/more-dark.svg">
    <img src="docs/more-light.svg" alt="A replay of a second run: four researchers at the same time, stopped by a cost limit. Three calls are under way at the stop and count as spent; what had not begun, 56% of the cost, could be saved." width="100%">
  </picture>
</p>

<p align="center"><sub>A second run: four researchers work at the same time until a cost limit stops them. Three calls are under way at the stop and count as spent, so only what had not begun could be saved. Both pictures on this page are drawn by the tool from a real result.</sub></p>

## 🆚 Side by side

| | A step limit | A spending cap on the API key | brillQ Fuse |
|---|:---:|:---:|:---:|
| Stops a run that goes on forever | ✅ | ✅ | ✅ |
| Limit for one run, not for the whole account | ✅ | — | ✅ |
| Counts tokens and cost | — | ✅ | ✅ |
| Notices calls that bring nothing new | — | — | ✅ |
| Notices tools that fail again and again | — | — | ✅ |
| Shared budget for sub-agents | — | — | ✅ |
| Tells the model what is left | — | — | ✅ |
| Shows what a limit could have saved on past runs | — | — | ✅ |
| Measures in production what is spent after the trip | — | — | ✅ |

## 📏 Measured on data made by others

<p align="center">
  <picture>
    <source media="(max-width: 700px) and (prefers-color-scheme: dark)" srcset="docs/measured-phone-dark.svg">
    <source media="(max-width: 700px)" srcset="docs/measured-phone-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="docs/measured-dark.svg">
    <img src="docs/measured-light.svg" alt="26 of 100 tokens of failed runs come after its stop. A replay of recorded runs: a potential saving. Tokens of failed runs after the stop (1,040 runs of customer service agents, more is better): brillQ Fuse, default limits 25.8%, DetectLoops of Pydantic AI 31.5%, three equal calls in a row 8.5%. Failed runs stopped (1,885 runs from three collections, more is better): brillQ Fuse, default limits 6.5%, DetectLoops of Pydantic AI 10.5%, three equal calls in a row 3.7%. Successful runs stopped by mistake (2,577 runs from the same collections, fewer is better): brillQ Fuse, default limits 1.4%, DetectLoops of Pydantic AI 4.1%, three equal calls in a row 1.6%. Missed: runs that fail without going in circles, and the same question in other words." width="100%">
  </picture>
</p>

[tau-bench](https://github.com/sierra-research/tau-bench), [tau2-bench](https://github.com/sierra-research/tau2-bench) and [AgentDojo](https://github.com/ethz-spylab/agentdojo) hold 8,551 recorded runs of real models that use tools, and say for every run whether it did its task. brillQ Fuse replayed them with its default limits. The limits were chosen on one half of the tasks. The figures are from the other half, 4,462 runs.

- **Runs that go in circles are few, and expensive.** Of the failed runs 6.5% are stopped. In tau2-bench, where the tokens were recorded, 25.8% of all tokens of failed runs come after the stop; with a rule that waits for three equal calls in a row it is 8.5%. This is a potential saving: the runs were recorded without a fuse, and what a program does after a stop, such as another attempt, has a cost of its own.
- **A repeat is not always a mistake.** Of the successful runs 1.4% are stopped too: the agent had repeated itself and would still have found its way. An agent that talks with people looks up the same record again and needs a [higher limit](#what-counts-as-progress).
- **[DetectLoops](https://pypi.org/project/pydantic-ai-harness/) of Pydantic AI is stricter.** With its default limits, and set to stop the run, it ends 10.5% of the failed runs and 4.1% of the successful ones. Fuse does about the same with `max_no_progress=2`.
- **What it misses** is every failed run that never repeats itself, and that is most of them. A fuse limits waste, it does not find wrong answers. More in [validation/README.md](validation/README.md).

brillQ ran the measurement; the data and the labels are the work of others. [GitHub repeats it](https://github.com/brillQ-today/brillq-fuse/actions/workflows/validation.yml) after every change of the code, and so can you: `python validation/run.py --check`. If you try the library on data of your own, [tell us what came out](https://github.com/brillQ-today/brillq-fuse/issues/new?template=2-measurement.yml), good or bad.

## 💡 In plain words

Agents fail expensively. A model asks for the same search again and again, two tools call each other in a circle, a job keeps answering "pending", a flaky API fails twenty times in a row, or the conversation grows until every call costs more than the last. A limit on steps alone lets a run like that burn a large budget before anyone notices.

brillQ Fuse is a circuit breaker for agent runs. It watches every model call and tool call and stops the run as soon as a rule is broken: a budget for tokens, cost, time or steps, several calls in a row that bring nothing new, or a streak of errors. Checks run before the expensive call where possible, so the wasted call is never made, and sub-agents can share one budget.

Use it in every agent that runs unattended. A recorded run can be replayed to see where the fuse would have stopped it and how much that could have saved.

## ✨ What it does

The rules:

| Rule | Trips when |
|---|---|
| token budgets | input, output or total tokens exceed the limit |
| cost budget | the cost from your price table exceeds the limit |
| time budget | the run takes longer than the limit |
| steps | the next model call would exceed the number of allowed calls |
| tool calls | the next tool call would exceed the total or the limit for that tool |
| context size | one call sends more input tokens than allowed |
| no progress | several calls in a row bring nothing that the run has not seen (`max_no_progress`, 4) |
| error streak | several calls in a row fail (`max_error_streak`, 5) |

Budgets are checked **before** a call where possible, so the expensive call is not made. A budget of 0 lets no call of its kind begin, `None` means no limit. The two loop rules are on by default and decide when a call ends, because its result counts. A child fuse gives each sub-agent its own limits while all of them count toward one shared budget.

### What counts as a call

**Every call that begins counts, however it ends**: with an answer, an error, a timeout or a cancelled task, or never.

- **A model call** is one step. Its tokens and its cost are added when its answer comes. Without an answer the report lists it under `unmetered_calls`.
- **A tool call** counts in total and for its tool. If it times out or is cancelled, it has failed and counts toward the error streak too. Calls that fail at the same time are one failure there.
- **A call that the fuse refuses** has not begun. It is counted apart, in `refused_calls`.

### What a program gets when the fuse trips

| A call that | gets |
|---|---|
| has not begun | `FuseTripped`, and `stop.ran` is false: it did not run |
| trips the fuse with its own end, such as the fifth call with the same result | `FuseTripped` in place of its result, and `stop.ran` is true: it did run |
| is under way when another call trips the fuse | its result or its own error, as without a fuse. It counts as spent, and the next call is refused |
| is cancelled | `CancelledError`, as without a fuse |

After the trip no call begins, not even inside a function that began before it. Such a function did run in part, so `stop.ran` is true for it.

### What counts as progress

A call makes progress when it brings something that the run has not seen: a call that was not made before, or another result of the same call. The run is stuck when `max_no_progress` calls in a row bring nothing of that kind and one of them has come for the third time. A second look at anything is allowed, unless you set `max_no_progress=1`.

| With the default limits | |
|---|---|
| one call with the same result, `A A A …` | stops at the 5th call |
| calls that take turns, `A B A B …` or `A B C A B C …`, also of several agents that share a fuse | stops in the third round |
| nothing but a number, a time or a random id in the arguments changes, and the result stays the same | stops at the 21st call |
| polling a job that moves on, reading a file after an edit, tests after each change, `next_page()` | goes on, within the budgets |

- **Writing tools.** A confirmation says only that the call was made. The same write with the same arguments and the same confirmation is no progress. A write with other arguments is, also if they differ in nothing but a number. [What a confirmation is](#what-is-a-confirmation) stands below.
- **Retries.** A call that fails is no repeat, it counts toward `max_error_streak`. The fuse trips at the fifth failure in a row, so there is room for four retries, and every success starts the count again.
- **Waiting.** Fuse does not guess from names which tool waits. Name it, and only time and the budgets on calls hold it: `Limits(may_repeat=("get_job_status",), max_seconds=900)`. Neither its repeats nor its failures count then, and its success does not end a row of failures of other tools. The same goes for a tool whose repeats are meant, such as one that presses a key.
- **Talking with people.** An agent that looks up the same record after every message needs a higher limit, such as `max_no_progress=8`, or a child fuse for each message.

`None` switches a rule off. The [tests](tests/runs.py) hold 27 legitimate runs of 55 calls that all pass, two of them with a waiting tool that is named, and 65 loops with the call at which each one stops. They are our own work.

#### What is a confirmation

| A result that is | for example |
|---|---|
| nothing | `None`, `""`, `"null"` |
| `True`, or a whole number from 1 to 299: a count, or a status such as 204 | `True`, `3`, `"204"` |
| a text of less than 100 characters with a word such as ok, done, success, created, updated, deleted, saved or sent, and without the number 0 or a word such as no, not, already or failed | `"Email sent."`, `"Query OK, 1 row affected"` |
| an object, also as JSON text, with nothing but such values, and nothing in a field for errors | `{"status": "ok"}`, `{"rows_affected": 1, "errors": []}` |

Everything else is an answer, also `[]`, `{}`, `0` and `"0 rows updated"`. If 20 calls in a row differ only in numbers and bring the same answer, they look like a loop. With the same confirmation they do not.

## 📦 Install

```bash
pip install brillq-fuse
```

Python 3.10 or newer, no dependencies.

Run `brillq-fuse` without arguments for an overview and `brillq-fuse --help` for every option. Output is coloured on a terminal (set `NO_COLOR=1` to switch that off). Wrong input gets a one-line message and exit code 2, not a traceback.

## 📖 Usage

```python
from brillq_fuse import Fuse, FuseTripped, Limits

fuse = Fuse(
    Limits(max_total_tokens=200_000, max_cost=2.00, max_seconds=600, max_steps=40),
    prices={"gpt-5*": (1.25, 10.00, 0.125)},  # example: input, output, cached input per 1M tokens
)

@fuse.tool
def search(query: str) -> str:
    ...

try:
    while not done:
        fuse.before_llm()
        response = client.responses.create(model="gpt-5", input=messages)
        fuse.record_llm(response)               # usage is read from the response
        ...                                     # run the tools the model asked for
except FuseTripped as stop:
    print(stop.trip.reason, stop.trip.message)  # for example "no_progress", "cost"
```

Usage is read from OpenAI (Chat Completions and Responses), Anthropic, Gemini and Amazon Bedrock responses, as SDK objects or plain dicts, and normalized so that input tokens include cached tokens and output tokens include reasoning tokens. Prices are never built in, because they change: put the numbers from your provider's price list in the table, with glob patterns for model families. `max_cost` needs that table. A model without a price, or a response without usage, cannot count toward a budget: the fuse warns about it once and lists it in the report.

### Tools in any framework

```python
call = fuse.before_tool("send_email", {"to": "a@example.com"})   # may raise FuseTripped
result = send_email(...)
fuse.after_tool(call, result=result)                              # or error=exception
```

Call these two from the tool hooks of your agent framework, or decorate tool functions, plain, async or generators, with `@fuse.tool`. `@fuse.watch` does the same for a function that calls the model. Use the hooks or the decorator for a call, not both. If you use the hooks, give every end to `after_tool`, also an error.

A fuse can be used from several threads and asyncio tasks: calls made at the same time cannot pass a limit together. If watched functions call each other, such as one with retries around the one that asks the provider, each model call is still one step.

`call` is a `Ticket`. It stands for the arguments as they were at the beginning, whatever the tool does to them. If your framework has no place to keep it, give the name and the arguments again: `fuse.after_tool("send_email", args, result)`. `signature(name, args)` is what two equal calls have in common.

### Shared budget for a team of agents

```python
team = Fuse(Limits(max_cost=5.00), prices={"gpt-5*": (1.25, 10.00, 0.125)})  # example prices
researcher = team.child("researcher", Limits(max_steps=30))
writer = team.child("writer", Limits(max_total_tokens=150_000))
```

Each fuse looks for loops in the calls that are made on it. What a sub-agent finds is progress for the team too; what it repeats is a matter for its own fuse.

### Tell the model its budget

```python
system_prompt += "\n" + fuse.budget_note()
# Remaining budget for this task: 151,360 tokens, 1.91 in cost, 412 seconds, 24 model calls. Plan to finish within it.
```

### Watch without stopping

`Fuse(..., raise_on_trip=False, on_trip=callback)` records the trip and lets the run go on. `on_warn` is called once per budget when 80% (`warn_at`) is used. `fuse.report()` returns usage per model and per tool, cost, elapsed time and the trip. `after_trip` is what calls have spent that began after it, and `refused_calls` how many calls a fuse that stops has turned away.

## ⏪ Replay a past run

How much could the limits have saved? Replay a recorded run:

```bash
brillq-fuse replay run.jsonl --max-cost 1.5 --prices prices.json
brillq-fuse replay trace.json --max-error-streak 3 --json   # OTLP JSON trace
```

For the run in [`examples/looping-run.jsonl`](examples/looping-run.jsonl) and the prices in [`examples/prices.json`](examples/prices.json) the first command prints:

```text
A replay of 18 events. The fuse would stop the run at event 10: 4 calls in a row brought nothing new: search.
Spent with the fuse: 5 model calls, 5 tool calls, 5,500 tokens, cost 0.0070.
Potential saving: 4 model calls, 4 tool calls, 4,400 tokens, cost 0.0056.
```

Input is either JSON Lines (`{"type": "llm", "model": ..., "usage": {...}}` and `{"type": "tool", "name": ..., "args": ..., "result": ..., "error": ...}`) or an OpenTelemetry trace exported as OTLP JSON with the GenAI semantic conventions. Calls without a result in the recording are compared by their arguments alone, and a call without `"args"` repeats no other. `--may-repeat TOOL` names a tool that waits.

**What is not read.** A line, or a GenAI span of a trace, that is neither a model call nor a tool call is left out. The result says how many there are and of which type, with `--json` under `not_read`. A file of which more lines are left out than read is refused. In Python, `load_events(text)` gives a `Recording`, a list of events with the same counts in `not_read`, and `replay(events, limits, prices)` the result.

**Calls that overlap.** Agents may work in parallel: every call begins and ends in the replay when it did in the run. A call counts from its beginning, and its tokens and its result from its end. When the fuse trips, no further call begins. What is under way still ends and counts as spent, because it has been sent and is paid for. Traces hold the times; in JSON Lines give them as `"start"` and `"time"` (the end), in seconds since the start of the run.

## 💰 Potential and real savings

A saving is either potential or measured, and the tool never adds the two together:

| | What it shows |
|---|---|
| A replay | a **potential** saving: what the limits would have spared in this recorded run if the program had ended it at the stop |
| A fuse that only watches, `raise_on_trip=False` | what was **really spent after the trip**, measured while the run went on: `after_trip` in `fuse.report()` |
| A fuse that stops the run | what was spent until the stop, and how many calls were refused. It names no saving, because nobody can know what the rest would have cost |

Keep the report of every run, and add them up:

```python
with open("reports.jsonl", "a") as file:
    file.write(json.dumps(fuse.report()) + "\n")
```

```bash
brillq-fuse savings reports.jsonl --report savings.html
```

For the ten made-up runs in [`examples/reports.jsonl`](examples/reports.jsonl) it prints:

```text
10 runs. Costs are in the currency of your price list.
Watched (the fuse takes notes, the run goes on): 2 of 6 runs tripped (no_progress 2).
  Spent after the trip, measured: 32 model calls, 32 tool calls, 631,962 tokens, cost 1.9722.
  Spent in all watched runs: 90 model calls, 90 tool calls, 1,001,933 tokens, cost 3.2138.
Guarded (the fuse stops the run): 1 of 4 runs tripped (no_progress 1).
  Spent in the runs that tripped: 11 model calls, 11 tool calls, 73,704 tokens, cost 0.2476.
  Calls refused: 1. What they would have cost is not known.
```

`sum_reports(reports)` gives the same figures in Python. What a stop saves also depends on what your program does next, because another attempt has a cost of its own. To measure that too, give your agent the same tasks with and without the limits and compare the cost.

## 🤖 Agent Skill

`skills/brillq-fuse/SKILL.md` teaches a coding agent to add a fuse to an agent loop and to choose sensible limits. Copy the folder into your agent's skills directory.

## ⚠️ Limitations

- Time is checked when an event is recorded; there is no background timer that interrupts a call in progress.
- Arguments and results are compared exactly. A result that holds a time stamp or a request id always looks unseen, so leave such fields out of what you give to `after_tool`. The same question in other words is another call.
- With `@fuse.tool` every argument counts. If one differs each time, such as a context object with the id of the call, use the two hooks with the arguments of the model, or decorate an inner function.
- The loop rules decide when a call ends, so the call that trips the fuse has run.
- More than 20 calls in a row that differ only in numbers look like a loop if all of them bring the same result, other than [a confirmation](#what-is-a-confirmation). Name a tool that does such work in `may_repeat`.
- If several agents share one fuse, the progress of one hides the loop of another: give each its own child fuse. A sub-agent that gets a fresh child fuse every time begins without a memory: guard the delegation itself as a tool, and the team's fuse sees the repeats.
- Objects are compared by what they hold, up to 10,000 parts. What cannot be read, such as a lock or an open file, never looks repeated.
- Token, cost and time budgets are checked before a call and again when it is recorded. One call, or several calls running at the same time, can go past them; the next call is stopped.
- Token counts come from the provider's response. Record a streaming response once, with the final usage: `fuse.record_llm(...)` at its end, also inside a function with `@fuse.watch`.
- `@fuse.watch` is for a function with one model call. If the function also calls another watched one, its own call is seen only at its end, by an answer with another usage. Through a `ThreadPoolExecutor` the two do not know of each other, and one call through both counts twice.
- A fuse lives in the memory of one process. After a restart every budget begins again.
- In a trace, cached tokens have to be part of the input tokens, as the conventions say. If an exporter leaves them out, Fuse notices it only for calls with more cached than other input tokens, and counts the rest too low.
- A recording that does not say when calls began is replayed as if each had waited for the one before it. If some of them ran in parallel, the saving can come out too high.

## 🧰 The brillQ family

Ten small tools by [brillQ](https://brillq.today) for people who build with AI agents. Each works on its own, has no dependencies and shows its result as a picture.

| | |
|---|---|
| [brillQ Playbook](https://github.com/brillQ-today/brillq-playbook) | ten skills that teach coding agents to build agent systems |
| [brillQ Probe](https://github.com/brillQ-today/brillq-probe) | an MCP server seen the way an agent sees it |
| [brillQ Schema](https://github.com/brillQ-today/brillq-schema) | one JSON Schema for every model provider |
| [brillQ Digest](https://github.com/brillQ-today/brillq-digest) | tables and time series in a few hundred tokens |
| [brillQ Patch](https://github.com/brillQ-today/brillq-patch) | applies the patches models actually write |
| [brillQ Flow](https://github.com/brillQ-today/brillq-flow) | holds back tool calls that prompt injection may have caused |
| [brillQ Ledger](https://github.com/brillQ-today/brillq-ledger) | approvals, exactly-once actions and budgets |
| **brillQ Fuse** | a circuit breaker for runs that loop or overspend |
| [brillQ Signal](https://github.com/brillQ-today/brillq-signal) | checks agent traces against the OpenTelemetry conventions |
| [brillQ Culprit](https://github.com/brillQ-today/brillq-culprit) | finds the step that broke a failed run |

## 🤝 Quality, security and contributions

| | |
|---|---|
| **Tests** | [run on GitHub](https://github.com/brillQ-today/brillq-fuse/actions/workflows/ci.yml) after every change and every week: Linux with Python 3.10 to 3.15, Windows and macOS with Python 3.13, together with checks of types and style |
| **The family** | [one agent that uses all ten](https://github.com/brillQ-today/brillQ-today/tree/main/integration): after every push this library [runs together with the nine others](https://github.com/brillQ-today/brillq-fuse/actions/workflows/family.yml) |
| **Coverage** | [a public page](https://github.com/brillQ-today/brillq-fuse/tree/coverage) shows for every file which lines and branches the tests run |
| **Validation** | [validation/](validation/README.md): the library measured on data and labels made by others, with what it misses; [repeated on GitHub](https://github.com/brillQ-today/brillq-fuse/actions/workflows/validation.yml) after every change of the code |
| **Security** | [SECURITY.md](SECURITY.md): what the library touches, its known limits, and how to report a vulnerability |
| **Contributions** | [CONTRIBUTING.md](CONTRIBUTING.md): where to start, how to set up, and what we look for |
| **Citation** | [CITATION.cff](CITATION.cff), also behind "Cite this repository" on GitHub |

## 📄 Licence

Apache License 2.0. Copyright 2026 brillQ sp. z o.o. The fonts in the reports (Poppins, Caveat, JetBrains Mono) are under the SIL Open Font License 1.1.

Contact: hello@brillq.today

## 🔗 Links

- [brillq.today](https://brillq.today)
