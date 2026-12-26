# Convenções do GestFlux

> Este documento descreve o padrão do projeto. Código que não o segue é legado: **não use como exemplo**.
> Andamento e desvios conhecidos: nos planos listados no [INDEX.md](INDEX.md) (os `<PLAN>-PENDING.md`).

Arquitetura em [ARCHITECTURE.md](ARCHITECTURE.md). As regras de código do padrão estão no skill
`regras-de-projeto` (references/rules/code.md).

---

## 1. Idioma

- Textos da tela, comentários, commits e documentos em português.
- Identificadores em inglês. Termo do negócio sem tradução natural fica em português, sem acento.

## 2. Nomes

| Tipo | Padrão | Exemplo |
|---|---|---|
| Componentes e páginas | `PascalCase`, com o arquivo de mesmo nome | `HospitalCard.tsx` |
| Classes e casos de uso | `PascalCase`, com o arquivo de mesmo nome | `FindNearbyHospitals.ts` |
| Contratos | `I` + `PascalCase` | `IHospitalRepository.ts` |
| Hooks | `use` + `PascalCase` | `useHospitalMap.ts` |
| Funções e variáveis | `camelCase` | `getDistance` |
| Constantes fixas do módulo | `MAIÚSCULAS_COM_SUBLINHADO` | `OVERPASS_API_URL` |
| Pastas | Minúsculas com hífen | `use-cases` |

## 3. Estilo e formatação

- Imports entre pastas pelo atalho `@/`; caminho relativo só dentro da mesma pasta.
- Tipos importados com `import type`.
- Estilo visual com classes do Tailwind. `style` só para valor calculado em tempo de execução.
- Sem `any`: resposta externa entra com tipo próprio ou `unknown`, e é conferida.
- Formatador automático: <!-- TODO: o projeto não usa nenhum; decidir se adota. -->

## 4. Visibilidade

- Exporte só o que outro arquivo usa.

## 5. Build e testes

| Comando | O que faz | Quando |
|---|---|---|
| `npm run dev` | Abre o aplicativo no computador | Durante o trabalho |
| `npm run build` | Confere os tipos e gera o site | Antes de concluir uma mudança |
| `npm run lint` | Confere as regras de código | Antes de concluir uma mudança |

Regras de teste automatizado: no `TESTING.md`, quando existir.

## 6. Lançamento

- A fonte da versão é o `package.json`, e não há workflow de lançamento ([INDEX.md](INDEX.md#dados-do-projeto)). O passo a
  passo está no skill `regras-de-projeto`, references/rules/versions-and-release.md.
- O site fica em <https://gestflux.vercel.app>.
  <!-- TODO: confirmar qual branch a Vercel publica. -->
