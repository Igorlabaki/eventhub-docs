# Solicitacao da Tarefa

## Nome sugerido da tarefa

Alinhar cortesia e ajustar preco na lista de servicos

## Resumo da solicitacao

Na lista de servicos do orcamento no painel, Cortesia e Ajustar preco passam a ficar na mesma linha e nas mesmas colunas em todos os servicos, com a lista menos solta.

## Context Pack

- frente principal: frontend
- superficie sensivel: nao — so o arranjo visual; cortesia, horas e preco negociado continuam os mesmos
- risco principal: o campo de horas, o de cortesia ou o formulario de preco negociado sair da linha, perder o erro ou empurrar as colunas dos outros servicos
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: mudar regra de cortesia, calculo, validacao ou o que e gravado; formulario publico e link do cliente; backend e schema
- prova minima desta execucao: na lista Servicos do editor de opcao, Limpeza, Recepcionista e Seguranca mostram Cortesia e Ajustar preco na mesma altura, em colunas que batem entre as linhas; Painel de Led empilha Quantas horas? e Horas de cortesia na coluna do meio, com Ajustar preco na coluna da direita; abrir Ajustar preco mostra o preco negociado embaixo daquela linha sem deslocar as colunas das outras
- criterio de escalada: promover para `normal` se o preco negociado aberto exigir tratamento diferente em cada formulario que usa a lista; `spec` nao se aplica
- nivel de autonomia: `L2`
- camadas transversais: `design`; `security`, `database`, `observability` e `patterns` nao entram

## Minimal Read Set

- ler primeiro: a lista de servicos do painel em `eventhub-vista-dashboard/src/components/proposal/DashboardServiceChoices.tsx`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/frontend-map.md#Componentes e dados`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `DashboardServiceChoices`, `NegotiatedPriceField`, `ProposalOptionEditor`
- palavras-chave ou simbolos de busca: `Cortesia`, `Ajustar preço`, `CourtesyField`, `asksHours`
- testes provaveis: abrir a lista Servicos com um servico de preco fixo e um por hora; conferir colunas, horas, cortesia e o bloco de preco negociado aberto
- nao ler por padrao: `security`, `database`, `topics/`, backend, schema e as specs de cortesia e de preco negociado alem do que a lista ja faz

## Contexto informado na entrada

Pedido em chat, com print da lista Servicos. Limpeza, Recepcionista e Seguranca mostram o checkbox Cortesia e o botao Ajustar preco desalinhados. Painel de Led mostra Quantas horas? com 5 e Horas de cortesia com 2. O pedido seguinte: ficar mais bonito, porque a lista tambem esta meio jogada.

## Problema atual

Cortesia e Ajustar preco nao compartilham a mesma linha de base. Cada controle ocupa a largura que der, entao as acoes nao formam coluna e a lista parece solta. No servico por hora, horas e cortesia ocupam o lado direito e o botao de preco nao fica no mesmo lugar das outras linhas.

## Objetivo da mudanca

Em qualquer servico marcado, Cortesia (ou horas e cortesia) e Ajustar preco ficam alinhados nas mesmas colunas, e a lista deixa de parecer jogada.

## Escopo inicial percebido

Rearranjar a linha de servico que o painel ja mostra quando o servico esta marcado. O componente e compartilhado pelo editor de opcao e pelos formularios de orcamento do painel.

## Itens incluidos neste request

- Cortesia e Ajustar preco na mesma altura, em colunas estaveis
- no servico por hora, Quantas horas? e Horas de cortesia empilhados na coluna do meio, com os campos na mesma coluna
- Ajustar preco permanece na coluna da direita
- o formulario de preco negociado, quando aberto, entra embaixo da linha inteira

## Requisitos implicitos ja visiveis

- o texto de Cortesia e o de Ajustar preco ficam na mesma linha de base
- servico de preco fixo continua com checkbox e o rotulo Cortesia
- servico por hora ou por pessoa continua pedindo a quantidade de cortesia, nao vira checkbox
- aviso de erro de horas ou de cortesia continua junto do campo
- desmarcar o servico esconde cortesia e ajustar preco
- nome, preco de tabela e texto de obrigatoriedade continuam a esquerda

## Casos de erro e borda ja percebidos

- nome longo com "Obrigatorio a partir de N pessoas" nao pode empurrar Cortesia ou Ajustar preco para fora da linha
- no celular a linha pode quebrar, mas os controles continuam juntos e achaveis
- mais de um servico marcado: cada linha mantem as mesmas colunas
- preco negociado aberto numa linha nao desloca as colunas das outras
- servico obrigatorio, com checkbox travado, tambem alinha cortesia e preco

## Dependencias

- a lista, a cortesia e o botao Ajustar preco ja existem no painel
- a cortesia de servicos esta na spec `specs/2026-11-10-cortesia-servicos-orcamento/`
- o preco negociado esta na spec `specs/2026-12-03-preco-negociado-item-orcamento/`, ainda em execucao; este pedido so muda o lugar visual

## Restricoes e cuidados

- nao alterar conta, validacao nem o que e gravado
- nao mexer no formulario publico nem no link do cliente
- nao ler nem versionar valores de `.env`

## Perguntas em aberto

- A lista fica em tres colunas (servico, cortesia ou horas, preco), com divisoria leve e conteudo centralizado na vertical? Premissa: sim. Foi a direcao combinada no chat para deixar de parecer jogada.
- O formulario publico entra? Premissa: nao. O print e o painel, onde Cortesia e Ajustar preco aparecem juntos.
- Com Ajustar preco aberto, o bloco de preco negociado ocupa a largura da linha, embaixo? Premissa: sim, sem empurrar as colunas das outras linhas.

## Prioridade sugerida

Media. O fluxo ja funciona; o desalinhamento atrapalha a leitura da lista no editor.

## Faixa sugerida para task workflow

- `A` — um componente de lista, um repo, sem contrato nem schema
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `nao`
- motivo: reposiciona controles que a lista de servicos do painel ja mostra

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `alinhar-cortesia-e-preco-dos-servicos-request.md`

## Operacao

- tipo: `task-request`
- faixa: `A`
- candidato a spec: `nao`
- execucao recomendada: `smart`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- status: executado em 2026-12-04; lista de servicos do painel em colunas; vitest 5; browser parado no login
- derivacao repo-local: `nao se aplica`
