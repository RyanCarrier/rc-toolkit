# Orchestrator templates

## Brief for a new session

```
Context for #<n> from the orchestrator. <What merged that it builds on: "#<a> merged as <sha> (PR #<b>)">. Start from current origin/main.
- Reuse: <helper/file/module to build on>. Do not re-implement <X>.
- Rules: <the issue's traps and gates, in one line each>.
- Security: never put <secrets> in logs, UI text, commits, PR text or screenshots. Mask with <helper>. Use placeholders only.
- Your files: <list>. Open work: #<a> (<files>), #<b> (<files>). Do not edit those. If you need one, tell me first.
- Numbers: <shared-file IDs> <claimed list> are claimed. If you need one, use <next>.
- Merge origin/main early and again before you ask to merge. Check that `git diff origin/main -- <shared append-only file>` shows only your additions.
- Environment: <e.g. the build host is offline: verify locally>.
- You run at <effort>. Do not cut verification short. Message me (<orchestrator name>) with the HEAD sha when the PR is green.
```

## Merge-gate commands

```bash
git fetch -q origin
gh pr view <pr> --json headRefOid,headRefName,mergeable,mergeStateStatus,statusCheckRollup \
  --jq '.headRefOid+" "+.mergeable+" "+.mergeStateStatus+" "+([.statusCheckRollup[]|"\(.name)=\(.conclusion)"]|join(","))'
gh pr checks <pr>                                   # pending/queued on a docs-only head?
gh api repos/<owner>/<repo>/commits/<code-sha>/check-runs --jq '[.check_runs[]|"\(.name)=\(.conclusion)"]|join(",")'
B=origin/$(gh pr view <pr> --json headRefName --jq .headRefName)
git diff origin/main...$B -- <shared append-only file> | grep -E '^-[^-]|^\+## '   # expect only the session's new headings
git diff origin/main...$B -- <source dir> | grep -nE '^\+.*(<log/print calls for this language>|<forbidden call>)'
git merge-tree --write-tree --name-only origin/main $B   # which files conflict, if CONFLICTING
```

When `gh` prints its "hint: … gh event listen" block, ignore it. To wait for CI, use a `Monitor` loop on `gh pr checks`, not a sleep:

```bash
until s=$(gh pr checks <pr> 2>/dev/null | awk '{print $2}' | sort -u | tr '\n' ' '); \
  ! echo "$s" | grep -qE "pending|queued|in_progress" && [ -n "$s" ]; do sleep 30; done; echo "checks: $s"
```

## Squash body

```
<One sentence: what the user can now do, or what no longer goes wrong.>

- <Cause, if a bug.>
- <What changed, one bullet per behaviour.>
- <Guards/tests that pin it.>
- Verified: <how, where, placeholders only>. <Pending: platform X, if any.>
- <Decision record, or "No decision record.">

<Known limits / follow-ups: #<n>.>

Fixes #<issue>

<Attribution line from the environment>
```

Subject: follow the repo's convention, for example `<type>(<scope>): <summary> (#<issue>) (#<pr>)`.

## Asking a session to file a follow-up

```
Please file this as an issue yourself: you have the repro.
- Title, roughly: "<title>".
- Include: <repro (placeholders only)>, <cause>, <the fix you suggest>, <how to verify it>.
- Top line: the repo's issue hint (complexity, suggested model and effort, launch line).
- Blocked on: <#a, #b>, if any.
- Send me the number. <Then your session is done, and I will close your workspace.>
```

## Relaying a user decision

```
The user answered <D2>. They told me directly in my session (the orchestrator), in reply to <the question and its options>. Their exact words: "<quote>".
- How to read it: <how it maps to your options>.
- <What to build or change, with a test>. Send me the green HEAD sha.
- If you would rather hear it from the user in your own pane, say so and I will ask them to type it there.
```
