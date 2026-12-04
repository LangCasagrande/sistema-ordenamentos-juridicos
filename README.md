# Sistema de Ordenamentos Jurídicos — fase alfa

**Skill para o Claude, voltada ao sistema jurídico brasileiro: estudos e trabalhos acadêmicos.**

Autor: **João Lang Casagrande** · Versão atual: **0.5.0-alfa** · © 2026 — todos os direitos reservados ([LICENSE.md](LICENSE.md))

---

## O que a skill faz

Resolve estudos, trabalhos acadêmicos, casos práticos e dúvidas jurídicas em até **três instâncias independentes**, como no sistema judicial:

1. **1ª instância**: uma decisão inicial, suficiente para tarefas simples.
2. **2ª instância**: um revisor independente confere e corrige o trabalho, para tarefas médias.
3. **3ª instância**: um julgador final decide as divergências, para tarefas complexas, teses em conflito ou dúvidas.

A skill mede a dificuldade de cada pedido e escolhe até onde ele precisa subir.

Toda a skill segue a **Regra absoluta**. Ela usa só a Constituição Federal e a legislação federal brasileira e não inventa leis, súmulas, julgados nem citações. Confere as fontes oficiais (Planalto, STF, STJ) e marca de forma explícita qualquer interpretação nova ou ponto não verificado.

## Como instalar (uso pessoal, nos termos da licença)

- **Claude (app ou site):** em Configurações → Skills, envie o arquivo `SKILL.md` que está na pasta `sistema-ordenamentos-juridicos-alfa-estudos-trabalhos-academicos/`.
- **Claude Code:** copie essa pasta para `~/.claude/skills/`. O nome da pasta deve continuar igual.

## Edições

| Edição | Para quem | Onde está |
|---|---|---|
| **Estudos e trabalhos acadêmicos** (0.5.0-alfa) | estudantes: trabalhos, provas, casos práticos, modo estudo | `sistema-ordenamentos-juridicos-alfa-estudos-trabalhos-academicos/` (skill) |
| **Escritório Corporativo** (0.3.1-alfa) | escritórios e departamentos jurídicos: pareceres, contratos, peças, consultas | `plugins/ordenamentos-juridicos-escritorio/` (plugin) — veja o [README do plugin](plugins/ordenamentos-juridicos-escritorio/README.md) |

Para instalar o plugin no Claude Code:

```
/plugin marketplace add LangCasagrande/sistema-ordenamentos-juridicos
/plugin install ordenamentos-juridicos-escritorio@sistema-ordenamentos-juridicos
```

## Como contribuir

Leia o [CONTRIBUTING.md](CONTRIBUTING.md) antes de testar ou propor melhorias. Resumo:
- relate erros pelas *issues*, principalmente citação inventada, lei desatualizada ou instância mal escolhida;
- proponha mudanças por *pull request*;
- só o autor aprova o que entra;
- **qualquer tentativa de sabotagem é proibida** (seção 3 da licença).

## Aviso

Projeto em **fase alfa**. A skill não substitui advogado nem a conferência pessoal das fontes oficiais.
