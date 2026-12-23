---
name: leanforge-pr
description: >
  End-to-end task-to-PR workflow using LeanForge principles: creates an isolated
  git worktree and feature branch, implements the minimal safe change, runs tests
  and linters, opens a GitHub PR via gh CLI, and runs an independent review loop
  until clean. Pushes and posts on GitHub, so invoke only when explicitly
  requested by the user.
disable-model-invocation: true
author: "ludotexe (Lucas Ribeiro Batista)"
license: MIT
---

# LeanForge PR

Take one task from request to a clean, reviewed GitHub Pull Request and leave it open for the user to merge. Requires `git`, a GitHub remote, and an authenticated `gh` CLI.

## 1. Confirm Scope & Plan
- Verify prerequisites first: run `gh auth status` and confirm a GitHub remote before creating a worktree. If unauthenticated, stop and ask the user to run `gh auth login`.
- If given a ticket/issue URL or ID, fetch it (`gh issue view <n> --comments` or via available connector). If given a PR link, continue that PR's branch instead of opening a new one.
- Restate the task in 1–2 sentences and state the plan (branch/worktree, implementation, tests, push, PR creation, and review). Wait for explicit user confirmation before pushing or posting on GitHub.

## 2. Isolated Workspace
- Reuse the current checkout if it is already a linked worktree; otherwise create a new worktree and feature branch (`feat/<slug>` or `fix/<slug>`, following repo conventions) from the up-to-date default branch.

## 3. Implement & Verify
- Apply the **LeanForge** 4-phase protocol (blast-radius mapping, minimal-path selection, non-negotiable invariants).
- Run the repository's test suite and linters; gate on exit code 0.
- Commit, push, and open the PR with `gh pr create --body-file <tmp-file>` (remove the temporary file right after), summarizing what changed, why, and observed test results.

## 4. Independent Review Loop
- Launch a fresh subagent (without prior conversation context) to run a **LeanForge `review`** on the PR diff and its callers.
- Track rejected findings with their rationale in a `decisions` list and pass them to subsequent review rounds so they are not re-raised without new evidence.
- Fix valid **Must fix** / **Should fix** findings, re-run tests, and push updates until no blocking findings remain (max 5 rounds). Report any deferred items or risks in the final summary.
