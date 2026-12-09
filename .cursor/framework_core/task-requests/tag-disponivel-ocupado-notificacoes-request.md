# Solicitacao da Tarefa

## Nome sugerido da tarefa

Tag Disponivel ou Ocupado na ponta direita da notificacao

## Resumo da solicitacao

Na lista de notificacoes do espaco, cada notificacao de orcamento com data mostra na ponta direita do card a tag `Disponível` ou `Ocupado`, conforme a agenda atual do espaco.

## Context Pack

- frente principal: frontend, com o status da data vindo da listagem no backend
- superficie sensivel: nao
- camadas transversais: `design`
- risco principal: tratar a reserva do proprio orcamento como ocupacao, ou ler a data so do texto da notificacao
- repos tocados: `backend` (`art56_server_v3/`), `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: KPIs, filtros, paginacao, `Marcar todas como lidas` e o selo `Novo`; bolinha de nao lidas da sidebar; schema, migration e indice; redesenhar a regra de conflito do detalhe do orcamento; tag em visita, evento ou notificacao sem data de pedido
- prova minima desta execucao: em `/venue/:id/notifications`, um orcamento cuja data esta livre mostra `Disponível` na ponta direita e um cuja data cruza outro compromisso mostra `Ocupado`; notificacao sem data de pedido fica sem tag; o selo `Novo` continua so quando nao lida; vitest do status na listagem e da tag no card
- criterio de escalada: permanece `normal`; sobe para `spec` se a tag passar a gravar o status na criacao da notificacao, ou se a regra de ocupacao deixar de ser a do selo `Data ocupada` do detalhe do orcamento
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/pages/VenueNotifications.tsx` no card da lista; `eventhub-vista-dashboard/src/components/proposal/ProposalDateConflict.tsx` na regra de intervalo
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/specs/2026-11-05-lista-notificacoes-painel/00-overview.md#Objetivo rapido`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/types/notification.ts`; `art56_server_v3/src/use-cases/notification/list-notification/use-case-list-notification.ts` e `.spec.ts`; `art56_server_v3/src/repositories/in-prisma/notification-in-prisma-repository.ts#list`
- palavras-chave ou simbolos de busca: `VenueNotifications`, `ProposalDateConflict`, `isDateOccupied`, `notificationList`, `proposalId`
- testes provaveis: data livre vira `Disponível`; intervalo que cruza outro compromisso vira `Ocupado`; a reserva do proprio orcamento nao conta; notificacao sem `proposalId` ou sem data fica sem tag; `Novo` permanece com `isRead` falso
- nao ler por padrao: `security`, `database`, `topics/`, schema Prisma, `topics/reports-and-kpis.md`

## Contexto informado na entrada

Pedido em chat, com print da lista de Notificacoes do AR756 (5104 notificacoes, cards de orcamento como "Novo orcamento de Levi no valor de R$ 10.756, para 06/02/2010"). O usuario apontou a ponta direita do card e pediu a tag de disponivel/ocupado. A leitura do codigo mostrou que o card so tem sino, texto, "Criada em" e o selo `Novo` quando `isRead` e falso. A listagem devolve a notificacao crua, sem status da data. O selo `Data ocupada` existe so no detalhe do orcamento e some quando a data esta livre.

## Problema atual

Quem olha a lista nao sabe se a data pedida no orcamento ainda esta livre. A ponta direita do card lido fica vazia. O texto da data e uma frase gravada na criacao; a lista nao cruza o pedido com a agenda.

## Objetivo da mudanca

Quem abre Notificacoes ve, na ponta direita de cada orcamento com data, `Disponível` ou `Ocupado` segundo a agenda atual do espaco.

## Escopo inicial percebido

A listagem passa a informar o status da data do pedido, e o card da lista mostra a tag na ponta direita. Sem coluna nova: o status se calcula na leitura, com a data do orcamento ligado por `proposalId`.

## Itens incluidos neste request

- tag `Disponível` quando a data do pedido nao cruza outro compromisso do espaco
- tag `Ocupado` quando cruza
- a tag fica na ponta direita do card, separada do selo `Novo`
- so notificacao de orcamento com data de pedido recebe tag
- a reserva do proprio orcamento nao conta como ocupacao
- o status e o da agenda no momento em que a lista carrega

## Requisitos implicitos ja visiveis

- nao extrair a data do texto `content`; usar o intervalo do orcamento ligado a notificacao
- pernoite e pedido de varios dias usam inicio e fim do pedido, nao so o dia citado na frase
- filtros, pagina de dez, KPIs e `Marcar todas como lidas` continuam como estao
- publicar a API que envia o status antes ou junto do frontend que desenha a tag

## Casos de erro e borda ja percebidos

- notificacao sem `proposalId`, ou orcamento sem intervalo valido: card sem tag, sem erro na lista
- o proprio orcamento ja aprovado e com compromisso na agenda: a tag nao vira `Ocupado` so por causa dessa reserva
- dois orcamentos pedindo o mesmo dia livre: os dois mostram `Disponível` enquanto nao houver compromisso
- pagina com notificacoes mistas (orcamento e visita): a tag aparece so onde ha data de pedido

## Dependencias

- a lista paginada e o selo `Novo` ja existem na spec [lista de notificacoes](../specs/2026-11-05-lista-notificacoes-painel/00-overview.md)
- a regra de conflito ja existe no detalhe do orcamento (`Data ocupada`); esta tag reutiliza o mesmo criterio e acrescenta o estado livre
- multi-repo: a derivacao com `tasking/task-request-repo-split-prompt.md` e opcional; o contrato e um status na listagem e os dois lados seguem juntos

## Restricoes e cuidados

- nao gravar o status na notificacao nem criar migration
- nao alterar o selo `Data ocupada` do detalhe do orcamento nesta entrega
- nao marcar a lista inteira como ocupada quando a consulta da agenda falhar: a tag some e a lista continua

## Perguntas em aberto

- Nenhuma decisao de produto em aberto. Os rotulos sao `Disponível` e `Ocupado`. Premissa se a grafia for questionada: manter esses dois rotulos, nao `Data ocupada` / `Data livre`.

## Prioridade sugerida

- media; leitura da lista de notificacoes, sem bloqueio de outro fluxo

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: uma tag na lista existente, com status calculado na leitura e a mesma regra de conflito do detalhe. Nao abre jornada, schema nem contrato amplo. A lista de notificacoes ja tem spec entregue.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `tag-disponivel-ocupado-notificacoes-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `opcional`

## Resultado da execucao

- backend: a listagem calcula `dateAvailability` para notificacoes `PROPOSAL`, consultando em lote os intervalos dos orcamentos da pagina e os compromissos sobrepostos
- regra: `available` sem outro compromisso; `occupied` com sobreposicao; reserva `EVENT`, `PRODUCTION`, `BARTER` ou `OVERNIGHT` do proprio orcamento e ignorada
- degradacao: falha ao consultar a agenda ou intervalo ausente devolve a notificacao com status nulo, sem derrubar a lista
- frontend: tag `Disponível` verde ou `Ocupado` vermelha na ponta direita do card; `Novo` permanece junto da data de criacao
- provas: backend 21 testes focados; frontend 5 testes focados; build do frontend concluido; lint focado com zero erros e um aviso preexistente de dependencia de hook em `VenueNotifications`
- observacao: `tsc --noEmit` do backend continua falhando em erros preexistentes fora dos arquivos desta task; nenhum diagnostico da task apareceu na saida
