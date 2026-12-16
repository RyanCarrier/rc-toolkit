# Manual launch (no gwthcauto)

Use these steps when `zsh -ic 'type gwthcauto'` fails. They do what `gwthcauto` does. Run them as separate Bash calls from the main checkout, and check each result before the next step. Fill in `<issue>` (or the task description for an ad-hoc task), `<model>`, `<effort>` and whether to submit.

## 1. Name the branch

```bash
gh issue view <issue> --json title --jq .title
```

From the title, write `type/<issue>-<2-6 lowercase words joined by hyphens>`, where type is feat, fix, chore, refactor, docs or test. Example: `fix/42-retry-timeout`. For an ad-hoc task with no issue, leave out the number: `type/<2-6 words>`, for example `chore/jitter-retry-backoff`. Then check that git accepts the name:

```bash
git check-ref-format --branch '<branch>'
```

## 2. Create the worktree

The path goes beside the main checkout: `<parent>/<repo-name>_<branch with / changed to _>`.

```bash
repo_root=$(git worktree list | head -1 | awk '{print $1}')
wt="$(dirname "$repo_root")/$(basename "$repo_root")_$(printf '%s' '<branch>' | tr '/' '_')"
git fetch -q origin
base=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo origin/main)
git worktree add -b '<branch>' "$wt" "$base" && echo "$wt"
```

- If the directory already exists, stop and report it. It may belong to earlier work on the same issue.
- If the branch exists locally or on origin, check it out instead: `git worktree add "$wt" '<branch>'`.
- A launcher function may branch from the current HEAD instead. Starting from origin's default branch is the safer default by hand, because the calling checkout may not be on it.

## 3. Open the Herdr workspace

```bash
ws_json=$(herdr workspace create --cwd "$wt" --label '<branch>' --no-focus)
ws=$(printf '%s' "$ws_json" | jq -r '.result.workspace.workspace_id')
pane=$(printf '%s' "$ws_json" | jq -r '.result.root_pane.pane_id')
echo "$ws $pane"
```

Both values must be non-empty and not `null`.

## 4. Start Claude

Give the new pane's shell a moment to reach its prompt, then start Claude:

```bash
sleep 1.5; herdr pane run "$pane" "claude --model <model> --effort <effort>"
```

Leave out `--model` or `--effort` when not given. Add `--remote-control '<branch>'` if the user uses Remote Control.

## 5. Wait until Claude is ready

Run this in the background (`run_in_background`), or as a `Monitor`, because it can take a while:

```bash
herdr agent wait "$pane" --until blocked --until idle --timeout 120000
herdr agent get "$pane" | jq -r '.result.agent.agent_status'
```

- `idle`: ready. Go to step 6.
- `blocked`: a trust-folder dialog is open. Tell the user (`herdr notification show "worktree needs you: <branch>" --body "Open <ws> and trust the folder"`). Then wait again with `--until idle --timeout 600000`.
- Timeout: report it. The user can type the command by hand.

## 6. Type the command

```bash
sleep 1; herdr pane send-text "$pane" "/rc-toolkit:auto-branch <issue number or task description>"
```

For a submit launch only:

```bash
sleep 0.5; herdr pane send-keys "$pane" enter
```

To focus the workspace (only when asked): `herdr workspace focus "$ws"`.

## 7. Report

Report the branch, the worktree path, the workspace and pane ids, the model and effort, and "started" or "typed, waiting for you to submit".
