# MVP seguro para demonstração (v0.1.0): avanço

Onde fica o **avanço** do plano: [total](#avanço-total), [por dia](#avanço-por-dia) e [por fase](#avanço-por-fase). Os
números não nascem aqui: saem do status dos itens no [MVP.md](MVP.md), das revisões no
[MVP-HISTORY.md](MVP-HISTORY.md) e das pendências no [MVP-PENDING.md](MVP-PENDING.md). O `count_progress.py`, do skill
`regras-de-projeto`, conta tudo de lá e grava aqui o Avanço total e as linhas do dia. Se divergirem, vale a contagem do
script. O que cada coluna quer dizer: skill `regras-de-projeto`, references/rules/counting.md; o modelo deste arquivo:
references/documents.md, seção 8.

## Avanço total

Retrato do plano inteiro **hoje**, por fase. Diferente do Avanço por dia, esta tabela é **reescrita** depois de
cada implementação.

Atualizado em: **25/12/2026**.

| Fase | Itens | Feitos | Pendentes | Bloqueados | Adiados | Cancelados | % resolvido |
|---|---|---|---|---|---|---|---|
| F1 — Segurança do paciente | 6 | 0 | 6 | 0 | 0 | 0 | 0% |
| F2 — Publicação e mapa | 5 | 0 | 5 | 0 | 0 | 0 | 0% |
| F3 — Posição real | 4 | 0 | 4 | 0 | 0 | 0 | 0% |
| F4 — Triagem única | 3 | 0 | 2 | 1 | 0 | 0 | 0% |
| F5 — Código no padrão | 6 | 0 | 6 | 0 | 0 | 0 | 0% |
| F6 — Fechamento | 3 | 0 | 3 | 0 | 0 | 0 | 0% |
| **Total** | **27** | 0 | 26 | 1 | 0 | 0 | **0%** |

| Outros indicadores | Total | Resolvidos | % |
|---|---|---|---|
| Pendências do MVP-PENDING.md | 23 | 0 | 0% |
| Pontos em aberto do MVP-PENDING.md (restantes) | 3 | — | — |

## Avanço por dia

Uma linha por dia de trabalho; dia sem sessão fica sem linha. A primeira nasce com o plano, como ponto de partida; depois, a
primeira implementação do dia acrescenta a linha, e as seguintes a atualizam. As linhas antigas não mudam. Entre parênteses,
a variação em relação à linha anterior. Mede **itens**, não esforço.

| Data | Feitos | Pendentes | Bloqueados | Adiados | Cancelados | Total | Em aberto | % resolvido | Fases prontas | Pendências | Revisões |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 25/12/2026 | 0 | 26 | 1 | 0 | 0 | 27 | 27 | 0% | 0/6 | 0/23 | 0 |

## Avanço por fase

Os itens resolvidos de cada fase no fim do dia, sobre o total dela: `28/33`. Entre parênteses, o que a fase espera quando
nada dela dá para fazer agora: `(adiado)`, o que ficou para depois, ou `(bloqueado)`, uma decisão ou outro item.

| Dia | F1 | F2 | F3 | F4 | F5 | F6 |
|---|---|---|---|---|---|---|
| 25/12/2026 | 0/6 | 0/5 | 0/4 | 0/3 | 0/6 | 0/3 |

## Planilha

Os mesmos números, com gráficos: [`MVP-PROGRESS.xlsx`](MVP-PROGRESS.xlsx). Só muda quando o usuário pede (skill
`regras-de-projeto`, references/rules/spreadsheet.md).
