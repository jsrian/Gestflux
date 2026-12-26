# GestFlux: instruções para agentes de IA

Aplicativo web que orienta pacientes até hospitais próximos, com triagem e mapa. React 19, TypeScript, Vite, Tailwind e
OpenLayers, em camadas (Clean Architecture), sem servidor nem banco. É um MVP: a lotação dos hospitais é simulada.
Responda em português.

## Pré-requisito

Este projeto segue o padrão do skill **`regras-de-projeto`**, versão de 23/12/2026, revisão 3 ou posterior.
Carregue o skill antes de qualquer trabalho: as regras de trabalho (sessão, proposta, registro, commit, planos)
estão nele, e não neste repositório. Sem o skill, ou com uma versão anterior, **pare** e diga ao usuário como instalá-lo ou
atualizá-lo na ferramenta em uso (<https://github.com/EvilLink/dev-skills>, "Instalação"): não trabalhe pelo que achar nos
arquivos.

## Comece pelo índice

Abra o [docs/INDEX.md](docs/INDEX.md): ele tem os dados do projeto, diz em que arquivo e seção está cada assunto e
quais são os planos. Leia a parte do que vai tocar **antes** de propor ou alterar qualquer coisa.

Este arquivo só tem o que precisa valer antes de abrir os outros. Se algo daqui divergir deles, vale o
`docs/CUSTOM-RULES.md` (se existir) e, depois, o skill e os documentos.

## Regras essenciais

**Trabalho**
- Nada é implementado sem o "ok" do usuário.
- Nunca troque, crie ou apague branch, faça commit, dê push, abra ou mescle PR, nem crie tag ou Release sem consultar o
  usuário antes. Nunca commit direto na `develop` nem na `main`.
- O que você escreve (código, textos, status) só entra pelas ferramentas de edição da IA, para cada mudança aparecer como
  diff na IDE e o usuário aceitar ou recusar; nunca por script ou terminal. Só os scripts do skill gravam o que calculam.
- Não leia documentos inteiros: busque no arquivo ou leia só as linhas e seções de que precisa.
- Banco, dependência, apagar ou mover arquivo, mudar uma regra: só com confirmação.
- Código existente não é exemplo: o que você escrever segue os documentos; o resto do arquivo fica como está.
- Decisões deliberadas se afastam do padrão clássico de propósito: não "corrija".

**Código**
- A `domain` não importa nenhuma outra camada, nem React ou OpenLayers.
- A `presentation` não importa a `infrastructure`: usa os casos de uso da `application`.
- Dado simulado nunca aparece na tela como se fosse real.
- Regra de triagem e orientação ao paciente só mudam com decisão do usuário.
- Falha de rede aparece para o usuário como falha, e nunca como lista vazia.
- Texto de fonte externa (nome de hospital, endereço) entra na tela como texto, nunca como HTML.
- Chaves ficam no `.env`, fora do git. O que começa com `VITE_` vai para o navegador e não é segredo.
- Identificadores em inglês; textos da tela, comentários e documentos em português.

## Manutenção deste arquivo

Regra nova do sistema (arquitetura, convenção, negócio) vai para o documento do assunto, e o assunto, para o INDEX.md;
regra nova de trabalho vai para o `docs/CUSTOM-RULES.md`. Aqui só entra o que precisa valer antes de abrir os outros arquivos.
