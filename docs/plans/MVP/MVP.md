# MVP seguro para demonstração (v0.1.0): andamento

Leva o MVP a um estado em que pode ser demonstrado sem risco de orientar mal um paciente. As regras de trabalho estão no
skill `regras-de-projeto`, a arquitetura no [ARCHITECTURE.md](../../ARCHITECTURE.md) e as convenções no
[CONVENTIONS.md](../../CONVENTIONS.md); aqui ficam **o que falta, em que ordem e o status de cada item**, com a decisão
resumida na linha do item. Os outros arquivos do plano estão nesta pasta e no [INDEX.md](../../INDEX.md).

Este arquivo, o MVP-HISTORY.md e o MVP-LOG.md são **só acrescentados**: itens, decisões e entradas não são
apagados.

## Dados do plano

Os valores deste plano para as variáveis das regras do skill.

| Dado | Valor |
|---|---|
| Prefixo (`<PLAN>`) | MVP |
| Objetivo (`<GOAL>`) | MVP seguro para demonstração (v0.1.0) |
| Início (`<START_DATE>`) | 25/12/2026 |
| Validação (`<VALIDATION>`) | `npm run build`, `npm run lint` e teste manual no navegador; testes automatizados conforme o `TESTING.md`, quando existir |
| Título do commit (`<COMMIT_PREFIX>`) | MVP |

## Marco de validação

Sondagem inicial, em 25/12/2026, no commit `dc6293b`: o build passa; o lint aponta 4 erros (F5-04); o `npm audit` aponta
19 alertas (F2-05); não há testes automatizados. Até o F5-04, um item não pode criar erro novo no lint.

## Avanço

O avanço fica no [MVP-PROGRESS.md](MVP-PROGRESS.md). Os números saem do status dos itens daqui: o
`count_progress.py`, do skill `regras-de-projeto`, conta e os grava lá.

---

Fases, itens e ordem aprovados pelo usuário em 25/12/2026.

## F1 — Segurança do paciente

Vem antes de tudo: são os pontos que podem levar alguém a uma decisão errada.

| ID | Item | P | Seção | Status | Decisão / observação |
|---|---|---|---|---|---|
| F1-01 | Fazer o alerta de emergência aparecer depois da triagem | P01 | 2.3 | Pendente | |
| F1-02 | Reescrever a orientação de emergência e incluir o botão "Ligar 192" | P02 | 5.4 | Pendente | |
| F1-03 | Avisar na tela que a lotação é simulada | P03 | 5.4 | Pendente | |
| F1-04 | Tirar o sorteio do caso de uso e manter a lotação simulada estável por hospital | P04 | 3.3 | Pendente | |
| F1-05 | Separar "falha na busca" de "nenhum hospital encontrado" | P05 | 4.3 | Pendente | |
| F1-06 | Mostrar o nome do hospital no balão do mapa como texto, não como HTML | P06 | 5.3 | Pendente | |

## F2 — Publicação e mapa

O F2-02 depende de uma chave gratuita criada pelo usuário na CARTO.

| ID | Item | P | Seção | Status | Decisão / observação |
|---|---|---|---|---|---|
| F2-01 | Corrigir o erro 404 ao atualizar `/mapa` e `/perguntas` | P07 | 6.2 | Pendente | |
| F2-02 | Usar uma chave no fundo do mapa da CARTO | P08 | 4.4 | Pendente | |
| F2-03 | Mostrar os créditos do mapa | P09 | 4.4 | Pendente | |
| F2-04 | Resolver o conflito de merge no aviso do Discord | P10 | — | Pendente | |
| F2-05 | Atualizar as dependências com alertas | P11 | — | Pendente | |

## F3 — Posição real

| ID | Item | P | Seção | Status | Decisão / observação |
|---|---|---|---|---|---|
| F3-01 | Pedir a localização e aceitar um endereço digitado | P12 | 5.4 | Pendente | |
| F3-02 | Calcular distância e rota a partir da posição real | P12 | 5.2 | Pendente | |
| F3-03 | Buscar por raio e incluir UPAs | P13 | 4.2 | Pendente | |
| F3-04 | Em emergência, ordenar por distância | P14 | 5.2 | Pendente | |

## F4 — Triagem única

| ID | Item | P | Seção | Status | Decisão / observação |
|---|---|---|---|---|---|
| F4-01 | Trocar as regras de pontuação divergentes por uma só, no `domain` | P15 | 2.3 | Pendente | |
| F4-02 | Cobrir a regra com testes | P16 | 2.3 | Pendente | |
| F4-03 | Revisar as perguntas e os cortes com um profissional de saúde | P17 | 2.3 | Bloqueado | Espera haver um profissional de saúde para a revisão (25/12/2026) |

## F5 — Código no padrão

Sem mudança no que o usuário vê.

| ID | Item | P | Seção | Status | Decisão / observação |
|---|---|---|---|---|---|
| F5-01 | Tirar da `presentation` os imports diretos da `infrastructure` | P18 | 5.2 | Pendente | |
| F5-02 | Remover o código sem uso e os arquivos vazios | P19 | — | Pendente | |
| F5-03 | Remover as bibliotecas sem uso | P20 | — | Pendente | |
| F5-04 | Zerar os erros do lint | P21 | — | Pendente | |
| F5-05 | Tirar da `shared` a dependência do `domain` | P22 | 7.1 | Pendente | Incluído na montagem, pela comparação do código com o padrão (decisão do usuário em 25/12/2026) |
| F5-06 | Ajustar nomes de arquivos, imports e estilos às convenções | P23 | — | Pendente | Incluído na montagem, pela comparação do código com o padrão (decisão do usuário em 25/12/2026) |

## F6 — Fechamento

| ID | Item | P | Seção | Status | Decisão / observação |
|---|---|---|---|---|---|
| F6-01 | Validação final (build, lint e testes); comparar com a sondagem inicial do Marco de validação | — | — | Pendente | |
| F6-02 | Montar o changelog da v0.1.0 a partir do MVP-HISTORY.md e do HISTORY.md geral | — | — | Pendente | |
| F6-03 | Nenhuma pendência em "Abertas" e nenhum ponto em aberto no MVP-PENDING.md, ou o destino de cada um decidido pelo usuário (rules/plans.md, "Encerrar um plano", no skill) | — | — | Pendente | |
