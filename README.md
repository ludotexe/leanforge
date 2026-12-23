<div align="center">

# LeanForge

**Makes AI coding agents deliver the smallest change that is complete, safe and readable.**

[![CI](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## The two skills

- **[`leanforge`](skills/leanforge/SKILL.md)** guides the change: map the impact, choose the shortest path, keep the safety rules, verify, and close by saying what was skipped and what could go wrong.
- **[`leanforge-pr`](skills/leanforge-pr/SKILL.md)** takes a task all the way to a pull request, in a separate worktree, with tests and an independent review. It needs `git` and an authenticated `gh`.

## Install

```bash
git clone https://github.com/ludotexe/leanforge.git
mkdir -p ~/.claude/skills   # or ~/.agents/skills
cp -r leanforge/skills/* ~/.claude/skills/
```

## Try it

| You say | You get |
| --- | --- |
| `fix the login redirect bug` | The smallest safe change, then `Skipped / Unchecked` and `Risks` |
| `leanforge review` | Ranked findings, each with a case where it fails |
| `leanforge audit` | The risky paths of the repository, checked first |
| `leanforge debt` | Every `tradeoff:` comment left in the code |
| `/leanforge-pr` | A reviewed pull request, left open for you to merge |

There are three levels: `light`, `standard` (default) and `strict`, which questions the scope before writing code. `leanforge` stays active in the session until you say `disable leanforge` or `normal mode`.

`leanforge-pr` runs only when you call it, asks before pushing, reviews for at most 5 rounds and never merges.

**Not for:** large speculative redesigns or abstractions nobody asked for.

## CI

[The workflow](.github/workflows/ci.yml) checks on every push and pull request that each `SKILL.md` has a `name` and a `description`.

## License and author

[MIT License](LICENSE). Created by [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[More projects](https://github.com/ludotexe)
