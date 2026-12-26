# Histórico geral

O que mudou fora dos planos e as decisões que não dependem de nenhum plano, com a data, a origem e as alternativas
descartadas. O que é de um plano fica no `<PLAN>-HISTORY.md` dele; onde paramos, no [LOG.md](LOG.md); as pendências
gerais, no [PENDING.md](PENDING.md). Este arquivo é **só acrescentado**, com a entrada mais recente primeiro. Modelo e
regras: skill `regras-de-projeto`, references/documents.md, seção 12, e references/rules/record.md.

## Histórico

### Arquivos do Claude fora do repositório (25/12/2026)
- **Origem:** pedido do usuário.
- **Alterado:** o `.gitignore` passou a ignorar `.claude/`, `CLAUDE.md` e `CLAUDE.local.md`. O `CLAUDE.md` continua no
  computador de quem o usa, e o `AGENTS.md` continua no repositório.
- **Removido:** `CLAUDE.md` do repositório.
- **Decisões do usuário:** não versionar os arquivos do Claude. O skill prevê o `CLAUDE.md` versionado, com `@AGENTS.md`;
  sem ele, quem clonar o projeto e usar o Claude Code precisa criar o arquivo.
- **Regras novas ou alteradas:** [CUSTOM-RULES.md](CUSTOM-RULES.md) (primeira regra).
- **Arquivos:** novo `docs/CUSTOM-RULES.md`; alterados `.gitignore` e `docs/INDEX.md`; retirado do git `CLAUDE.md`.

### Montagem do padrão de projetos (25/12/2026)
- **Origem:** pedido do usuário para aplicar o padrão do skill `regras-de-projeto` ao repositório.
- **Adicionado:** instruções para agentes de IA, changelog, modelo de PR, documentos de `docs/` e o plano
  [MVP](plans/MVP/MVP.md), com planilhas de avanço.
- **Alterado:** o README passou a ser escrito para quem usa o aplicativo e a avisar que a lotação é simulada e a
  localização é fixa. As funcionalidades futuras foram para o [ROADMAP.md](ROADMAP.md), e a tecnologia e a estrutura de
  pastas, para o [ARCHITECTURE.md](ARCHITECTURE.md). O `.gitignore` passou a ignorar o `.env`.
- **Decisões do usuário:** manter as camadas atuais e as convenções propostas; descartado o modelo DDD + N-Layered (é para
  sistema com persistência). Abrir já o plano MVP, na ordem proposta; descartado criar só os documentos comuns. Incluir no
  plano o F5-05 e o F5-06, achados ao comparar o código com o padrão. Criar as
  planilhas com gráficos; descartado deixá-las para depois.
- **Regras novas ou alteradas:** ARCHITECTURE.md e CONVENTIONS.md (primeira versão).
- **Arquivos:** novos `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `.github/copilot-instructions.md`,
  `.github/PULL_REQUEST_TEMPLATE/template.md` e a pasta `docs/`; alterados `README.md` e `.gitignore`.
