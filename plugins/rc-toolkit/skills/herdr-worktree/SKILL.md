---
name: herdr-worktree
description: "This skill should be used when the user asks to start, kick off, or spin up GitHub issue(s) or ad-hoc tasks in new worktrees or new Herdr workspaces — e.g. 'start #146 in a new worktree', 'kick these off in workspaces', 'spin up worktrees for the ones we just made'. It opens one Herdr workspace + git worktree per item and starts Claude there with /rc-toolkit:auto-branch. Launch only: for dispatching, merging and queuing across several sessions use herdr-orchestrator; to implement in the current checkout use auto-branch. Claude Code inside Herdr only (HERDR_ENV=1)."
---

# herdr-worktree

Open a fresh Herdr workspace + git worktree for a GitHub issue (or ad-hoc task) and start Claude in it, with `/rc-toolkit:auto-branch <issue or task>` typed. Submit it when the user clearly asked for the agent to start; otherwise leave it typed for the user to submit. The new workspace opens **in the background** (unfocused), so a launch never pulls the user out of the workspace they are in.

## Prerequisites (check first)

1. **This session must be inside Herdr.** Run `test "${HERDR_ENV:-}" = 1`. If it fails, say the session is not inside Herdr and STOP. Outside Herdr there is no workspace to open.
2. `jq`, `gh`, `git` and `claude` must be on PATH.
3. Check for a launcher function: `zsh -ic 'type gwthcauto' >/dev/null 2>&1`.
   - `gwthcauto` is an **optional** user-defined shell function with the interface under "Launcher function". Any function with that interface works. Interactive-shell functions fail when called directly or sourced, so run it through `zsh -ic '…'`.
   - **Not found, or no zsh:** do the same steps by hand, as in `references/manual-launch.md`. Say in the report that the manual path was used.

## What a launch does

Every launch, with the function or by hand, performs these steps:

1. **Names the branch** `type/<issue>-short-kebab-description` (type is feat, fix, chore, refactor, docs or test), from the issue title (`gh issue view <n> --json title`). An ad-hoc task with no issue gets `type/short-kebab-description`.
2. **Creates the worktree** beside the main checkout, named `<repo-name>_<branch with / changed to _>`, for example `../myrepo_fix_42-short-desc`. The new branch starts from the current HEAD (launcher function) or from origin's default branch (manual path). The caller's pane does not move.
3. **Opens a Herdr workspace** at the worktree, labelled with the branch, unfocused.
4. **Starts Claude** there: `claude [--model <m>] [--effort <e>]`. Add `--remote-control '<branch>'` if the user uses Remote Control.
5. **Waits until Claude is ready** (Herdr agent status `idle`). If a trust-folder dialog shows instead (status `blocked`), tells the user to trust the folder and waits again.
6. **Types** `/rc-toolkit:auto-branch <issue number or task description>`, and presses Enter only for a submit launch. Then shows a desktop notification.

## Launcher function

One invocation per issue, via Bash:

```bash
zsh -ic 'gwthcauto [-m <model>] [-e <effort>] [-f] [-g] <issue-number | "task description">'
```

- `-g`: submit `/auto-branch` (default: typed, not submitted).
- `-f`: switch to the new workspace (default: stay put).
- `-m`, `-e`: the Claude model and effort at launch.

It prints `branch:`, `worktree:` and the workspace and pane ids, for example `herdr workspace wC4 (pane wC4:p1)`. Record them.

## Choosing flags

- **Submit** when the request clearly means "start the agent working": "start it", "kick it off", "set off an agent", "let it run", "don't wait for me".
- **No submit when unsure.** Leave it typed when the request only says to create or open a worktree ("spin up a worktree", "get it ready"), when the user wants to set something in the pane first, or when the intent is unclear. A typed command costs the user one Enter. A wrongly started agent costs a run they did not want.
- **Focus** only when the user asks to be taken there ("switch me to it", "focus it").
- **Model and effort** (effort is one of `low | medium | high | xhigh | max`): take them from the repo's issue hint line, or from its AGENTS.md / CLAUDE.md if it defines a policy. The user's choice wins. With no hint, leave out the model and pass a sensible effort for the task's difficulty.

To change effort on a running session, type `/effort <level>` into its pane (`herdr pane send-text <pane> "/effort xhigh"`, then `herdr pane send-keys <pane> enter`). It works while the agent is busy. It also saves that level as the user's default for new sessions, so say so.

## Guardrails

- **Confirm the issue number(s) with the user before running**, unless they already named them clearly. Each launch creates a real worktree and a real Claude run (cost). Resolve indirect references ("the ones we just made") to concrete numbers first.
- **One workspace per issue.** If two issues touch the same file, say so and run them in sequence. For many issues with dependencies, use the **herdr-orchestrator** skill.
- **Never send Enter into the pane afterwards** unless it was a submit launch, and never focus unless asked. Report "started" or "typed, waiting for you to submit".
- **Do not assume success.** The typing happens after Claude is ready. If nothing is typed after about 2 minutes, type `/rc-toolkit:auto-branch <issue or task>` in the new workspace by hand (or ask the user to).
- **The session renames itself** seconds after launch. To message it, wait about 20 s, run `ListAgents`, and send to `<current name> [ref]`. The first name is refused, even with the same ref.

## If something goes wrong

Inspect the new workspace with a herdr skill if one is installed, or `herdr --help`:

- Find it: `herdr workspace list`, then `herdr pane list --workspace <id>`.
- See the pane: `herdr pane read <pane> --source visible --lines 40`.
- Check Claude: `herdr agent get <pane>` (`agent_status` is `idle`, `working`, `blocked` or `done`).

Common failures:
- **Branch naming failed, or the branch or worktree already exists.** Pick another name, or reuse the existing worktree if it belongs to this issue.
- **`/auto-branch` not typed** (Claude was slow, or the trust dialog is still open): type it by hand in the new workspace.

## Additional resources

- **`references/manual-launch.md`**: the exact commands for each step when no launcher function is installed.
