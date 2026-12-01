# Solicitacao da Tarefa

## Nome sugerido da tarefa

Coluna de criacao e faixa de valor na lista de orcamentos

## Resumo da solicitacao

Na lista de orcamentos do painel, a tabela passa a mostrar quando o orcamento foi criado, e um filtro de idade deixa na tela so os criados ha 7, 15, 30 ou 60 dias, sem tirar o filtro da data do evento. O arraste de valor, que hoje so define um piso, sai e da lugar a um minimo e um maximo, cada um opcional.

## Context Pack

- frente principal: produto (frontend e backend)
- superficie sensivel: nao — `GET /proposal/list` continua autenticado; sem auth, pagamento, segredo nem dado novo
- risco principal: o corte de criacao ou a faixa de valor filtrar so a pagina atual, ou o Valor no mes passar a seguir minimo e maximo
- repos tocados: `frontend` (`eventhub-vista-dashboard/`), `backend` (`art56_server_v3/`)
- fora de escopo operacional: lista de eventos; seletor livre de data de criacao; campo novo no banco; reabrir o arraste de um ponto so
- prova minima desta execucao: em novembro de 2026, "ultimos 7 dias" deixa na tabela so orcamento de novembro criado na ultima semana; a coluna "Criado em" mostra `dd/mm/aaaa`; minimo e maximo cortam a tabela pela API; a lista de eventos segue com o arraste
- criterio de escalada: a spec e o caminho, porque coluna, idade e faixa de valor mudam o contrato da listagem nos dois repositorios
- nivel de autonomia: `L2`
- camadas transversais: `design`, `database` (query da listagem; sem schema novo e sem migration). Sem `security`, `observability` e `patterns`

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- libs obrigatorias: `react`, `design`, `node`, `patterns`, `database`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro`
  - `.cursor/framework_core/project/active-libs.md#Leituras por frente`
  - `.cursor/framework_core/project/api-endpoints.md#Proposta e operacao do evento`
  - `.cursor/framework_core/specs/2026-11-05-filtros-status-valor-orcamentos/00-overview.md`
- caminhos candidatos: pagina de orcamentos do painel; listagem de propostas; tabela da lista
- palavras-chave ou simbolos de busca: `createdAt`, `minAmount`, `amountMax`, `summarizeWindow`, `Criado em`
- testes provaveis: `npm test -- --run` no backend da listagem; no painel, coluna, filtro de idade e minimo/maximo
- nao ler por padrao: `security`, `topics/`, pagamento, paginas publicas e a lista de eventos

## Contexto informado na entrada

Pedido em chat, com a lista de orcamentos aberta em novembro de 2026. A data do evento proxima continua na lista mesmo quando o orcamento e antigo. A pessoa quer escolher essa data e ficar so com os criados ha pouco, que ainda tem chance de fechar. O slider de valor deve virar dois controles, minimo e maximo.

A entrega [Filtros de status e valor na lista de orcamentos](../specs/2026-11-05-filtros-status-valor-orcamentos/00-overview.md), vinda de [task-requests/filtros-status-valor-painel-orcamentos-request.md](filtros-status-valor-painel-orcamentos-request.md), deixou o valor como um arraste de piso unico, a partir do preco minimo do espaco. Este request substitui esse arraste por minimo e maximo e acrescenta a data de criacao. A premissa antiga de um ponto so nao volta a ser pergunta.

## Problema atual

Mes, ano e dia filtram `startDate`. Um orcamento de novembro entra na lista mesmo criado ha meses. A lista nao devolve `createdAt` e nao ha corte por idade. O slider so envia `minAmount` quando o valor passa do preco minimo do espaco; nao existe teto. `amountMax` so desenha a ponta do arraste.

## Objetivo da mudanca

Na lista de orcamentos, a pessoa ve a data de criacao, combina o mes do evento com orcamentos criados ha no maximo 7, 15, 30 ou 60 dias, e define um minimo de valor, um maximo, ou os dois.

## Escopo inicial percebido

- coluna e filtro na pagina de orcamentos do painel
- contrato da listagem: devolver `createdAt`, aceitar a idade e aceitar teto de valor
- resumo dos tres cards no mesmo corte de criacao da tabela
- total, conversao, contagem e tabela na mesma faixa de valor; Valor no mes fora de minimo e maximo, pela premissa default

## Itens incluidos neste request

