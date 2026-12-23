<div align="center">

# LeanForge

**AI コーディングエージェントに、完全で安全かつ読みやすい、最小限の変更を書かせます。**

[![CI](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## 2 つのスキル

- **[`leanforge`](skills/leanforge/SKILL.md)** は変更の進め方を導きます。影響範囲を調べ、最短の方法を選び、安全のための規則を守り、検証します。最後に、省いたことと起こり得る問題を報告します。
- **[`leanforge-pr`](skills/leanforge-pr/SKILL.md)** は、作業をプルリクエストまで進めます。独立した worktree を使い、テストと第三者視点のレビューを行います。`git` と認証済みの `gh` が必要です。

## インストール

```bash
git clone https://github.com/ludotexe/leanforge.git
mkdir -p ~/.claude/skills   # または ~/.agents/skills
cp -r leanforge/skills/* ~/.claude/skills/
```

## 試してみる

| 依頼の例 | 得られるもの |
| --- | --- |
| `ログイン後のリダイレクトのバグを直して` | 安全で最小限の変更と、最後に `Skipped / Unchecked` と `Risks` |
| `leanforge review` | 重要度順の指摘（それぞれ失敗する具体例つき） |
| `leanforge audit` | リポジトリ内のリスクの高い経路を優先した点検 |
| `leanforge debt` | コードに残された `tradeoff:` コメントの一覧 |
| `/leanforge-pr` | レビュー済みで、マージを待つプルリクエスト |

レベルは `light`、`standard`（既定）、`strict` の 3 つです。`strict` では、コードを書く前に作業範囲を問い直します。`leanforge` は、`disable leanforge` または `normal mode` と伝えるまで、そのセッションで有効です。

`leanforge-pr` は呼び出したときだけ動き、プッシュの前に確認します。レビューは最大 5 回で、マージは行いません。

**向いていないもの:** 推測に基づく大規模な再設計や、誰も求めていない抽象化。

## CI

[ワークフロー](.github/workflows/ci.yml)は、プッシュとプルリクエストのたびに、各 `SKILL.md` に `name` と `description` があることを確認します。

## ライセンスと作者

[MIT ライセンス](LICENSE)。作者: [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista)。

[ほかのプロジェクト](https://github.com/ludotexe)
