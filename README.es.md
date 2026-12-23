<div align="center">

# LeanForge

**Hace que los agentes de programación entreguen el cambio más pequeño que sea completo, seguro y legible.**

[![CI](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml/badge.svg)](https://github.com/ludotexe/leanforge/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [日本語](README.ja.md)

</div>

## Las dos skills

- **[`leanforge`](skills/leanforge/SKILL.md)** guía el cambio: mapea el impacto, elige el camino más corto, mantiene las reglas de seguridad, verifica y termina diciendo qué quedó fuera y qué podría salir mal.
- **[`leanforge-pr`](skills/leanforge-pr/SKILL.md)** lleva una tarea hasta el pull request, en un worktree aparte, con pruebas y una revisión independiente. Necesita `git` y `gh` autenticado.

## Instalación

```bash
git clone https://github.com/ludotexe/leanforge.git
mkdir -p ~/.claude/skills   # o ~/.agents/skills
cp -r leanforge/skills/* ~/.claude/skills/
```

## Pruébalo

| Tú dices | Tú recibes |
| --- | --- |
| `corrige el error de redirección del login` | El cambio seguro más pequeño y, al final, `Skipped / Unchecked` y `Risks` |
| `leanforge review` | Hallazgos por gravedad, cada uno con un caso en que falla |
| `leanforge audit` | Las rutas de riesgo del repositorio, revisadas primero |
| `leanforge debt` | Todos los comentarios `tradeoff:` que quedan en el código |
| `/leanforge-pr` | Un pull request revisado, abierto para que tú hagas el merge |

Hay tres niveles: `light`, `standard` (predeterminado) y `strict`, que cuestiona el alcance antes de escribir código. `leanforge` sigue activo en la sesión hasta que digas `disable leanforge` o `normal mode`.

`leanforge-pr` solo se ejecuta cuando lo llamas, pregunta antes del push, revisa hasta 5 rondas y nunca hace el merge.

**No sirve para:** grandes rediseños especulativos ni abstracciones que nadie pidió.

## CI

[El workflow](.github/workflows/ci.yml) comprueba, en cada push y pull request, que cada `SKILL.md` tenga `name` y `description`.

## Licencia y autor

[Licencia MIT](LICENSE). Creado por [@ludotexe](https://github.com/ludotexe) (Lucas Ribeiro Batista).

[Más proyectos](https://github.com/ludotexe)
