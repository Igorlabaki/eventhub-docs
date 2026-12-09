# Tasks — Estudo de visitas

## Ordem macro

1. `T-01` funcao pura
2. `T-02` leitura, use case e rota
3. `T-03` card na aba EVENTO

`T-03` pode correr em paralelo com `T-02`: o contrato esta em `03-design.md#Contratos e dados`.

## Tasks

### T-01 - Calcular o estudo de visitas

- objetivo: `buildVisitStudy` devolve taxa, volume, comparacao e mediana com as invariantes do design.
- cobre requisitos: `R-02`, `R-03`, `R-04`, `R-05`, `R-06`, `R-07`, `R-10`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: `median`, `civilDayNumber`, `localDateParts`, `OCCUPANCY_GROUPS.events`, `reportYearRange`
- prompt recomendado: smart
- estrategia de teste: vitest ao lado da funcao, `now` injetado, sem banco
- cenarios obrigatorios: futura fora da taxa e em `upcoming`; sem `proposalId` so em `unlinked`; duas visitas do mesmo orcamento contam uma; fechamento anterior vai para `closedBeforeVisit` e sai da mediana; fechamento posterior entra na mediana em dias civis; proposta do ano com visita fora do ano cai em `withVisit`; denominador 0 devolve `rate: null`; o corte usa parede de Sao Paulo e nao o UTC cru
- definition of done: os oito cenarios verdes; `rate` so sai 0–1 ou `null`; nenhum id de proposta no retorno. Memoria duradoura: nenhum topic nesta task.

#### Context Pack

- frente principal: calculo do bloco, backend
- superficie sensivel: nao
- risco principal: coorte ou fuso errados, e a taxa deixa de ser "quem visitou e fechou"
- repos tocados: `backend` (`art56_server_v3/`)
- fora de escopo desta task: rota, Prisma, card, docs
- prova minima desta task: `npm test -- src/functions/report-visit-study.spec.ts` verde nos oito cenarios
- criterio de escalada: se a lista de fechamento divergir de `OCCUPANCY_GROUPS.events`, parar e registrar em `05-state.md`
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `node` (sem abrir a lib; o molde local basta)
- documentos obrigatorios:
  - `03-design.md#Contratos e dados`
  - `03-design.md#Falhas, casos de borda e invariantes`
  - `art56_server_v3/src/functions/report-lead-time.ts#median`
  - `art56_server_v3/src/functions/local-date.ts#REPORT_TIME_ZONE`
  - `art56_server_v3/src/functions/report-occupancy.ts#OCCUPANCY_GROUPS`
- caminhos candidatos: `art56_server_v3/src/functions/report-year-range.ts`
- palavras-chave ou simbolos de busca: `buildVisitStudy`, `wallClockNow`, `closedBeforeVisit`, `OCCUPANCY_GROUPS`
- testes provaveis: `art56_server_v3/src/functions/report-visit-study.spec.ts`
- nao ler por padrao: `01-spec.md`, `04-tasks.md` inteiro, `security`, card do frontend

### T-02 - Expor o GET do estudo de visitas

- objetivo: `GET /venue/reports/visits` devolve o envelope para quem tem `VIEW_VENUE_ANALYSIS`.
- cobre requisitos: `R-01`, `R-08`
- depende de: `T-01`
- pode rodar em paralelo com: `T-03`
- reusa: `ReportController`, `reportEnvelope`, `reportAuthorizerFactory`, factory de `event-origin`
- prompt recomendado: normal
- estrategia de teste: use case com repositorio em memoria; authorizer falso recusando
- cenarios obrigatorios: sem permissao nao le o banco e nao devolve o agregado; com permissao o `type` e `VisitStudyReport` e o `data` e o retorno da funcao; `month` e `eventCategory` nao alteram a leitura
- definition of done: rota registrada; linha em `project/api-endpoints.md#Venue, precos e configuracao`; vitest do use case verde. Topic fica para `T-03`. Sem ADR.

#### Context Pack

