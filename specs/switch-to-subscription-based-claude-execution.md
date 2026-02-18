# Chore: Switch to subscription-based execution for Claude Code

## Chore Description
Currently, the ADW system requires `ANTHROPIC_API_KEY` to run `claude -p` in programmatic mode, billing per token via the Anthropic API. However, `claude -p` also works with a logged-in Claude subscription (Max plan), using subscription tokens instead of API billing. This chore switches the ADW system to use the subscription-based auth by default (inheriting the parent environment), while making `ANTHROPIC_API_KEY` optional for users who still want API-key-based execution.

The key changes are:
1. Remove `ANTHROPIC_API_KEY` from required env var checks across all entry points.
2. Change `get_claude_env()` in `agent.py` to inherit the full parent environment (`env=None` behavior) instead of constructing a restricted env dict, so Claude Code can access its subscription auth config.
3. Update `.env.sample` and documentation to reflect that `ANTHROPIC_API_KEY` is now optional.
4. Update `health_check.py` to not require `ANTHROPIC_API_KEY` and always run the Claude Code connectivity test.

## Relevant Files
Use these files to resolve the chore:

- `adws/adw_modules/agent.py` — Contains `get_claude_env()` which builds a restricted env dict that explicitly passes `ANTHROPIC_API_KEY`. Also contains `prompt_claude_code()` which consumes the env. This is the core file that needs to change.
- `adws/adw_plan.py` — Contains `check_env_vars()` that lists `ANTHROPIC_API_KEY` as required. Needs to remove it from the required list.
- `adws/adw_build.py` — Contains `check_env_vars()` that lists `ANTHROPIC_API_KEY` as required. Needs to remove it from the required list.
- `adws/adw_test.py` — Contains `check_env_vars()` that lists `ANTHROPIC_API_KEY` as required, and a docstring that documents it as a requirement. Both need updating.
- `adws/adw_tests/health_check.py` — Contains `check_env_vars()` that lists `ANTHROPIC_API_KEY` as required, and `run_health_check()` that skips the Claude Code test when the API key is absent. Both need updating.
- `adws/adw_tests/test_adw_test_e2e.py` — Contains a warning printed when `ANTHROPIC_API_KEY` is not set. Needs to be removed.
- `adws/adw_triggers/trigger_webhook.py` — Documents `ANTHROPIC_API_KEY` as a requirement in its docstring. Needs to be updated.
- `.env.sample` — Documents `ANTHROPIC_API_KEY` as required for programmatic mode. Needs to be updated to mark it optional.
- `adws/adw_tests/sandbox_poc.py` — **Leave unchanged.** Intentionally passes `ANTHROPIC_API_KEY` into an E2B cloud sandbox where subscription auth cannot work.

## Step by Step Tasks
IMPORTANT: Execute every step in order, top to bottom.

### Step 1: Update `get_claude_env()` in `adws/adw_modules/agent.py` to inherit parent environment

- Remove `get_claude_env()` entirely — passing `env=None` achieves the goal. The full parent environment is inherited, so Claude Code can find its subscription auth config (typically at `~/.claude/`). If `ANTHROPIC_API_KEY` or `GITHUB_PAT` are set in the parent process, they are inherited automatically.
- Update `prompt_claude_code()`: remove `env = get_claude_env()` and pass `env=None` directly to `subprocess.run`.

### Step 2: Update `check_env_vars()` in `adws/adw_plan.py`, `adws/adw_build.py`, and `adws/adw_test.py`

- Remove `"ANTHROPIC_API_KEY"` from the `required_vars` list in each file.
- Keep `"CLAUDE_CODE_PATH"` in the list (it defaults to `"claude"` but the check is harmless).
- In `adws/adw_test.py`, also remove the docstring line `- ANTHROPIC_API_KEY: Anthropic API key` from the module-level docstring.

### Step 3: Update `check_env_vars()` in `adws/adw_tests/health_check.py`

- Move `"ANTHROPIC_API_KEY"` from `required_vars` dict to `optional_vars` dict.
- Update its description to: `"(Optional) Anthropic API Key - uses Claude subscription if not set"`

### Step 4: Update `run_health_check()` in `adws/adw_tests/health_check.py` to always test Claude Code

- Remove the `if os.getenv("ANTHROPIC_API_KEY"):` conditional guard that currently skips the Claude Code test.
- Always run `check_claude_code()` regardless of whether the API key is present.
- Remove the `else` branch that creates a skipped CheckResult.
- Remove the stale "next steps" hint referencing `ANTHROPIC_API_KEY`.

### Step 5: Update `adws/adw_tests/test_adw_test_e2e.py`

- Remove the `if not os.getenv("ANTHROPIC_API_KEY"):` warning block — subscription auth is now the default.

### Step 6: Update `adws/adw_triggers/trigger_webhook.py`

- Remove `ANTHROPIC_API_KEY` from the environment requirements docstring.

### Step 7: Update `.env.sample` to mark `ANTHROPIC_API_KEY` as optional

- Change the comment to: `# Anthropic Configuration (Optional) - if not set, Claude Code uses your subscription auth (claude login)`.

### Step 8: Run validation commands

- Run the server tests to ensure no regressions.
- Manually verify `claude -p "What is 2+2?"` works without `ANTHROPIC_API_KEY` set (relies on subscription auth).

## Validation Commands
Execute every command to validate the chore is complete with zero regressions.

- `cd app/server && uv run pytest` - Run server tests to validate the chore is complete with zero regressions
- `grep -rn "ANTHROPIC_API_KEY" adws --include="*.py" | grep "required_vars"` - Must return empty: no file should list ANTHROPIC_API_KEY as required
- `grep -rn "get_claude_env" adws --include="*.py"` - Must return empty: function must be fully removed
- `grep -rn "ANTHROPIC_API_KEY" adws --include="*.py" | grep -v "optional_vars\|optional\|sandbox_poc\|Optional"` - Must return empty: any non-optional reference is a regression

## Notes
- `claude -p` automatically detects auth: if `ANTHROPIC_API_KEY` is in the environment, it uses the API; otherwise, it falls back to the logged-in subscription session. No code changes are needed in the CLI invocation itself.
- Users who prefer API-key billing can still set `ANTHROPIC_API_KEY` in their `.env` — it will be inherited by the subprocess and `claude -p` will use it automatically.
- The `--dangerously-skip-permissions` flag works with both auth methods.
- This change means the local machine must have an active `claude` login session (via `claude login` or equivalent) for subscription mode to work. This is a reasonable assumption for a developer workstation.