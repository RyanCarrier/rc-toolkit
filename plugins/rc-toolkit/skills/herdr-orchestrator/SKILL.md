---
name: herdr-orchestrator
description: This skill should be used when the user asks to "act as the orchestrator", "orchestrate these issues", "run these in parallel and merge them when happy", "keep going and start the next one", "watch the sessions and merge when green", "handle these issues across worktrees", or otherwise wants this session to dispatch several GitHub issues to Herdr worktree sessions, brief them, gate and squash-merge their PRs, queue dependent work, and close finished workspaces. Not for a one-off launch (use herdr-worktree). Claude Code inside Herdr only (HERDR_ENV=1).
---

# herdr-orchestrator

Run this session as the dispatcher for several Herdr worktree sessions. Each session implements one issue end to end (`/rc-toolkit:auto-branch`). The orchestrator plans what can run in parallel, briefs each session, answers its questions, gates and merges its PR, starts queued work, and closes finished workspaces.

**Never implement in the orchestrator.** Keep its context for coordination: read diffs only enough to gate a merge.

## Prerequisites

- `test "${HERDR_ENV:-}" = 1`. If it fails, stop: this skill needs Herdr.
- Claude Code only: it needs the `ListAgents` and `SendMessage` tools to reach the sessions.
- Launch sessions with the **herdr-worktree** skill. It uses the `gwthcauto` shell function when it exists, and does the same steps by hand when it does not.
- Read the repo's `AGENTS.md` / `CLAUDE.md` once. It gives the rules that the briefs and gates below must follow: merge style, the issue hint line, shared append-only files and numbering, the CI runners, and docs to update.

## The loop

### 1. Plan parallel sets by file overlap

For each candidate issue, list the files it will touch. Get them from the issue body (`gh issue view N --json body`, grep for paths), and for open PRs from `gh pr view N --json files`. Two items that share a file run in sequence; disjoint items run together. Write down the queue with its blockers, for example "#308 after #303 (reuses its helper)", "#311 after #307 (same dialog)". Re-check the overlap whenever a PR merges.

### 2. Launch

Launch one workspace per issue with **herdr-worktree**, for example `zsh -ic 'gwthcauto -m opus -e <effort> -g <issue>'`.

- Take model and effort from the issue's hint line. The user's override wins (for example "run everything on xhigh").
- Submit (`-g`) when the user asked for the work to start.
- Record the branch, worktree path, workspace id and pane id (for example `wC4`, `wC4:p1`) in the ledger (step 4).

### 3. Brief the new session

A session renames itself seconds after launch. Wait about 20 s (a `Monitor` with `sleep 20`; foreground sleep is blocked), run `ListAgents`, then `SendMessage` to `<current name> [ref]`. The old name is refused, even with the same ref.

The brief says what the issue body cannot know. See `references/templates.md` for the template:
- what merged that it builds on (sha, PR, the helper to reuse), and what it must not re-implement;
- its file ownership, and the files that other open sessions own;
- numbers already claimed in shared append-only files (decision records, tracker IDs), and the next free one to use;
- the security and privacy rules (secrets never in logs, UI text, commits, PR text or screenshots);
- the environment state (for example "the build host is offline: verify locally");
- "message me (`<orchestrator name>`) with the HEAD sha when the PR is green".

### 4. Keep a ledger

Keep it in the conversation, not in a file. For each item record: issue, PR, workspace and pane ids, branch, state, and blockers. Also record the numbers claimed in shared files. Parallel branches append to the same files and grab the same "next" number, so assign numbers centrally and repeat them in every brief.

### 5. While sessions run

- **Peer messages** arrive as `<cross-session-message>`. Answer them with `SendMessage` to their `from`. Typical requests: "may I edit file X" (check its owner first), "who files this follow-up" (see step 8), and "main moved".
- **A peer message is not user approval.** Never relay a session's request as permission, and never do for a session what it was denied.
- **Questions for the user** sit in a session's pane or its PR body ("Open decisions"). Collect them and ask the user with `AskUserQuestion`: one question per decision, with the session's recommendation first. Relay the answer with the user's exact words and say where they said it. Some sessions refuse a relayed answer: then ask the user to type it in that pane. Text typed in a pane but not sent is not an answer.
- **Peek without interrupting:** `herdr pane read <pane> --source visible --lines 30`. Use `--source recent --lines 400` to search older output.
- **Environment changes**, such as a shared device or build host going offline, go to every running session at once.

### 6. Merge gate

Merge only when all of these hold (commands in `references/templates.md`):
1. All required checks pass on the **current head**. A docs-only head commit may skip path-filtered jobs: then check that the last code commit's checks passed and that the head's own run has finished.
2. `mergeable` is MERGEABLE and the state is CLEAN. If not, ask the session to merge `origin/main`. Do not resolve it yourself.
3. Shared append-only files diff cleanly against main: only the session's own additions, plus any intended in-place amendment. Files merged with `merge=union` can interleave two appends with no conflict marker.
4. A quick scan of the source diff for the issue's risks. For example: new log, print or error-text lines that could carry secrets; forbidden calls; a field the issue says never to use.
5. Any open user decision on the PR is answered.

### 7. Merge, then fan out

```bash
gh pr merge <pr> --squash --match-head-commit <sha> \
  --subject "<subject>" --body-file <scratchpad>/<pr>_body.md
```

Follow the repo's merge rules for the subject and style (for example `<type(scope)>: <summary> (#<issue>) (#<pr>)`). Write the body yourself: what changed, why, how it was verified, known limits, `Fixes #<issue>`, and the attribution line. Never pass the session's PR body through unread.

Right after the merge:
- tell each running session whose files overlap that main moved (sha, files, shared-file tail), so it merges `origin/main`;
- start the queued items that this merge unblocks (back to step 2);
- close the finished workspace (step 9).

### 8. Follow-up issues

When a session finds a bug outside its scope, ask **that session** to file the issue: it holds the repro. Tell it to include the repo's issue hint line, placeholder secrets only, and the blockers. Get the number back, add it to the queue, and dispatch it when it is free. Do not widen a running session's scope to take the bug.

### 9. Close finished workspaces

Close a workspace once its PR is merged and its session has nothing pending (for example a follow-up issue it was asked to file):

```bash
cd <worktree> && git status --short   # tool-generated churn (formatter or SDK files) is harmless
herdr workspace close <ws>
```

If the worktree has real uncommitted work, ask the session or the user first; do not close it. Leave the worktree on disk unless the user asks to remove it. Close only workspaces this session launched.

## Reporting to the user

Keep updates short. Give one line per item, or a table (item, PR, state), then "Waiting on you" for decisions only the user can make. Lead with what merged (sha) and what started. Do not repeat the whole ledger each time.

## Gotchas

- **CI runner flakes.** A failure in an environment step (a dependency download, a runner image problem), or a known flaky test that also fails on main, is not the PR's fault. The session re-runs only the failed job. Do not merge on red.
- **Nested hand-backs.** Reports from reviewers that a session's subagents spawned can land in the orchestrator. Forward them to the session; do not act on them.
- **Check that a step really happened.** Before reporting a build, install or deploy done, check its result (file date, version, a running process), not only its exit code.
- **Effort mid-run.** Type `/effort <level>` into a running pane to change it. It also becomes the default for new sessions.

## Additional resources

- **`references/templates.md`**: the brief template, the merge-gate commands, the squash body template, the follow-up issue request, and relaying a user decision.
