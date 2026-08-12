# agent-eval-plus

![hero](assets/hero.png)

![License: MIT](https://img.shields.io/badge/license-MIT-blue) ![Works with Claude Code](https://img.shields.io/badge/works%20with-Claude%20Code-orange) ![Skill v1.0](https://img.shields.io/badge/skill-v1.0-blue) ![GitHub stars](https://img.shields.io/github/stars/joaquinhuigomez/agent-eval-plus?color=orange)

> **Built on [affaan-m/ECC](https://github.com/affaan-m/ECC)** by @affaan-m (239,487 stars, MIT). All credit for the original idea to them. This fork improves and repackages it; upstream license preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).

**A Claude Code skill for comparing coding agents with repeatable tasks, pass rates, cost, time, and repeat results.**

## 🎯 Why

Picking an agent from one good run is risky.

Agent Eval Plus helps you test Claude Code, Aider, Codex, and other agents on the same work. Each run starts from the same pinned commit. It records passes, fails, time, and reported cost.

Use it when choosing a tool, checking a model update, or sharing clear results with your team.

## ⚡ Install

```bash
mkdir -p ~/.claude/skills/agent-eval && curl -fsSL https://raw.githubusercontent.com/joaquinhuigomez/agent-eval-plus/main/SKILL.md -o ~/.claude/skills/agent-eval/SKILL.md
```

Restart Claude Code, then ask it to compare agents on a task in your project.

## 🧪 Usage

Create a task file pinned to a real commit:

```yaml
name: add-retry-logic
repo: ./my-project
commit: "abc1234"
prompt: |
  Add retry logic with exponential backoff to all HTTP requests.
judge:
  - type: command
    command: pytest tests/test_http_client.py -v
```

Then run the same task three times per agent:

```bash
agent-eval run --task tasks/add-retry-logic.yaml --agent claude-code --agent aider --runs 3
agent-eval report --format table
```

Expected output is a report that shows each agent’s pass rate, cost when reported, time, and consistency.

A command judge passes only when its command exits with code `0`. Crashes, timeouts, and judge errors are failed runs and should be saved.

## 🔁 Keep results fair

- Use the same task file, commit, judges, run count, and machine setup.
- Start from a clean repository. Worktrees do not include uncommitted changes.
- Pin commits. Do not use `main` or `HEAD`.
- Keep secrets, real user data, payments, deploys, deletes, and outside services out of test tasks unless the setup is safe.
- Mark missing cost as unavailable. It is not zero.
- Use tests or builds as the main judge. Model judges are only extra checks.

## 🛠️ What we changed vs upstream

- Rewrote the skill from Japanese to clearer, concise English with a simpler title and description.
- Added explicit safety guidance for clean repos, pinned commits, secrets, external services, and destructive actions.
- Clarified worktree behavior, uncommitted-change limitations, missing cost handling, and failure/timeout recording.
- Made evaluation comparability requirements more explicit: same task, commit, judges, run count, and machine setup.
- Expanded judge guidance with a defined command success condition and stronger repeatability emphasis.

## 📄 License

MIT. The upstream license is preserved in [UPSTREAM_LICENSE](UPSTREAM_LICENSE).