# Solicitacao da Tarefa

## Nome sugerido da tarefa

Unificar os KPIs Ultimo 1 dia e Orcamentos hoje em Ultimas 24 horas

## Resumo da solicitacao

Na lista de notificacoes do espaco, os cards `Último 1 dia` e `Orçamentos hoje` viram um unico card, `Últimas 24 horas`, com a contagem de todas as notificacoes das ultimas 24 horas.

## Context Pack

- frente principal: frontend, com o resumo do backend alinhado ao card que fica
- superficie sensivel: nao
- camadas transversais: `design`
- risco principal: somar os dois cards atuais e contar o mesmo orcamento duas vezes, ou trocar a janela rolante de 24 horas pelo dia civil
- repos tocados: `backend` (`art56_server_v3/`), `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: mudar `Últimos 7 dias` e `Últimos 30 dias`; filtros, lista, paginacao e `Marcar todas como lidas`; bolinha de nao lidas da sidebar; schema, migration e indice; KPIs de relatorios e da lista de orcamentos
- prova minima desta execucao: em `/venue/:id/notifications` existe um card `Últimas 24 horas` e nao existem `Último 1 dia` nem `Orçamentos hoje`; o numero e a variacao batem com a janela rolante de 24 horas de todas as notificacoes; vitest do rotulo e da janela
- criterio de escalada: permanece `normal`; sobe para `spec` se `Últimas 24 horas` passar a contar a entidade orcamento fora das notificacoes, ou se o fuso deixar de ser o rolante de 24 horas
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/components/notification/notification-list-summary.tsx`; `art56_server_v3/src/repositories/in-prisma/notification-in-prisma-repository.ts#notificationSummaryWheres`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/task-requests/kpi-orcamentos-hoje-notificacoes-request.md#Resumo da solicitacao`
  - `.cursor/framework_core/specs/2026-11-05-lista-notificacoes-painel/00-overview.md#Objetivo rapido`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/types/notification.ts`; `eventhub-vista-dashboard/src/components/notification/notification-list-summary.test.tsx`; `art56_server_v3/src/repositories/interface/notification-repository-interface.ts`; `art56_server_v3/src/use-cases/notification/list-notification/use-case-list-notification.ts` e `.spec.ts`
- palavras-chave ou simbolos de busca: `last1Day`, `proposalsToday`, `Último 1 dia`, `Orçamentos hoje`, `notificationSummaryWheres`, `NotificationListSummary`
- testes provaveis: rotulo `Últimas 24 horas`; ausencia de `Último 1 dia` e `Orçamentos hoje`; janela `[agora-24h, agora]` para todas as notificacoes; variacao contra `[agora-48h, agora-24h)`; `proposalsToday` fora do contrato consumido pela tela
- nao ler por padrao: `security`, `database`, `topics/`, schema Prisma, `topics/reports-and-kpis.md` inteiro

## Contexto informado na entrada

Pedido em chat, com print da lista de Notificacoes: cards `Último 1 dia` 17 (+183%), `Orçamentos hoje` 2 (-87%) e `Últimos` 89. O usuario perguntou se `Último 1 dia` era ontem. A leitura do codigo mostrou que nao: `last1Day` e a janela rolante das ultimas 24 horas de todas as notificacoes; `proposalsToday` e so notificacao `PROPOSAL` no dia civil de America/Sao_Paulo. O usuario pediu para juntar os dois e ficar com um card, com a copy de ultimas 24 horas.

## Problema atual

A lista mostra dois recortes que o usuario le como "ontem" e "hoje". `Último 1 dia` ja e as ultimas 24 horas. `Orçamentos hoje` e outro recorte (so orcamento, do meio-dia civil ate a meia-noite seguinte) e nao deve continuar ao lado.

## Objetivo da mudanca

Quem abre Notificacoes ve um unico card `Últimas 24 horas`, com a quantidade de notificacoes das ultimas 24 horas e a variacao contra as 24 horas anteriores.

## Escopo inicial percebido

Troca de rotulo e remocao de um card no painel, com o resumo da API deixando de expor o KPI de orcamentos de hoje. A contagem que permanece e a de `last1Day`.

## Itens incluidos neste request

- o card passa a se chamar `Últimas 24 horas`
- o numero continua sendo todas as notificacoes com `createdAt` desde agora menos 24 horas
- a variacao continua contra as 24 horas imediatamente anteriores
- `Orçamentos hoje` sai da tela
- `proposalsToday` sai do resumo que a tela consome, no frontend e no backend
- os cards que ficam sao `Últimas 24 horas`, `Últimos 7 dias` e `Últimos 30 dias`

## Requisitos implicitos ja visiveis

- nao somar 17 e 2: o orcamento de hoje que caiu nas ultimas 24 horas ja entra em `last1Day`
- nao converter essa janela para o dia civil de Sao Paulo; isso era so de `Orçamentos hoje`
- filtros ativos da lista (busca, tipo, leitura) continuam valendo para o card, como ja valem para `last1Day`
- a grade de cards acompanha a quantidade que sobrou

## Casos de erro e borda ja percebidos

- base anterior zero continua sem percentual (`—`), como nos outros cards de periodo
- notificacao criada hoje, mas ha mais de 24 horas, nao entra neste card
- notificacao de ontem que ainda cai nas ultimas 24 horas entra, mesmo nao sendo "hoje" no calendario
- tipo diferente de orcamento nao zera o card: ele conta todas as notificacoes da janela

## Dependencias

- o card `Último 1 dia` e o card `Orçamentos hoje` ja existem na lista; este request so unifica os dois
- multi-repo: a derivacao com `tasking/task-request-repo-split-prompt.md` e opcional; o contrato e pequeno e os dois lados seguem juntos
- publicar o frontend que deixa de ler `proposalsToday` junto ou antes da API que remove o campo

## Restricoes e cuidados

- preservar `Últimos 7 dias` e `Últimos 30 dias`, inclusive as janelas rolantes e as variacoes
- nao reintroduzir o card `Não lidas` nesta grade
- nao alterar schema

## Perguntas em aberto

- Nenhuma decisao de produto em aberto. O rotulo na interface e `Últimas 24 horas`, no mesmo padrao de `Últimos 7 dias`. Premissa se a grafia for questionada: manter esse rotulo.

## Prioridade sugerida

- media; ajuste de leitura da lista de notificacoes, sem bloqueio de outro fluxo

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: um card existente muda de rotulo e o card vizinho sai; nao abre fluxo, contrato amplo nem jornada nova. A lista de notificacoes ja tem spec entregue.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `kpi-ultimas-24-horas-notificacoes-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `opcional`
