# Documentos do GestFlux

Mapa do projeto: os dados do projeto, em que arquivo e seção está cada assunto, e o que cada arquivo tem. Este
arquivo não tem regras: as de trabalho estão no skill `regras-de-projeto`, e as do projeto, nos
documentos listados. As instruções para agentes de IA estão no [AGENTS.md](../AGENTS.md).

## Dados do projeto

Os valores deste projeto para as variáveis das regras do skill.

| Dado | Valor |
|---|---|
| Pasta dos documentos (`<DOCS>`) | `docs/` |
| Arquitetura (`<ARCHITECTURE>`) | `ARCHITECTURE.md` |
| Convenções (`<CONVENTIONS>`) | `CONVENTIONS.md` |
| Comando do Python (`<PY>`) | `py` |
| Idioma | Português |
| Fonte da versão | `package.json` |
| Workflow de lançamento | nenhum |

## Onde está cada assunto

| Para | Leia | Existe? |
|---|---|---|
| Começar, retomar ou encerrar uma sessão; propor, implementar e registrar um item; commit; planos | O skill `regras-de-projeto` (pré-requisito, no [AGENTS.md](../AGENTS.md)) | Sim |
| Visão para quem usa o sistema e histórico de versões lançadas | [README.md](../README.md) e [CHANGELOG.md](../CHANGELOG.md) | Sim |
| Regras de trabalho próprias deste projeto (opcional) | [CUSTOM-RULES.md](CUSTOM-RULES.md) | Sim |
| Validar um item | "Validação", nos "Dados do plano" de cada plano (veja [Planos](#planos)) | Sim |
| Mexer em `src/domain` | [ARCHITECTURE.md, 2](ARCHITECTURE.md#2-domain) (checklist: 2.4) | Sim |
| Mexer em `src/application` | [ARCHITECTURE.md, 3](ARCHITECTURE.md#3-application) (checklist: 3.4) | Sim |
| Mexer em `src/infrastructure` | [ARCHITECTURE.md, 4](ARCHITECTURE.md#4-infrastructure) (checklist: 4.4) | Sim |
| Mexer em `src/presentation` | [ARCHITECTURE.md, 5](ARCHITECTURE.md#5-presentation) (checklist: 5.5) | Sim |
| Mexer em `src/app` e rotas | [ARCHITECTURE.md, 6](ARCHITECTURE.md#6-app) (checklist: 6.2) | Sim |
| Mexer em `src/shared` | [ARCHITECTURE.md, 7](ARCHITECTURE.md#7-shared) (checklist: 7.2) | Sim |
| Idioma, nomes e estilo | [CONVENTIONS.md, 1 a 3](CONVENTIONS.md#1-idioma) | Sim |
| Build, lint e lançamento | [CONVENTIONS.md, 5 e 6](CONVENTIONS.md#5-build-e-testes) | Sim |
| Regras de teste automatizado | `TESTING.md` | Não |
| Regras de negócio: triagem, emergência e lotação | [BUSINESS-RULES.md](BUSINESS-RULES.md) | Sim |
| O que falta, onde paramos, decisões e avanço de cada plano | `<PLAN>.md`, `<PLAN>-LOG.md`, `<PLAN>-HISTORY.md` e `<PLAN>-PROGRESS.md` (veja [Planos](#planos)) | Sim |
| Trabalho fora dos planos, decisões gerais e "Ao retomar" geral | [LOG.md](LOG.md) e [HISTORY.md](HISTORY.md) | Sim |
| Desvios conhecidos e pontos em aberto de um plano | `<PLAN>-PENDING.md` de cada plano (veja [Planos](#planos)) | Sim |
| Pendências gerais e pontos em aberto | [PENDING.md](PENDING.md) | Sim |
| O que vem depois (versões futuras e ideias sem versão) | [ROADMAP.md](ROADMAP.md) | Sim |
| Avanço do projeto inteiro | [PROGRESS.md](PROGRESS.md) | Sim |
| Painel em planilha do projeto inteiro (opcional) | [PROGRESS.xlsx](PROGRESS.xlsx) | Sim |
| Painel em planilha de um plano (opcional) | `<PLAN>-PROGRESS.xlsx` de cada plano (veja [Planos](#planos)) | Sim |

## Planos

| Plano | Objetivo | Status |
|---|---|---|
| [MVP](plans/MVP/MVP.md) | MVP seguro para demonstração (v0.1.0) | Ativo desde 25/12/2026 |

## Raiz

| Arquivo | O que tem | Quando ler |
|---|---|---|
| [README.md](../README.md) | O que é o sistema, como instalar e usar, para quem usa | Para conhecer o sistema |
| [CHANGELOG.md](../CHANGELOG.md) | O que mudou em cada versão | Ao preparar ou consultar uma versão |
| [AGENTS.md](../AGENTS.md) | Instruções para agentes de IA: o pré-requisito (o skill), o ponteiro para este índice e as regras essenciais | Antes de qualquer mudança |
| [_regras/](../_regras/) | Desenho do fluxo de branches e modelo de pastas, anteriores a este padrão | Como referência; vale o que está em `docs/` e no skill |

## Comuns

| Arquivo | O que tem | Quando ler |
|---|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Padrão alvo da arquitetura: camadas, decisões deliberadas, checklists | Antes de mexer no código de uma camada |
| [CONVENTIONS.md](CONVENTIONS.md) | Convenções da stack: idioma, nomes, estilo, build, testes e lançamento | Antes de escrever ou revisar código |
| [ROADMAP.md](ROADMAP.md) | Versões futuras e ideias sem versão, com o que já foi decidido de cada uma | Antes de propor uma funcionalidade nova ou ao abrir um plano |
| [HISTORY.md](HISTORY.md) | O trabalho fora dos planos e as decisões que não dependem de nenhum plano | Para saber por que algo é como é, fora dos planos |
| [LOG.md](LOG.md) | Uma entrada por sessão que teve trabalho fora dos planos, com o "Ao retomar" | Ao começar ou retomar uma sessão |
| [PENDING.md](PENDING.md) | Pendências e pontos em aberto que não são de nenhum plano | Ao tocar o assunto de uma pendência |
| [BUSINESS-RULES.md](BUSINESS-RULES.md) | Regras de negócio que valem sempre | Antes de propor ou mudar uma regra do sistema |
| [CUSTOM-RULES.md](CUSTOM-RULES.md) | Regras de trabalho próprias do projeto (prevalecem sobre o skill; opcional) | Antes de qualquer trabalho, no início de toda sessão |
| [PROGRESS.md](PROGRESS.md) | Avanço do projeto inteiro: todos os planos e o registro geral, com a linha do dia | No fim da sessão |
| [PROGRESS.xlsx](PROGRESS.xlsx) | Painel com gráficos do projeto inteiro (opcional) | Só quando o usuário pedir |

## Plano MVP: MVP seguro para demonstração (v0.1.0)

Pasta [plans/MVP/](plans/MVP/).

| Arquivo | O que tem | Quando ler |
|---|---|---|
| [MVP.md](plans/MVP/MVP.md) | Dados do plano, fases e status dos itens | Ao escolher ou propor um item |
| [MVP-PENDING.md](plans/MVP/MVP-PENDING.md) | Pendências e pontos em aberto | Ao tocar código legado ou decidir um ponto |
| [MVP-HISTORY.md](plans/MVP/MVP-HISTORY.md) | O que mudou em cada item concluído, com as decisões | Para saber por que algo é como é |
| [MVP-LOG.md](plans/MVP/MVP-LOG.md) | Uma entrada por sessão, com o "Ao retomar" | Ao começar ou retomar uma sessão |
| [MVP-PROGRESS.md](plans/MVP/MVP-PROGRESS.md) | Avanço total, por dia e por fase | Depois de cada implementação |
| [MVP-PROGRESS.xlsx](plans/MVP/MVP-PROGRESS.xlsx) | Painel com gráficos (opcional) | Só quando o usuário pedir |
