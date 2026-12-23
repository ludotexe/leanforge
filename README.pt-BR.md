<div align="center">

# LeanForge

**Faz agentes de programação entregarem a menor mudança que seja completa, segura e legível.**

[![CI](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## As duas skills

- **[`leanforge`](skills/leanforge/SKILL.md)** conduz a mudança: mapeia o impacto, escolhe o caminho mais curto, mantém as regras de segurança, verifica e termina dizendo o que ficou de fora e o que pode dar errado.
- **[`leanforge-pr`](skills/leanforge-pr/SKILL.md)** leva uma tarefa até o pull request, num worktree separado, com testes e revisão independente. Precisa de `git` e do `gh` autenticado.

## Instalação

```bash
git clone https://github.com/ludotexe/leanforge.git
mkdir -p ~/.claude/skills   # ou ~/.agents/skills
cp -r leanforge/skills/* ~/.claude/skills/
```

## Experimente

| Você diz | Você recebe |
| --- | --- |
| `corrija o bug de redirecionamento do login` | A menor mudança segura e, no fim, `Skipped / Unchecked` e `Risks` |
| `leanforge review` | Problemas em ordem de gravidade, cada um com um caso em que falha |
| `leanforge audit` | Os caminhos de risco do repositório, verificados primeiro |
| `leanforge debt` | Todos os comentários `tradeoff:` deixados no código |
| `/leanforge-pr` | Um pull request revisado, aberto para você fazer o merge |

Há três níveis: `light`, `standard` (padrão) e `strict`, que questiona o escopo antes de escrever código. O `leanforge` fica ativo na sessão até você dizer `disable leanforge` ou `normal mode`.

O `leanforge-pr` só roda quando você chama, pergunta antes do push, revisa em até 5 rodadas e nunca faz o merge.

**Não serve para:** grandes reformas especulativas ou abstrações que ninguém pediu.

## CI

[O workflow](.github/workflows/ci.yml) confere, a cada push e pull request, se cada `SKILL.md` tem `name` e `description`.

## Licença e autor

[Licença MIT](LICENSE). Criado por [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[Mais projetos](https://github.com/ludotexe)
