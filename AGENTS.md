# AGENTS.md

Instructions for AI coding agents, and a quick start for people.

A lightweight distributed task queue for Python, on SQLite or Redis. [CONTRIBUTING.md](CONTRIBUTING.md) applies too.

## Set up and check

```bash
pip install -e ".[dev,redis]"
pytest
ruff check ferry tests benchmarks
```

## Where things are

- `ferry/app.py`: the public API and task definitions
- `ferry/broker.py`: the SQLite broker
- `ferry/redis_broker.py`: the Redis broker, with Lua scripts
- `ferry/worker.py`: claims and runs tasks
- `ferry/scheduler.py`, `ferry/cron.py`: scheduled tasks
- `ferry/canvas.py`: chains and groups
- `ferry/dashboard.py`, `ferry/static/`: the web dashboard

## Rules for this project

- Both brokers must behave the same. A change to one usually needs the same change and test in the other.
- Claiming and finishing a task must be atomic: several workers run at once, and any of them can crash at any point.
- Task and event-handler errors must never stop a worker.
- The core install has no dependencies. Keep it that way.
- Python 3.10 and newer must work. Use `logging`, not `print()`.

## Pull requests

- Fix one issue per pull request, and keep the change small.
- Start with a test that fails, then fix the code. The test should pass afterwards.
- Run every check above and say in the pull request what you ran and what happened. If something fails, say so.
- Link the issue, for example `Fixes #1`, and explain in plain words what was wrong and why the change fixes it.
- Don't reformat code you didn't change, add dependencies without a reason, or weaken a test to make it pass.
- Never commit keys, tokens or personal data. Use made-up values in tests.

Good places to start: [issues labelled `agent-friendly`](https://github.com/Sanjays2402/ferry/issues?q=is%3Aissue+is%3Aopen+label%3Aagent-friendly). Each one says when the work counts as done.
