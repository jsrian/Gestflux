# Arquitetura do GestFlux

> Este documento descreve o padrão do projeto. Código que não o segue é legado: **não use como exemplo**.
> Andamento e desvios conhecidos: nos planos listados no [INDEX.md](INDEX.md) (os `<PLAN>-PENDING.md`).

Convenções de código em [CONVENTIONS.md](CONVENTIONS.md).

---

## 1. Visão geral

Aplicativo web só de interface, em React e TypeScript, montado com Vite e organizado em camadas (Clean Architecture). Não
tem servidor nem banco: os hospitais vêm do OpenStreetMap, pela API Overpass, e o mapa é desenhado com o OpenLayers.

```
app ──────────► presentation ──► application ──► domain
 │                                                 ▲
 └────────────► infrastructure ────────────────────┘
```

| Camada | Responsabilidade | Pode depender de |
|---|---|---|
| `src/domain` | Entidades, regras de triagem e contratos dos repositórios | Nenhuma outra |
| `src/application` | Casos de uso | `domain`, `shared` |
| `src/infrastructure` | OpenStreetMap e outras fontes de dados, inclusive as simuladas | `domain`, `shared` |
| `src/presentation` | Páginas, componentes, hooks e estilos | `application`, `domain`, `shared` |
| `src/app` | Entrada do aplicativo, rotas e montagem das dependências | Todas |
| `src/shared` | Funções sem regra de negócio | Nenhuma outra |

### Decisões deliberadas

Pontos que fogem do padrão clássico por escolha. **Não "corrija" estes pontos** sem decisão do usuário.

| Decisão | Motivo | Não faça |
|---|---|---|
| **Camadas atuais mantidas, sem DDD + N-Layered** (decisão do usuário em 25/12/2026) | Aquele modelo é para sistema com persistência, e o GestFlux é só interface. Volta a ser avaliado se o projeto ganhar servidor | Renomear as camadas ou criar `AppLayer` e `Interface` |

---

## 2. Domain

### 2.1 Estrutura

`entities/` (tipos do negócio), `repositories/` (contratos das fontes de dados) e `services/` (regras puras, como a
triagem).

### 2.2 Regras de dependência

- Não importa nenhuma outra camada, nem React, OpenLayers ou outra biblioteca de interface.
- Coordenadas e áreas usam tipos próprios (`BoundingBox`), e não os do OpenLayers.

### 2.3 Regras de negócio

- Cada regra existe num lugar só. A classificação da triagem é uma função pura: recebe as respostas e devolve o nível de
  urgência, sem ler tela, URL ou rede.
- Os nomes dos níveis são tipos do domínio. Urgência do paciente e lotação do hospital são conceitos diferentes, com
  tipos diferentes.

### 2.4 Checklist: nova regra ou entidade

- [ ] Nenhum import de outra camada ou de biblioteca de interface
- [ ] A regra não está repetida em outro arquivo
- [ ] A regra tem número no [BUSINESS-RULES.md](BUSINESS-RULES.md) ou no plano

---

## 3. Application

### 3.1 Estrutura

`use-cases/<assunto>/`, com um caso de uso por arquivo.

### 3.2 Regras de dependência

- Recebe os repositórios pelo construtor, pelo contrato do `domain`. Nunca importa a `infrastructure`.

```ts
export class FindNearbyHospitals {
  private readonly hospitalRepository: IHospitalRepository;

  constructor(hospitalRepository: IHospitalRepository) {
    this.hospitalRepository = hospitalRepository;
  }
}
```

### 3.3 Dados simulados

- Um caso de uso não sorteia nem inventa dado. Dado simulado vem de uma fonte da `infrastructure`, atrás de um contrato,
  para ser trocado pelo real sem mexer na regra.

### 3.4 Checklist: novo caso de uso

- [ ] Dependências recebidas pelo construtor
- [ ] Nenhum import de `infrastructure`, `presentation`, React ou OpenLayers
- [ ] Nenhum `Math.random()`
- [ ] Erro da fonte de dados chega a quem chamou

---

## 4. Infrastructure

### 4.1 Estrutura

`http/api/` (serviços externos) e `mocks/` (dados simulados).

### 4.2 Regras de dependência

- Implementa os contratos do `domain` e converte a resposta externa para os tipos dele.
- Não importa `application` nem `presentation`.

### 4.3 Erros

- Falha de rede, resposta inválida e área grande demais viram erro com causa clara. Lista vazia quer dizer só "nenhum
  resultado".
- Busca cancelada não é erro para o usuário.

### 4.4 Checklist: nova fonte de dados

- [ ] Implementa um contrato do `domain`
- [ ] Falha não vira lista vazia
- [ ] Fonte simulada está identificada no nome
- [ ] Limites de uso e créditos do serviço conferidos

---

## 5. Presentation

### 5.1 Estrutura

`pages/` (uma por rota), `components/<assunto>/`, `components/ui/` (peças visuais reutilizáveis), `http/view-models/`
(hooks que ligam a tela aos casos de uso) e `styles/`.

### 5.2 Regras de dependência

- Não importa a `infrastructure`: recebe os casos de uso prontos da `app`.
  <!-- TODO: definir a forma de entrega (contexto do React ou props) na proposta do item F5-01 do plano MVP. -->
- Componente não calcula regra de negócio: mostra o que o caso de uso devolve.

### 5.3 Texto de fonte externa

- Nome e endereço de hospital entram como texto (`textContent` ou JSX), nunca por `innerHTML`: qualquer pessoa edita o
  OpenStreetMap.

### 5.4 Estados da tela

- Toda busca tem quatro estados distintos: carregando, com resultado, vazio e com falha.
- Dado simulado leva o aviso de que é simulado, na mesma tela.

### 5.5 Checklist: nova tela ou componente

- [ ] Nenhum import de `infrastructure`
- [ ] Os quatro estados da busca foram tratados
- [ ] Nenhum dado simulado parece real
- [ ] Funciona em celular e computador

---

## 6. App

### 6.1 Estrutura

`main.tsx` (entrada) e `routes.tsx` (rotas). É o único lugar que conhece todas as camadas e onde os repositórios são
entregues aos casos de uso.

### 6.2 Checklist: nova rota

- [ ] Registrada em `routes.tsx`
- [ ] Abre por link direto e ao atualizar a página

---

## 7. Shared

### 7.1 Regras de dependência

- Só funções sem regra de negócio, como juntar classes CSS ou calcular distância entre coordenadas.
- Não importa nenhuma camada. Função que precisa de um tipo do `domain` pertence à camada que a usa.

### 7.2 Checklist: nova função

- [ ] Nenhum import de outra camada
- [ ] Não existe outra função que já faça o mesmo
