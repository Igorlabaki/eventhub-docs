# Solicitacao da Tarefa

## Nome sugerido da tarefa

Data de criacao ausente na lista de orcamentos

## Resumo da solicitacao

Na lista de orcamentos de novembro de 2026, a coluna "Criado em" mostra `-` em todas as linhas, inclusive em "Angela Melissa Salatine Santos". A data ja esta gravada no orcamento. A lista nao a devolve, e a coluna trata a ausencia como traco.

## Context Pack

- frente principal: produto (lista de orcamentos)
- superficie sensivel: nao — a listagem continua autenticada; sem auth, pagamento, segredo nem dado novo
- risco principal: a coluna passar a inventar data no navegador, ou a ordenacao por "Criado em" continuar respondendo 400
- repos tocados: `backend` (`art56_server_v3/`); `frontend` (`eventhub-vista-dashboard/`) so confirma a coluna que ja le `createdAt`
- fora de escopo operacional: refazer minimo e maximo; lista de eventos; seletor livre de data; campo ou indice novo no banco; reabrir a spec inteira
- prova minima desta execucao: em novembro de 2026, "Criado em" mostra `dd/mm/aaaa` nas linhas que hoje estao com `-`; ordenar por essa coluna nao responde 400
- criterio de escalada: se `createdAt` no banco estiver vazio de verdade, parar e relatar; nao preencher data na tela
- nivel de autonomia: `L2`
- camadas transversais: `database` (a query da listagem passa a devolver a coluna que ja existe; sem schema novo e sem migration). Sem `security`, `design`, `observability` e `patterns`

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- libs obrigatorias: `node`, `patterns`, `database`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro`
  - `.cursor/framework_core/project/active-libs.md#Leituras por frente`
  - `.cursor/framework_core/specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/04-tasks.md#T-01 - Devolver a data de criacao e cortar por idade e teto`
  - `.cursor/framework_core/project/api-endpoints.md#Proposta e operacao do evento`
- caminhos candidatos: listagem de propostas; tabela de orcamentos do painel
- palavras-chave ou simbolos de busca: `createdAt`, `createdWithinDays`, `Criado em`, `ProposalListRow`
- testes provaveis: `npm test -- --run` no spec da listagem; a coluna "Criado em" na lista de orcamentos
- nao ler por padrao: `security`, `topics/`, pagamento, paginas publicas e a lista de eventos

## Contexto informado na entrada

Pedido em chat, com a lista de orcamentos aberta em novembro de 2026 (262 orcamentos). A coluna "Criado em" esta em `-` em todas as linhas visiveis. A data do evento aparece (por exemplo `01/11/2026`).

A spec [Coluna de criacao e faixa de valor na lista de orcamentos](../specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/00-overview.md) ja pede essa coluna e marca `T-01` e `T-02` como escritas, com a prova no browser parada no login. Na leitura desta conversa, a tela ja tem a coluna, o filtro "Criado ha" e Minimo/Maximo, mas a resposta da lista nao traz `createdAt`. O estado da spec diz que a API devolve a data; a tela logada mostra o contrario.

## Problema atual

O orcamento tem `createdAt`. A listagem pedida pela pagina nao inclui esse campo na linha. A coluna "Criado em" mostra `-` quando o valor nao chega. O cabecalho da coluna ordena por `createdAt`, e o schema da lista nao aceita essa ordenacao. O filtro "Criado ha" ja sai na tela e nao entra no contrato da lista.

## Objetivo da mudanca

Na lista de orcamentos, "Criado em" mostra a data gravada em `dd/mm/aaaa`, e ordenar por essa coluna funciona.

## Escopo inicial percebido

- a linha da listagem passa a trazer `createdAt`
- a coluna que ja existe deixa de cair no traco quando a data existe
- a ordenacao "Criado em" entra no contrato, para o clique no cabecalho nao falhar
- o filtro "Criado ha", que a tela ja envia, passa a cortar a lista pela mesma data

## Itens incluidos neste request

- devolver `createdAt` em cada linha de `GET /proposal/list`
- mostrar essa data na coluna "Criado em", no formato local `dd/mm/aaaa`
- aceitar ordenacao por `createdAt`
- aceitar `createdWithinDays` (7, 15, 30 ou 60), somado ao mes do evento, na lista inteira e nao so na pagina visivel

## Requisitos implicitos ja visiveis

- sem campo novo e sem migration; `createdAt` ja existe com valor na criacao
- a coluna nao inventa data e nao usa o formato wall-clock de `startDate`
- traco so quando o valor realmente nao existe
- a lista de eventos continua sem a coluna

## Casos de erro e borda ja percebidos

- as linhas de novembro de 2026 que hoje mostram `-` passam a mostrar a data gravada
- valor ausente ou invalido continua `-`
- "Criado ha" em Todos nao corta por idade
- "ultimos 7 dias" com novembro selecionado tira o orcamento de novembro criado fora dessa janela
- ordenar por "Criado em" nao responde 400

## Dependencias

- spec ja promovida: `specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/`
- request de origem dessa spec: `task-requests/coluna-criacao-e-faixa-valor-orcamentos-request.md`
- `GET /proposal/list` autenticado

## Restricoes e cuidados

- nao tratar o estado da spec como prova; a tela logada e a referencia deste request
- nao preencher `createdAt` no navegador
- nao recolocar minimo, maximo nem a lista de eventos neste request
- publicar a API antes da tela se a ordenacao nova ainda nao estiver no ar

## Perguntas em aberto

- O filtro "Criado ha" entra neste conserto? Premissa default: sim. A tela ja envia `createdWithinDays` e hoje o contrato ignora. Sem isso, a coluna passa a ter data e o filtro ao lado continua sem efeito.
- Minimo e maximo entram junto? Premissa default: nao. Ficam na spec de origem. Este request so mexe no que a data de criacao precisa para a coluna, a ordenacao e o filtro de idade.
- Linha antiga pode ter `createdAt` vazio? Premissa default: nao preencher. Mostrar a data que estiver gravada e manter `-` so no vazio.

## Prioridade sugerida

alta

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: a spec `2026-11-30-criacao-e-faixa-de-valor-orcamentos` ja cobre a coluna, a idade e a faixa de valor. Este request e o buraco visto na tela: a coluna existe e a data nao chega. Nao promover de novo.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `data-criacao-ausente-na-lista-orcamentos-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- prova: vitest da listagem 22; tabela do painel 5; `GET /proposal/list` devolve `createdAt`, aceita `sortBy=createdAt` e `createdWithinDays` 7, 15, 30 ou 60 na lista, no resumo e no Valor no mes; a tela local redirecionou para `/login`
- derivacao repo-local: `opcional`
- spec relacionada, sem reabrir: `specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/`
