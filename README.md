# Secret print guard for Claude Code

Stops Claude Code from printing an API key into the transcript with echo $KEY, printenv, env | grep or ${KEY:-default}.

This is **1 of the 16 hooks** in the full [Wizalnut Quality Gates pack for Claude Code](https://wizalnut.com/en/packs) (16 hooks, 6 skills, a canary test for every hook). Free, MIT.

## The problem

The agent "checks" an API key with `echo $OPENAI_API_KEY`. The transcript is a file on disk that gets stored and shared, so a key printed into it is a leaked key, and literal-pattern secret scanners stay silent.

## What it does

A PreToolUse hook blocks (exit 2) any Bash command that would print the value of a secret variable and tells the agent how to check it safely (set / missing, length, prefix). Deliberate print: add `SECRET_PRINT_OK` to the command.

Files: `pretooluse_secret_expansion_guard.sh`. Deterministic, no model in the loop.

## Install as a Claude Code plugin

```bash
claude plugin marketplace add PlatonKuruc/claude-code-secret-print-guard
claude plugin install claude-code-secret-print-guard@claude-code-secret-print-guard
```

Start a new session afterwards; hooks load at session start. `claude plugin uninstall claude-code-secret-print-guard@claude-code-secret-print-guard` removes it. Your `settings.json` is not touched.

Requirements: Claude Code 2.x, bash (macOS 3.2 is fine), python3, jq, git.

## Test it

```bash
QG_HOOKS_DIR="$PWD/hooks" bash hooks/tests/run_tests.sh
```

## Switch it off

`touch ~/.claude/hooks/SECRET_EXPANSION_GUARD_OFF` — or `claude plugin disable claude-code-secret-print-guard@claude-code-secret-print-guard`.

## More gates

Three gates in one plugin: [wizalnut-quality-gates](https://github.com/PlatonKuruc/wizalnut-quality-gates). The full pack (premise check, brief loop, more git and secret guards, 6 skills): [https://wizalnut.com/en/packs](https://wizalnut.com/en/packs).
