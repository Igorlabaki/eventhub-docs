# Solicitacao da Tarefa

## Nome sugerido da tarefa

Trocar o KPI Orçamentos novos por Orçamentos hoje na lista de notificacoes

## Resumo da solicitacao

Na lista de notificacoes do espaco, o quarto card deixa de ser `Orçamentos novos` e passa a ser `Orçamentos hoje`: quantos orcamentos chegaram no dia corrente.

## Context Pack

- frente principal: frontend, com ajuste pequeno no resumo que o backend ja devolve para os cards
- superficie sensivel: nao
- camadas transversais: `design`
- risco principal: contar "hoje" em UTC, ou nas ultimas 24 horas, e mostrar o dia errado para quem opera no Brasil
- repos tocados: `backend` (`art56_server_v3/`), `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: mudar `Não lidas`, `Últimos 7 dias` e `Últimos 30 dias`; filtros, lista, paginacao e `Marcar todas como lidas`; schema, migration e indice; KPIs de relatorios e da lista de orcamentos
- prova minima desta execucao: em `/venue/:id/notifications` o quarto card se chama `Orçamentos hoje` e `Orçamentos novos` nao aparece; uma notificacao de orcamento criada hoje entra na conta e uma de ontem nao; a variacao mostra `+N%`, `-N%` ou `—`; vitest da janela de hoje/ontem e do rotulo do card
- criterio de escalada: permanece `normal`; sobe para `spec` se "hoje" passar a contar a entidade orcamento fora das notificacoes, ou se exigir fuso por espaco diferente do padrao
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `art56_server_v3/src/repositories/in-prisma/notification-in-prisma-repository.ts` em `notificationSummaryWheres` e `summarize`; `eventhub-vista-dashboard/src/components/notification/notification-list-summary.tsx`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/task-requests/kpis-notificacoes-acima-e-variacao-request.md#Itens incluidos neste request`
  - `.cursor/framework_core/specs/2026-11-05-lista-notificacoes-painel/00-overview.md#Objetivo rapido`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `art56_server_v3/src/repositories/interface/notification-repository-interface.ts`; `art56_server_v3/src/use-cases/notification/list-notification/use-case-list-notification.ts` e `.spec.ts`; `eventhub-vista-dashboard/src/types/notification.ts`; `eventhub-vista-dashboard/src/pages/VenueNotifications.tsx`
- palavras-chave ou simbolos de busca: `newProposals`, `NotificationListSummary`, `notificationSummaryWheres`, `summarize`, `Orçamentos novos`, `last7Days`, `last30Days`
- testes provaveis: dia corrente em America/Sao_Paulo, de 00:00 inclusive ate 00:00 de amanha exclusivo; ontem e o dia calendario anterior; ontem zero vira `—`; filtros de busca, Tipo e Leitura valem para hoje e para ontem; Tipo diferente de Orcamento zera o card; os outros tres cards nao mudam de numero nem de rotulo
- nao ler por padrao: `security`, `database`, `topics/`, schema Prisma, `topics/reports-and-kpis.md` inteiro

## Contexto informado na entrada

Pedido em chat, com print da lista de Notificacoes (usuario Erika Viana): cards `Não lidas` 0, `Últimos 7 dias` 86 (+76%), `Últimos 30 dias` 278 (-1%) e `Orçamentos novos` 264 (+2%), acima da busca. O usuario pediu para tirar `Orçamentos novos` e colocar um KPI de orcamentos hoje. O card que sai conta notificacoes de orcamento dos ultimos 30 dias, conforme o request [kpis-notificacoes-acima-e-variacao](kpis-notificacoes-acima-e-variacao-request.md).

## Problema atual

O quarto card mostra o volume de orcamentos novos em 30 dias. Quem abre Notificacoes nao ve quantos orcamentos chegaram hoje.

## Objetivo da mudanca

Na lista de notificacoes, o quarto card mostra quantos orcamentos chegaram hoje e `Orçamentos novos` deixa de aparecer.