- frente principal: endpoint de leitura do bloco
- superficie sensivel: nao
- risco principal: esquecer o authorizer ou filtrar por `month` / `eventCategory`
- repos tocados: `backend` (`art56_server_v3/`), docs (`eventhub-docs`)
- fora de escopo desta task: card, formula (ja fechada em `T-01`), migration
- prova minima desta task: vitest do use case com recusa e com envelope; a linha do endpoint no mapa
- criterio de escalada: se a leitura precisar de SQL fora do `select` ja desenhado, registrar em `05-state.md` antes de ampliar
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Componentes e modulos impactados`
- libs obrigatorias: `node`, `patterns` (indice apenas se o molde local nao bastar)
- documentos obrigatorios:
  - `03-design.md#Componentes e modulos impactados`
  - `03-design.md#Contratos e dados`
  - `art56_server_v3/src/use-cases/venue/reports/event-origin/use-case-get-event-origin-report.ts`
  - `art56_server_v3/src/use-cases/venue/reports/report-controller.ts`
  - `art56_server_v3/src/router/venue.ts`
- caminhos candidatos: `art56_server_v3/src/use-cases/venue/reports/event-origin/factory-get-event-origin-report.ts`; `art56_server_v3/src/use-cases/venue/reports/report-authorizer.ts`; `project/api-endpoints.md#Venue, precos e configuracao`
- palavras-chave ou simbolos de busca: `reports/visits`, `VisitStudyReport`, `ReportAuthorizer`, `ensureAuthenticate`
- testes provaveis: `art56_server_v3/src/use-cases/venue/reports/visit-study/`
- nao ler por padrao: `security`, `01-spec.md`, spec de origem alem dos dois arquivos citados

### T-03 - Mostrar o card na aba EVENTO

- objetivo: a aba EVENTO mostra taxa, volume, comparacao e mediana no padrao dos blocos atuais.
- cobre requisitos: `R-09`
- depende de: `T-01`
- pode rodar em paralelo com: `T-02`
- reusa: `ReportBlock`, `formatRate`, `formatDays`, `useReportEventOrigin`, `blockQuery`
- prompt recomendado: normal
- estrategia de teste: vitest do card com payload preenchido e com o caso vazio
- cenarios obrigatorios: o card mostra a taxa formatada, as tres contagens, as duas taxas da comparacao e a mediana; `closedBeforeVisit` aparece ao lado da taxa; volume sem taxa (`considered = 0`) nao cai no vazio generico; tudo zero cai no vazio do `ReportBlock`
- definition of done: `EventsReport` renderiza `VisitStudyCard` abaixo de `ServiceAdherenceCard` e antes de `EventOriginCard`; hook com chave `visit-study`; linha em `topics/reports-and-kpis.md#Blocos agregados`. Browser autenticado nao faz parte desta prova. Sem ADR e sem `project-decisions.md`.

#### Context Pack

- frente principal: card na aba EVENTO
- superficie sensivel: nao
- risco principal: esconder volume quando a taxa nao tem base, ou inventar numero que o payload nao traz
- repos tocados: `frontend` (`eventhub-vista-dashboard/`), docs (`eventhub-docs`)
- fora de escopo desta task: formula, rota, filtro novo, quebra por origem
- prova minima desta task: vitest de `VisitStudyCard` verde nos cenarios obrigatorios
- criterio de escalada: se o card precisar de campo ausente em `VisitStudyReport`, parar e ajustar `03-design.md` em vez de calcular no front
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `react`, `design` (indice apenas se `ReportBlock` nao bastar)
- documentos obrigatorios:
  - `03-design.md#Contratos e dados`
  - `eventhub-vista-dashboard/src/components/reports/EventOriginCard.tsx`
  - `eventhub-vista-dashboard/src/components/reports/EventsReport.tsx`
  - `eventhub-vista-dashboard/src/hooks/venue/queries/venueReportBlocks.ts`
  - `eventhub-vista-dashboard/src/components/reports/ReportBlock.tsx`
- caminhos candidatos: `eventhub-vista-dashboard/src/services/venue.service.ts`; `eventhub-vista-dashboard/src/components/reports/report-blocks.ts#formatRate`
- palavras-chave ou simbolos de busca: `VisitStudyCard`, `useReportVisitStudy`, `getReportVisitStudy`, `visit-study`
- testes provaveis: `eventhub-vista-dashboard/src/components/reports/VisitStudyCard.test.tsx`
- nao ler por padrao: `security`, `01-spec.md`, `04-tasks.md` inteiro, metricas do link tree
