# Regras customizadas do GestFlux

Regras de trabalho próprias deste projeto: as que divergem do skill `regras-de-projeto` e as que ele não prevê. **Aqui,
vale o projeto** (prevalece sobre o skill). As decisões completas e as alternativas descartadas ficam no
[HISTORY.md](HISTORY.md) (ou no `<PLAN>-HISTORY.md` do plano correspondente). Modelo e regras: skill
`regras-de-projeto`, references/documents.md, seção 14, e references/rules/conduct.md.

- Regra nova, alteração ou revogação só com decisão explícita do usuário, com data. Se ela diverge do skill, a IA
  consulta antes o motivo da regra original e explica o impacto prático da divergência.
- Este arquivo é **só acrescentado**: regra revogada é riscada (`~~texto~~`) com a data e o link para o `HISTORY`/`LOG`
  que a revogou, sem apagar a linha.
- Toda entrada aponta para o `HISTORY`/`LOG` que a criou **e** para toda entrada que a alterou ou excepcionou (seja
  ajuste permanente ou pontual).

| Regra do skill | O que vale neste projeto | Decisão | Histórico / Log |
|---|---|---|---|
| `CLAUDE.md` versionado, com `@AGENTS.md` (repository.md, seção 1) | Os arquivos do Claude (`CLAUDE.md`, `CLAUDE.local.md` e `.claude/`) ficam fora do git. Quem usa o Claude Code cria no próprio computador um `CLAUDE.md` com a linha `@AGENTS.md` | Decisão do usuário em 25/12/2026 | [HISTORY.md](HISTORY.md#arquivos-do-claude-fora-do-repositório-25122026) |