## Escopo inicial percebido

Troca do quarto numero do resumo ja existente: sai a janela de 30 dias de notificacoes de orcamento e entra o dia corrente, com a variacao contra ontem no mesmo padrao visual dos outros cards de periodo. Sem endpoint, schema ou indice novo.

## Itens incluidos neste request

- card `Orçamentos novos` sai da lista de notificacoes
- card `Orçamentos hoje` ocupa o mesmo lugar, com a contagem do dia corrente
- variacao em % contra o dia anterior, no mesmo visual dos cards de 7 e 30 dias (`+N%`, `-N%`, `0%` ou `—`)
- os outros tres cards, a ordem deles e o bloco de filtros permanecem

## Requisitos implicitos ja visiveis

- "hoje" e o dia calendario, nao as ultimas 24 horas
- a base da conta e a mesma do card que sai: notificacao de orcamento, nao a data do evento
- busca, Tipo e Leitura continuam valendo para o card, como nos demais
- carregamento e erro dos cards seguem como hoje

## Casos de erro e borda ja percebidos

- ontem com zero e hoje com valor: `—`, nunca `Infinity`
- hoje e ontem zero: `—`
- hoje igual a ontem: `0%` neutro
- Tipo diferente de Orcamento: card em 0 e `—`
- notificacao criada perto da meia-noite: cai no dia certo em America/Sao_Paulo, nao em UTC
- espaco sem notificacao de orcamento hoje: card em 0, sem erro

## Dependencias

- spec [lista-notificacoes-painel](../specs/2026-11-05-lista-notificacoes-painel/00-overview.md): o `summary` do `GET /notification/list/:venueId` ja existe
- request [kpis-notificacoes-acima-e-variacao](kpis-notificacoes-acima-e-variacao-request.md): o quarto card e a variacao sobre a janela anterior ja estao na tela

## Restricoes e cuidados

- nao mudar a regra nem o rotulo de `Não lidas`, `Últimos 7 dias` e `Últimos 30 dias`
- nao manter os dois cards (`Orçamentos novos` e `Orçamentos hoje`) ao mesmo tempo
- nao criar schema, migration nem indice
- publicar a API antes do frontend se o contrato do resumo mudar

## Perguntas em aberto

- Conta notificacao de orcamento criada hoje ou o orcamento em si? Premissa: notificacao de orcamento criada hoje, mesma base do card que sai.
- A % contra ontem continua? Premissa: sim, no mesmo visual dos outros cards de periodo.
- "Hoje" e dia calendario ou ultimas 24 horas? Premissa: dia calendario em America/Sao_Paulo, de 00:00 inclusive ate 00:00 do dia seguinte exclusivo; ontem e o dia calendario anterior.
- Busca, Tipo e Leitura filtram esse card? Premissa: sim. Tipo diferente de Orcamento zera a conta.
- O numero antigo de 30 dias permanece em algum lugar da API? Premissa: nao precisa; a tela so mostra o de hoje.

## Prioridade sugerida

Media. A lista funciona; o ganho e ler o volume do dia no lugar da janela de 30 dias.

## Faixa sugerida para task workflow

- `B` — dois repos e troca de um numero no resumo existente, sem schema nem fluxo novo
- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- `B` = executar com `tasking/task-workflow-prompt-normal.md`
- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `nao`
- motivo: um objetivo, um card no lugar de outro, contrato de resumo ja existente

## Sugestao de slug da spec

- `framework_core/specs/kpi-orcamentos-hoje-notificacoes/`, apenas se a escalada para spec acontecer

## Sugestao de nome do arquivo

- `kpi-orcamentos-hoje-notificacoes-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- status: codigo escrito em 2026-12-07; vitest back 17 (data civil e lista) e front 4; prova no browser pendente
- proximo passo: `review` (L2) e prova em `/venue/:id/notifications` com a API nova publicada antes do frontend
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: opcional com `tasking/task-request-repo-split-prompt.md` (backend antes do frontend)
