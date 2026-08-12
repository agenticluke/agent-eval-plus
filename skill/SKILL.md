---
name: agent-eval
description: Compare coding agents on repeatable tasks. Measure pass rate, cost, time, and repeat results.
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
---

# Agent Eval

Use this skill to compare coding agents, such as Claude Code, Aider, and Codex, on the same coding tasks. It helps you choose an agent with facts, not guesses.

## Use this skill when

- You want to compare coding agents on your own project.
- You are choosing a new model or tool.
- An agent or model changed and you need a regression check.
- Your team needs clear data before choosing an agent.

## Before you start

- Review the agent-eval source code before you install or run it.
- Use a clean Git repository.
- Commit or save your current work first.
- Pin every task to a commit hash.
- Do not use tasks that need secrets, private keys, live payments, or real user data.
- Do not let tasks post, deploy, delete data, or call outside services unless that is part of a safe test setup.

## Task files

Make one YAML file for each task. A task must say:

- What the agent should do.
- Which repository and commit to use.
- Which files matter.
- How to check the result.

Example `tasks/add-retry-logic.yaml`:

```yaml
name: add-retry-logic
description: Add retry logic to the HTTP client.
repo: ./my-project
commit: "abc1234"
files:
  - src/http_client.py
prompt: |
  Add retry logic with exponential backoff to all HTTP requests.
  Allow up to 3 retries.
  Start with a 1 second delay.
  Do not wait longer than 30 seconds.
judge:
  - type: pytest
    command: pytest tests/test_http_client.py -v
  - type: grep
    pattern: "retry|backoff"
    files: src/http_client.py
```

Use a real commit hash. Do not use a moving name like `main` or `HEAD` if you want repeatable results.

## How runs stay separate

Each agent run uses its own Git worktree from the pinned commit. This keeps one agent's changes away from the others and protects the main checkout.

Check that the task repository has no needed uncommitted changes before a run. Worktrees start from the pinned commit, so they will not include those changes.

## What agent-eval measures

| Metric | Meaning |
|---|---|
| Pass rate | How many runs passed every required judge |
| Cost | API cost per task, when the agent reports it |
| Time | Real time from run start to finish |
| Consistency | How often the agent passed across repeat runs |

A missing cost value is not a zero cost. Mark it as unavailable.

## Run an evaluation

Create a task folder:

```bash
mkdir -p tasks
```

Run two agents three times each:

```bash
agent-eval run \
  --task tasks/add-retry-logic.yaml \
  --agent claude-code \
  --agent aider \
  --runs 3
```

For each run, agent-eval should:

1. Create a new worktree from the task commit.
2. Give the task prompt to one agent.
3. Run every judge in the task file.
4. Save pass or fail, time, and any reported cost.

If a run crashes, times out, or a judge cannot run, record it as a failed run and save the error. Do not silently skip it.

## Read the report

Create a table report:

```bash
agent-eval report --format table
```

Example:

```text
Task: add-retry-logic (3 runs each)
┌─────────────┬───────────┬────────┬────────┬─────────────┐
│ Agent       │ Pass Rate │ Cost   │ Time   │ Consistency │
├─────────────┼───────────┼────────┼────────┼─────────────┤
│ claude-code │ 3/3       │ $0.12  │ 45s    │ 100%        │
│ aider       │ 2/3       │ $0.08  │ 38s    │ 67%         │
└─────────────┴───────────┴────────┴────────┴─────────────┘
```

Compare results only when the agents used the same task file, commit, judges, run count, and machine setup.

## Judge types

Use at least one repeatable judge for every task.

### Tests and commands

```yaml
judge:
  - type: pytest
    command: pytest tests/ -v
  - type: command
    command: npm run build
```

A command judge passes only when its command exits with code `0`.

### Text checks

```yaml
judge:
  - type: grep
    pattern: "class.*Retry"
    files: src/**/*.py
```

Keep text checks narrow. A matching word does not prove the code works.

### Model judge

```yaml
judge:
  - type: llm
    prompt: |
      Check the retry code.
      It must limit retries, increase delays, and add jitter.
```

Use a model judge only as an extra check. It can vary between runs. Do not use it as the only judge for a task.

## Good task design

- Start with 3 to 5 real tasks from your normal work.
- Run each agent at least 3 times.
- Keep each task small enough to finish in a clear time limit.
- Include clear limits and expected behavior in the prompt.
- Use tests or builds that fail before the requested fix and pass after it.
- Avoid tasks with vague success rules.
- Do not change a task file while comparing agents.
- Keep task files in version control.
- Track cost with pass rate. A small gain in pass rate may not be worth a much higher cost.
- Review failed runs. A pass rate alone may hide the reason for failure.

## Example choice

If Agent A passes 3 of 3 runs and Agent B passes 2 of 3, Agent A is more consistent for that task. But also compare cost and time. Run more tasks before choosing one agent for all work.

## Project

- Repository: [github.com/joaquinhuigomez/agent-eval](https://github.com/joaquinhuigomez/agent-eval)