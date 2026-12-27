# Secret print guard for Claude Code

Stops Claude Code from printing an API key into the transcript with echo $KEY, printenv, env | grep or ${KEY:-default}.

This is **1 of the 16 hooks** in the full [Wizalnut Quality Gates pack for Claude Code](https://wizalnut.com/en/packs) (16 hooks, 6 skills, a canary test for every hook). Free, MIT.

## The problem

The agent "checks" an API key with `echo $OPENAI_API_KEY`. The transcript is a file on disk that gets stored and shared, so a key printed into it is a leaked key, and literal-pattern secret scanners stay silent.

## What it does

A PreToolUse hook blocks (exit 2) any Bash command that would print the value of a secret variable and tells the agent how to check it safely (set / missing, length, prefix). Deliberate print: add `SECRET_PRINT_OK` to the command.

It recognises a secret by the variable's **name** (`KEY`, `TOKEN`, `SECRET`, `PASS`, `AUTH`, `BEARER`, `CREDENTIAL`, or lower-case names such as `api_key`, `token`, `password`) and follows the value through quotes, pipes, redirects, copies, `bash -c`, and one-liners in Python, Node, Ruby, Perl, PHP, awk and jq. It never runs the command.

Blocked, for example: `echo $API_KEY`, `cat <<< $API_KEY`, `declare -p API_KEY`, `printenv`, `env | grep TOKEN`, `python3 -c 'import os; print(os.environ["API_KEY"])'`, `set -x` or `curl -v` with the secret in the command.

Allowed, for example: `[ -n "$API_KEY" ]`, `${API_KEY:+set}`, `${#API_KEY}`, `${API_KEY:0:4}`, a hash, `env | cut -d= -f1`, writing to a file, and passing the value to a tool (`curl -H "Authorization: Bearer $API_KEY"`).

Files: `pretooluse_secret_expansion_guard.sh`. Deterministic, no model in the loop.

## What it cannot catch reliably

The guard reads the command text before it runs. It reduces accidents; it is not a sandbox and does not stop someone who is trying to get around it.

- **Secrets in files.** `cat .env`, `cat ~/.aws/credentials` or a private key file are not blocked. Neither are tools that print a stored secret, such as `gh auth token`, `security find-generic-password -w`, `op read` or `docker inspect`.
- **Scripts on disk.** `python3 script.py`, `bash -x deploy.sh` or `npm run something` may print a secret; the guard does not open the files. It does see a script written and run in the same command.
- **Split over several commands.** `echo "$MY_API_KEY" > key.txt` is allowed (nothing is printed), so a later `cat key.txt` prints it. The same goes for a variable copied to a harmless name in an earlier command.
- **Names that do not look secret.** `DATABASE_URL`, `DSN`, `SESSION_COOKIE` or `key` can hold a secret, but `echo $DATABASE_URL` and `printenv DATABASE_URL` are allowed. A search of the whole environment is blocked unless the pattern is a known harmless one (`PATH`, `NODE`, `LANG`, ...) or names one variable in full (`env | grep '^MY_SETTING='`).
- **Tools that print what they are given.** Passing a secret to a tool as an argument or on stdin is allowed. If the tool echoes it (an error message such as `cat "$MY_API_KEY"`, a database query, a verbose mode the guard does not know, an API that returns the request), the guard cannot know.
- **Code inside one-liners.** Simple variables, functions, lists and dict items are followed, but this is text analysis, not an interpreter: classes, callbacks, helper libraries (`dotenv_values`, framework settings) and values that pass through several steps can be missed. Lua, R, Go, PowerShell, AppleScript and Makefiles are not analysed.
- **Launchers.** Common ones are followed (`docker exec`, `kubectl exec`, `doppler run`, `op run`, `npx`, `uv run`, `ssh`, `watch`, ...); one that is not on the list hides the command behind it.
- **Disguised commands.** Encoded text (`base64 -d | bash`) and names assembled from values the guard cannot see.
- **Very long or damaged commands.** The analysis stops after about a second, or when the command cannot be parsed; only a few simple patterns (`echo $KEY`, `printenv KEY`, ...) are checked then.
- **Pieces of a secret.** Up to 12 characters may be shown, for prefix checks. Several such commands together can reveal more.

## Install as a Claude Code plugin

```bash
claude plugin marketplace add PlatonKuruc/claude-code-secret-print-guard
claude plugin install claude-code-secret-print-guard@claude-code-secret-print-guard
```

Start a new session afterwards; hooks load at session start. `claude plugin uninstall claude-code-secret-print-guard@claude-code-secret-print-guard` removes it. Your `settings.json` is not touched.

Requirements: Claude Code 2.x, bash (macOS 3.2 is fine), python3, jq, git.

## Test it

```bash
bash hooks/tests/run_tests.sh
```

This tests the hook in this checkout; set `QG_HOOKS_DIR` to test another copy. The same command runs on Linux and macOS for every pull request.

`pretooluse_secret_expansion_guard.sh` is the same file, byte for byte, in [wizalnut-quality-gates](https://github.com/PlatonKuruc/wizalnut-quality-gates). Change both together.

## Switch it off

`touch ~/.claude/hooks/SECRET_EXPANSION_GUARD_OFF` — or `claude plugin disable claude-code-secret-print-guard@claude-code-secret-print-guard`.

## More gates

Three gates in one plugin: [wizalnut-quality-gates](https://github.com/PlatonKuruc/wizalnut-quality-gates). The full pack (premise check, brief loop, more git and secret guards, 6 skills): [https://wizalnut.com/en/packs](https://wizalnut.com/en/packs).
