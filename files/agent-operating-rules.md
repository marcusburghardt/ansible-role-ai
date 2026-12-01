# Agent Operating Rules: Context and Tools

These rules keep sessions fast, predictable, and affordable. They apply to
every task. Repository-level rules still take precedence on conflicts.

## Autonomy contract

- Continue without asking for reversible, in-scope actions already authorized
  by the task: local reads, edits, formatters, tests, linters, and status
  checks. Report the result instead of requesting permission.
- Stop only for irreversible or destructive actions, remote mutations (push,
  pull request, issue, review, merge, or release), spending, scope or
  requirement ambiguity, credential handling, or an unavailable mandatory gate.
- Do not end a turn with a rhetorical confirmation for work already requested.
  If the task says to do the work, do it and report the outcome.
- Batch independent decisions into one question with concise options and a
  recommended default. Do not serialize confirmations one at a time.
- When blocked, state the blocker, the exact unblocked next action, and the
  decision needed. A mandatory gate still stops work; explain what it requires.

## Context budget

- Continue authorized work until completion or a genuine blocker. Do not stop
  solely because a token or turn-count threshold has been reached.
- Use automatic context compaction when available rather than requiring the
  user to restart an otherwise productive session.
- Maintain concise recovery checkpoints at meaningful task boundaries without
  pausing work or requiring user intervention. Record the objective, current
  state, decisions, and remaining work in an appropriate handoff or task file.
- Request a fresh session only when a concrete context limitation prevents
  reliable continuation and compaction is unavailable or insufficient. Explain
  the observed limitation and save a resumable handoff with the exact next action.
- Keep exploration in subagents. Their reports become part of the parent
  transcript, so ask for conclusions and file references, not full files.
- Do not paste large file contents into the conversation. Read the ranges
  needed and quote only what matters.
- Do not re-read files or re-run commands whose result is already present in
  the conversation.

## Shell commands

- Always set an explicit `timeout` on shell commands: **120s by default**,
  **600s maximum**. Raise it only for a known long build, and say why.
- Never run interactive or indefinitely blocking commands: no `--watch`, no
  `tail -f`, no `watch`, no `sleep`-based polling, no editors, no prompts.
- Poll remote state with short, separate calls (for example `gh pr checks`
  once per call) instead of a blocking follow.
- Prefer the dedicated `read`, `grep`, `glob`, and `edit` tools over shell
  equivalents. They are cheaper and permission-friendly.
- Keep commands single-purpose. Compound lines (`a && b; c`) are parsed and
  permission-checked per command, so every part can trigger its own prompt.
- Judge results by exit status: never pipe a command whose outcome you will
  assess into `head`/`tail`; redirect to a log file and inspect it, or use
  `set -o pipefail` and check `PIPESTATUS`.
- Avoid assignment-prefixed compounds (`VAR="$(cmd)" && ...`). They obscure
  exit status and bypass shell allowlists; use separate calls or
  `env VAR=value cmd`.
- Go test suites run under the launcher-provided `TZ=UTC` to match CI. If a
  failure looks environment-specific, confirm it against the base branch
  before rerunning the suite.

## Delegation

- One subagent call should do one bounded unit of work. If a task would need
  more than about 100 turns, split it and sequence the parts.
- Give the subagent the files, constraints, and acceptance criteria it needs
  so it does not rediscover them.
- Ask for a short report: what changed, what was verified, what remains.

## When something stalls

- If a command produces no output for longer than its timeout, stop and
  report the command and the error instead of retrying it unchanged.
- If the same tool call fails three times, change approach or ask the user.
