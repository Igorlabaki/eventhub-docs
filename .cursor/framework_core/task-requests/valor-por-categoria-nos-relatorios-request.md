# Solicitacao da Tarefa

## Nome sugerido da tarefa

Valor real por categoria nos relatorios

## Resumo da solicitacao

No card "Categorias dos eventos", a legenda mostra quantidade e percentual. Ao lado da `%`, mostrar o valor em dinheiro daquela categoria. A rosca e a `%` continuam pela quantidade.

## Context Pack

- frente principal: relatorios (card de categorias, abas Orcamentos e Evento)
- superficie sensivel: nao — o total ja existe na proposta e o card ja e autenticado; esta task nao mexe em pagamento, cobranca nem endpoint publico
- risco principal: somar um conjunto diferente do que a fatia conta, ou trocar a base da `%` e da rosca
- repos tocados: `art56_server_v3/`, `eventhub-vista-dashboard/`
- fora de escopo operacional: redimensionar a rosca pelo dinheiro; recalcular a `%` pelo dinheiro; outros cards do relatorio; valor pago; ticket medio; filtro novo
- prova minima desta execucao: na aba Evento, cada linha da legenda mostra quantidade, `%` e o valor em R$; a soma desses valores fecha com a soma de `totalAmount` das mesmas propostas ja contadas na fatia; o centro da rosca continua a quantidade; ano sem registro continua "Nenhum registro neste ano."; a aba Orcamentos ganha o mesmo texto na legenda
- criterio de escalada: permanece `normal`; sobe para `spec` se a rosca ou a `%` passarem a usar o dinheiro, ou se o valor deixar de ser a soma de `totalAmount` desse conjunto
- nivel de autonomia: `L2`
- flags transversais: `security` nao; `database` nao (sem schema; a soma entra na agregacao que ja existe); `design` sim (legenda do card); `observability` nao; `patterns` nao

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/components/reports/ReportsChartCard.tsx` em `CategoryDonut`
- libs obrigatorias: `node`, `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_global/framework-libs/react/index.md#Criacao de componente React`
  - `.cursor/framework_global/framework-libs/design/index.md#Tabelas, listas e dashboards`
  - `.cursor/framework_global/framework-libs/node/index.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/reports/report-metrics.ts` em `buildCategorySlices`; `eventhub-vista-dashboard/src/types/venue.ts` em `EventCategoryCount`; `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts` em `trafficCount`; `art56_server_v3/src/functions/event-category.ts`
- palavras-chave ou simbolos de busca: `CategoryDonut`, `buildCategorySlices`, `EventCategoryCount`, `trafficCount`, `totalAmount`, `categories`
- testes provaveis: a legenda inclui o valor formatado em BRL; a soma por categoria bate com a soma de `totalAmount`; categoria sem valor mostra `R$ 0,00`; ano vazio nao desenha a rosca; a `%` continua inteira e a soma das `%` continua 100
- nao ler por padrao: `security`, `database`, `topics/`, specs de categoria ou de relatorios

## Contexto informado na entrada

Pedido em chat, em cima do card "Categorias dos eventos" (Eventos de 2026). A legenda esta assim: Aniversario 15 · 34%, Empresarial / confraternizacao 14 · 32%, Sem categoria 7 · 16%, Despedida de solteiro 3 · 7%, Outro 3 · 7%, Casamento 2 · 4%. O centro mostra 44 eventos. O pedido e o valor real de cada segmento ao lado da `%`.

## Problema atual

O numero ao lado da `%` e a quantidade de eventos da categoria. O card nao recebe nem exibe o dinheiro daquele grupo. A agregacao por categoria so devolve a contagem.

## Objetivo da mudanca

Cada linha da legenda de categorias mostra, ao lado da `%`, a soma em reais das propostas daquela categoria, no mesmo conjunto que a quantidade ja conta.

## Escopo inicial percebido

Acrescentar a soma de `totalAmount` ao payload de categorias que o card ja consome e escreve-la na legenda, nas abas Orcamentos e Evento.

## Itens incluidos neste request

- soma de `totalAmount` por categoria, no mesmo recorte da contagem atual
- legenda com quantidade, `%` e valor em R$
- as duas abas que usam o mesmo card
- categoria desconhecida continua em Outro; sem categoria continua a parte

## Requisitos implicitos ja visiveis

- a rosca e a `%` continuam pela quantidade
- o valor usa o mesmo formato de moeda que o relatorio ja usa (BRL)
- o centro da rosca continua a quantidade
- categorias com quantidade zero continuam fora da lista

## Casos de erro e borda ja percebidos

- ano sem registro: texto vazio, sem rosca e sem legenda
- categoria com quantidade e `totalAmount` zerado: a linha aparece e o valor e `R$ 0,00`
- valor desconhecido de categoria: soma junto de Outro, como a contagem ja faz
- as `%` inteiras continuam fechando em 100

## Dependencias

- o card e a contagem por categoria ja existem (`task-requests/distribuicao-categorias-relatorios-request.md`)
- o campo `totalAmount` ja existe na proposta; nao ha coluna nova

## Restricoes e cuidados

- nao criar schema nem migration
- nao usar valor pago no lugar de `totalAmount`
- nao mudar a base da rosca nem da `%`
- o campo novo entra no payload que o card ja consome; se API e painel forem publicados separados, a API sai antes
- a derivacao por repo e opcional (`tasking/task-request-repo-split-prompt.md`); da para fazer na ordem API e depois painel

## Perguntas em aberto

- A rosca e a `%` passam a usar o dinheiro? Premissa: nao. So a legenda ganha o valor, ao lado da `%`.
- O valor e o total do contrato ou o que ja foi pago? Premissa: soma de `totalAmount` das propostas ja contadas na fatia.
- Vale para Orcamentos e Evento? Premissa: sim. O card e o mesmo.

## Prioridade sugerida

Media. Completa a leitura de um card que ja esta no ar e nao desbloqueia outro fluxo.

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: um acrescimo no card e no payload que ja existem. Nao abre jornada, modulo nem regra nova de preco. Vira spec so se a rosca ou a `%` mudarem de base.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `valor-por-categoria-nos-relatorios-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:run`
- derivacao repo-local: `opcional`
