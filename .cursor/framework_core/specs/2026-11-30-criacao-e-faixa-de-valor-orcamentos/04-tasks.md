# Tasks — Coluna de criacao e faixa de valor na lista de orcamentos

## Ordem macro

`T-01` fecha o contrato. `T-02` consome esse contrato na pagina de orcamentos e depende de `T-01`. Nao ha paralelo.

## Tasks

### T-01 - Devolver a data de criacao e cortar por idade e teto

- objetivo: `GET /proposal/list` devolve `createdAt`, aceita `createdWithinDays` e `maxAmount`, e aplica a idade na lista e nos tres KPIs, com o teto so na lista, no total e na conversao.
- cobre requisitos: `R-01`, `R-04`, `R-05`, `R-06`, `R-07`, `R-09`, `R-11`, `R-12`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `minAmount`, `emptyList` de dia invalido, `summarize` e `summarizeWindow`
- prompt recomendado: `normal`
- estrategia de teste: unitario do schema e do use case, com repositorio falso, no spec da listagem
- cenarios obrigatorios: a linha traz `createdAt`; ausente nao corta `createdAt`; 7 corta lista, `total` e `monthAmount` alem da pagina; 14 responde 400; `maxAmount` corta lista e `total` e nao entra na janela do Valor no mes; minimo maior que maximo devolve pagina vazia sem consultar; `maxAmount` negativo responde 400; a janela do ano anterior recua N dias a partir de um ano atras; sem JWT responde 401
- definition of done: os cenarios passam em `npm test -- --run`; `docs/referencias/API_CONTRACTS.md#GET /proposal/list` e a linha de `GET /proposal/list` em `.cursor/framework_core/project/api-endpoints.md#Proposta e operacao do evento` descrevem `createdAt`, `createdWithinDays` e `maxAmount`; sem migration

#### Context Pack

- frente principal: backend
- superficie sensivel: nao
- risco principal: `maxAmount` entrar em `summarizeWindow`, ou a idade do ano anterior usar "ultimos N dias" contados de hoje e zerar o percentual
- repos tocados: `backend` (`art56_server_v3/`)
- fora de escopo desta task: tela, lista de eventos, indice e schema
- prova minima desta task: o teste mostra `createdWithinDays: 7` em `list`, `summarize` e `summarizeWindow`, e `maxAmount` so em `list` e `summarize`
- criterio de escalada: se o corte de `createdAt` exigir coluna ou indice novo, parar; `createdAt` ja existe
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node`, `patterns`, `database`
- documentos obrigatorios:
  - `03-design.md#Contratos e dados`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `02-clarify.md#Premissas assumidas`
  - `.cursor/framework_global/framework-libs/node/references/node-express-coding-style.md`
  - `docs/referencias/API_CONTRACTS.md#GET /proposal/list`
- caminhos candidatos: `art56_server_v3/src/zod/proposal/list-proposal-query-schema.ts`, `art56_server_v3/src/use-cases/proposal/list-proposal/`, `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts`
- palavras-chave ou simbolos de busca: `createdAt`, `createdWithinDays`, `maxAmount`, `summarizeWindow`, `minAmount`
- testes provaveis: `art56_server_v3/src/use-cases/proposal/list-proposal/use-case-list-proposal.spec.ts`
- nao ler por padrao: `security`, `VenueBudgets.tsx`, `VenueEvents.tsx`, schema Prisma alem do indice ja citado

### T-02 - Coluna, idade e campos de valor na lista de orcamentos

- objetivo: a pagina de orcamentos mostra "Criado em", filtra a idade e troca o arraste por Minimo e Maximo, usando o contrato de `T-01`.
- cobre requisitos: `R-02`, `R-03`, `R-04`, `R-05`, `R-07`, `R-08`, `R-09`, `R-10`, `R-12`
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma
- reusa: `VenueBudgets.tsx`, `ProposalTable.tsx`, `listProposals` e o select de Status
- prompt recomendado: `normal`
- estrategia de teste: `ProposalTable.test.tsx` para a coluna so em orcamentos; a pagina de orcamentos no browser para idade, faixa e a permanencia do arraste em eventos
- cenarios obrigatorios: a coluna sai ao lado de "Data do Evento" e ordena com `createdAt`; eventos nao ganham a coluna; "ultimos 7 dias" manda `createdWithinDays=7` e volta a pagina 1; Todos omite o parametro; campo vazio omite o lado e nao usa `minimumPrice`; minimo maior que maximo nao chama a API e avisa; trocar o mes limpa os dois campos e mantem a idade; com maximo preenchido a tabela muda e o Valor no mes continua `summary.monthAmount`; a lista de eventos segue sem `maxAmount`
- definition of done: os cenarios da tabela passam em `npm test`; os da pagina ficam observados no browser; a store continua a mesma, sem cliente novo de estado; se o browser travar no login, registrar o que ficou sem prova

#### Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: filtrar idade ou valor so nas 10 linhas ja renderizadas, ou formatar `createdAt` com wall-clock
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo desta task: backend, lista de eventos alem de nao mexer nela, slider de dois pontos
- prova minima desta task: na pagina de orcamentos, "ultimos 7 dias" dispara `GET` com `createdWithinDays=7`, e um maximo dispara `GET` com `maxAmount` sem mudar `summary.monthAmount`
- criterio de escalada: se `createdAt` nao vier na linha, parar e voltar a `T-01`; nao inventar a data no navegador
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Visao geral da solucao`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `03-design.md#Visao geral da solucao`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `02-clarify.md#Premissas assumidas`
  - `.cursor/framework_global/framework-libs/design/rules/06_forms_and_input_ux.md`
  - `.cursor/framework_global/framework-libs/design/rules/07_data_display_and_dashboards.md`
- caminhos candidatos: `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx`, `eventhub-vista-dashboard/src/components/proposal/ProposalTable.tsx`, `eventhub-vista-dashboard/src/services/proposal.service.ts`
- palavras-chave ou simbolos de busca: `createdAt`, `createdWithinDays`, `maxAmount`, `amountFloorCommit`, `kind`
- testes provaveis: `eventhub-vista-dashboard/src/components/proposal/ProposalTable.test.tsx`
- nao ler por padrao: `security`, `04-tasks.md` inteiro, `VenueEvents.tsx` alem de conferir que a chamada nao muda