- coluna "Criado em", ao lado de "Data do Evento", em `dd/mm/aaaa` com data local, no criterio de "Data do orcamento" no detalhe; a coluna ordena
- filtro "Criado ha" na faixa de Status e Dia: Todos, Ultimos 7 dias, Ultimos 15 dias, Ultimos 30 dias, Ultimos 60 dias
- o filtro de idade se soma a mes, ano e dia do evento e nao substitui `startDate`
- total de orcamentos, Valor no mes, Conversao e a contagem "N orcamentos" usam o mesmo corte de criacao da tabela
- o slider de valor da lista de orcamentos sai; entram minimo e maximo, cada um opcional
- minimo vazio nao aplica piso; maximo vazio nao aplica teto; os dois vazios devolvem a lista do periodo
- nenhum dos dois fica preso ao preco minimo do espaco nem ao maior valor do mes

## Requisitos implicitos ja visiveis

- `createdAt` ja existe; a coluna nao usa o formato wall-clock de `startDate`
- o corte de idade vale para a lista inteira, nao so para as linhas da pagina
- a faixa de valor vale para a lista inteira, nao so para as linhas da pagina
- a lista de eventos pode continuar sem enviar teto, se a API passar a aceitar `maxAmount`

## Casos de erro e borda ja percebidos

- novembro selecionado e "ultimos 7 dias": orcamento de novembro criado ha tres meses sai; orcamento criado na ultima semana permanece
- "Todos" nao corta por idade
- so minimo, so maximo, ou os dois
- minimo maior que o maximo: a busca nao dispara e o campo avisa, pela premissa default
- trocar mes ou ano zera minimo e maximo, pela premissa default

## Dependencias

- lista paginada ja entregue em `specs/2026-11-05-lista-painel-orcamentos/`
- arraste de piso e Valor no mes so do que virou evento, em `specs/2026-11-05-filtros-status-valor-orcamentos/`
- `GET /proposal/list` autenticado, em `.cursor/framework_core/project/api-endpoints.md#Proposta e operacao do evento`

## Restricoes e cuidados

- sem campo novo no banco e sem migration
- sem seletor livre de "criado em tal data"
- a lista de eventos fica fora do escopo fechado
- nao recolocar o arraste de um ponto como forma do filtro de valor
- derivar depois com `tasking/task-request-repo-split-prompt.md` se a spec separar backend e frontend

## Notas para o bootstrap

Insumo confirmado na entrada, sem plano de implementacao:

- a lista hoje seleciona `id`, `completeClientName`, `email`, `endDate`, `startDate`, `totalAmount` e `approved`; o intervalo de mes e dia filtra `startDate`
- `minAmount` ja entra em `list` e em `summarize`; `summarizeWindow` nao recebe `minAmount` e alimenta o Valor no mes
- `sortBy` aceita `startDate`, `totalAmount` e `status`
- parametro sugerido para a idade: `createdWithinDays`, ausente quando nao ha corte; o corte sugerido entra em `list`, `summarize` e `summarizeWindow`
- ordenacao sugerida: incluir `createdAt` no `sortBy`
- `maxAmount` sugerido no schema, em `list` e em `summarize`; fora de `summarizeWindow` enquanto a premissa do Valor no mes valer
- com o slider saindo, `amountMax` deixa de ser escala de controle

## Perguntas em aberto

- A lista de eventos muda junto? Premissa default: nao. So a tela de orcamentos ganha minimo e maximo. A API pode aceitar `maxAmount` sem a tela de eventos enviar.
- Minimo e maximo sao dois campos digitaveis em reais ou um slider de dois pontos? Premissa default: dois campos opcionais, rotulos Minimo e Maximo.
- Minimo preenchido e maior que o maximo? Premissa default: a busca nao dispara e o campo avisa.
- Trocar mes ou ano zera minimo e maximo? Premissa default: sim.
- Valor no mes acompanha minimo e maximo? Premissa default: nao. Continua o faturamento fechado do periodo e acompanha mes, ano, dia e o filtro de criacao. Total, conversao, contagem e tabela acompanham minimo e maximo.

## Prioridade sugerida

media

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: coluna, filtro de idade e faixa de valor mudam o contrato da listagem e atravessam backend e frontend, com ordem entre API e tela

## Sugestao de slug da spec

- `framework_core/specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/`

## Sugestao de nome do arquivo

- `coluna-criacao-e-faixa-valor-orcamentos-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/`
- entrada publica recomendada: `fw:spec`
- derivacao repo-local: `necessaria`
- promocao: `framework_global/framework-base/prompts/spec-driven/spec-feature-bootstrap-prompt.md`
