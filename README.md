<div align="center">

# LeanForge

**Pragmatic minimal-diff software engineering skills for AI coding agents.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-2-0ea5e9.svg)](#included-skills)

</div>

---

## Overview

LeanForge enforces **minimum total complexity**: the smallest complete, safe, and immediately readable diff that solves a task end-to-end without speculative abstractions or bloat.

### Included Skills

- **`leanforge`** ([`skills/leanforge/SKILL.md`](skills/leanforge/SKILL.md))
  - **4-Phase Execution Protocol:** Impact & blast-radius mapping → Minimal-path selection → Non-negotiable safety/verification invariants → Structured closing report (`Skipped / Unchecked` & `Risks`).
  - **Modes:** `light`, `standard` (default), and `strict` (challenges premature scope before coding).
  - **Read-Only Protocols:** `review` (ranked findings with concrete failure cases), `audit` (trust boundaries and high-risk paths), and `debt` (surfaces `tradeoff:` markers).
- **`leanforge-pr`** ([`skills/leanforge-pr/SKILL.md`](skills/leanforge-pr/SKILL.md))
  - End-to-end task-to-PR workflow using an isolated `git worktree` and feature branch, test/linter gating, `gh pr create`, and an independent fresh-subagent `leanforge review` loop.

## Quickstart

Copy or symlink the skills into your agent's global or project skills directory:

```bash
# Global install (example for ~/.agents/skills)
mkdir -p ~/.agents/skills
cp -r skills/leanforge ~/.agents/skills/leanforge
cp -r skills/leanforge-pr ~/.agents/skills/leanforge-pr
```

Trigger in chat:

- **Coding / Bug-fixing:** `/leanforge` (or ask for `leanforge strict` / `leanforge light`)
- **Read-only checks:** `leanforge review`, `leanforge audit`, or `leanforge debt`
- **Full PR workflow:** `/leanforge-pr` (requires `git` and authenticated `gh` CLI)

## CI Validation

The GitHub Actions workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on every `push` and `pull_request` to verify that all `skills/*/SKILL.md` files are non-empty and contain valid frontmatter (`name` and `description`).

## License & Author

Released under the [MIT License](LICENSE).

Created by [@ludotexe](https://github.com/ludotexe).
