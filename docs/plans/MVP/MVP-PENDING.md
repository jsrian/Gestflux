# MVP seguro para demonstração (v0.1.0): pendências e pontos em aberto

Desvios conhecidos do padrão e decisões ainda não tomadas. O padrão está no [ARCHITECTURE.md](../../ARCHITECTURE.md) e
no [CONVENTIONS.md](../../CONVENTIONS.md); os itens que resolvem cada pendência, no [MVP.md](MVP.md) (coluna P).
Modelo e regras: skill `regras-de-projeto`, references/documents.md, seção 4, e references/rules/record.md.

## Pendências

Desvios conhecidos do padrão. **Não copie estes padrões.** Ao tocar num arquivo, o trecho alterado segue o
padrão; migrar o resto só com confirmação. Quem preenche as duas últimas colunas e passa a linha para "Resolvidas" é o
`count_progress.py --update`, pelo status dos itens.

### Abertas

| Nº | Local | Problema | Padrão correto | Itens que resolvem | Faltam |
|---|---|---|---|---|---|
| P01 | `Questionario.tsx`, `MapaHospitais.tsx` | A triagem envia `high` e `medium`, e o mapa espera `full` e `moderate`: o alerta nunca aparece | Um tipo de urgência no `domain`, usado nas duas telas | F1-01 | F1-01 |
| P02 | `MapaHospitais.tsx` | O alerta manda procurar o marcador verde, que é sorteado, e nenhuma tela cita o SAMU | Orientação segura e botão para ligar 192 | F1-02 | F1-02 |
| P03 | `HospitalCard.tsx`, `StatusCards.tsx`, `MapaHospitaisMap.tsx` | Lotação, fila, espera e especialidades simuladas aparecem como reais | Aviso de dado simulado na mesma tela | F1-03 | F1-03 |
| P04 | `HospitaisPerto.ts` | O caso de uso sorteia a lotação a cada busca, e ela muda ao arrastar o mapa | Fonte simulada na `infrastructure`, atrás de um contrato, com valor estável por hospital | F1-04 | F1-04 |
| P05 | `MapaApi.tsx`, `useHospitalMap.ts` | Falha na busca e área grande demais viram lista vazia, e a tela diz "Nenhum hospital encontrado" | Erro com causa clara, mostrado como falha | F1-05 | F1-05 |
| P06 | `useHospitalMap.ts` | O nome do hospital entra no balão por `innerHTML`; um nome malicioso no OpenStreetMap executa código | Texto externo por `textContent` | F1-06 | F1-06 |
| P07 | Raiz do projeto | `/mapa` e `/perguntas` dão 404 ao atualizar a página no site publicado | Redirecionamento das rotas para o `index.html` na Vercel | F2-01 | F2-01 |
| P08 | `useHospitalMap.ts` | O fundo do mapa da CARTO é usado sem chave | Chave no `.env`, com `.env.example` versionado | F2-02 | F2-02 |
| P09 | `index.css` | Os créditos do OpenStreetMap e da CARTO estão escondidos | Créditos visíveis no mapa | F2-03 | F2-03 |
| P10 | `.github/workflows/discord-notify.yml` | O arquivo tem marcas de conflito de merge e é inválido | Workflow válido | F2-04 | F2-04 |
| P11 | `package.json` | O `npm audit` aponta 19 alertas | Dependências atualizadas, sem alerta que afete o aplicativo | F2-05 | F2-05 |
| P12 | `useHospitalMap.ts`, `HospitalCard.tsx`, `HospitaisHeader.tsx` | A posição do usuário é fixa em Manaíra, repetida em três arquivos | Posição real, vinda de um lugar só | F3-01, F3-02 | F3-01, F3-02 |
| P13 | `MapaApi.tsx` | Busca só o que está visível na tela e só `amenity=hospital` | Busca por raio, incluindo UPAs | F3-03 | F3-03 |
| P14 | `HospitaisLista.tsx` | Ordena sempre pela fila simulada, inclusive em emergência | Em emergência, ordem por distância | F3-04 | F3-04 |
| P15 | `Questionario.tsx`, `PerformTriage.ts`, `TriageModal.tsx`, `triage.service.ts` | Quatro lugares com cortes de pontuação divergentes (15 e 6; 10 e 5, duas vezes; 6 e 3) | Uma função pura no `domain` | F4-01 | F4-01 |
| P16 | Projeto | A regra de triagem não tem teste automatizado | Regra coberta por testes | F4-02 | F4-02 |
| P17 | `questions.mock.ts` e regras de triagem | Perguntas e cortes sem referência clínica; dor insuportável com febre que não baixa dá urgência média | Perguntas e cortes revisados por um profissional de saúde | F4-03 | F4-03 |
| P18 | `useHospitalMap.ts`, `Questionario.tsx`, `TriageModal.tsx` | A `presentation` importa a `infrastructure` | Casos de uso montados na `app` | F5-01 | F5-01 |
| P19 | `App.tsx`, `TriageModal.tsx`, `QuestionCard.tsx`, `ResultCard.tsx`, `ProgressBar.tsx`, `PerformTriage.ts`, `triage.service.ts`, `hospitalService.ts` e arquivos vazios | Código sem uso | Só código em uso (conferir com o resultado do F4-01 antes de apagar) | F5-02 | F5-02 |
| P20 | `package.json`, `index.css` | Leaflet, React Leaflet, Headless UI e Heroicons sem uso; do Leaflet, só o CSS é importado | Só bibliotecas em uso | F5-03 | F5-03 |
| P21 | `MapaApi.tsx`, `badge.tsx`, `button.tsx` | 4 erros no lint | Lint sem erros | F5-04 | F5-04 |
| P22 | `src/shared/lib/utils.ts` | A `shared` importa um tipo do `domain`, e tem texto e cor de tela (`getStatusInfo`) | Função na `presentation` (ARCHITECTURE.md, 7.1) | F5-05 | F5-05 |
| P23 | `HospitaisPerto.ts`, `Questionario.tsx`, `Principal.tsx` e outros | Arquivo com nome diferente da classe ou do componente, imports com `../../` e `style` no lugar do Tailwind | CONVENTIONS.md, 2 e 3 | F5-06 | F5-06 |

### Resolvidas

| Nº | Local | Problema | Padrão correto | Itens que resolveram | Resolvida em |
|---|---|---|---|---|---|

## Pontos em aberto

Decisões ainda não tomadas. **Não implemente nenhuma delas por conta própria:** quando a tarefa chegar num
destes pontos, pergunte ao usuário e, depois da decisão, registre a regra no documento do assunto e tire o item daqui.

- Quem vai informar a lotação real dos hospitais, e por que manteria o dado atualizado (25/12/2026)
- O servidor público do Overpass continua sendo usado, ou o projeto passa para outra fonte (25/12/2026)
- Qual profissional de saúde revisa a triagem; bloqueia o F4-03 (25/12/2026)
