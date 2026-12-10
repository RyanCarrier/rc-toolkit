---
description: Draft and open a new GitHub issue in the current repo
model: opus
argument-hint: [short description]
allowed-tools: Bash(gh issue create:*), Bash(gh issue view:*), Bash(gh repo view:*), Bash(gh label list:*), Bash(git rev-parse:*), Bash(git log:*), Bash(git diff:*), Read, Write, Grep, Glob, AskUserQuestion
---

# Create GitHub Issue

Draft a new GitHub issue for the current repository, confirm with the user, then file it via `gh`.

## Seed description

`$ARGUMENTS`

## Current State

**Repository:**
!`gh repo view --json nameWithOwner,defaultBranchRef,url`

**Current branch:**
!`git rev-parse --abbrev-ref HEAD`

**Recent commits:**
!`git log --oneline -5`

**Available labels:**
!`gh label list --limit 50`

## Instructions

Work through these steps **sequentially** — each step builds on the previous one. Do not parallelize.

1. **Establish the seed.** If `$ARGUMENTS` above is empty, use `AskUserQuestion` to collect a one-line summary and any reproduction details before going further. If it is present, treat it as the starting point for the draft.

2. **Ground the issue in real code.** When the seed references behavior in this repo, use `Read`, `Grep`, and `Glob` to find the relevant files, symbols, and line numbers. Include these in the draft so the issue is actionable — do not invent file paths.

3. **Draft the issue.** Produce:
   - **Title:** under 70 characters, imperative mood, no trailing punctuation.
   - **Body (markdown):** sections in this order:
     - `## Summary` — one short paragraph describing the problem or request.
     - `## Context` — what you observed in the code / recent commits / CI, with file paths and line numbers where applicable.
     - `## Proposed outcome` — acceptance criteria as a bulleted checklist.
     - `## Notes` *(optional)* — anything the reporter should know (related issues, workarounds, out-of-scope items).
   - **Labels:** choose the labels yourself from the **Available labels** list above, based on what the issue is (e.g. bug vs. enhancement vs. documentation) and the label descriptions. Pick only labels that clearly fit; zero labels is fine. Never invent labels that are not in the list.

4. **Show the draft and confirm.** Print the full title, the chosen labels, and the body back to the user, then use `AskUserQuestion` to ask a single question: should the issue be submitted as drafted? Offer two options — **Submit as drafted** and **Request edits**. Do not ask about labels or assignees separately; labels are your call and the issue is never assigned to anyone.
   - If the user requests edits (or answers with free-text changes, including label changes), apply them, show the revised draft, and ask the same single question again.

5. **Write the body to a temp file.** Only after the user chooses **Submit as drafted**, use the `Write` tool to write the approved markdown body to `/tmp/rc-create-issue-body.md`. Do not use `cat` heredocs or nested command substitutions — the permission allowlist deliberately does not include `cat`, and `--body-file` keeps the command simple.

6. **Create the issue.** Run the command as a single `gh issue create` invocation (no pipes, no `$()`, no `&&` chains):

   ```bash
   gh issue create --title "<approved title>" --body-file /tmp/rc-create-issue-body.md [--label "<label>"]...
   ```

   Never pass `--assignee` — issues are created unassigned.

7. **Report the result.** Print the issue URL returned by `gh issue create` so the user can click through to it. The temp file at `/tmp/rc-create-issue-body.md` can be left in place — it will be overwritten on the next run.

## Scope

This command **only** drafts and creates an issue. Do not edit files, create branches, push code, or open PRs — those belong to other commands in this toolkit.
