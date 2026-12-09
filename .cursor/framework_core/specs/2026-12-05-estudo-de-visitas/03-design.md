# Design — Estudo de visitas

## Visao geral da solucao

Um `GET /venue/reports/visits` no mesmo cano dos blocos agregados: `ReportController`, use case, `ReportAuthorizer`, funcao pura. O card `VisitStudyCard` entra em `EventsReport` abaixo de `ServiceAdherenceCard` e antes de `EventOriginCard`.

Passada transversal:

- arquitetura: nao. O fluxo continua router, controller, use case, funcao pura.
- dados persistidos: nao ha schema nem migration. Ha leitura de `DateEvent` e `Proposal`.
- interface: sim. Card novo com os estados de `ReportBlock`.
- producao: nao ha servico nem alerta novo. A prova e teste e a tela.
- fluxo sensivel: nao muda auth. Reusa `VIEW_VENUE_ANALYSIS`. O payload fica agregado.
- conceito senior (`patterns/rules/06`): nao. GET idempotente, sem fila, retry ou cache proprio. O hook usa o `staleTime` de 5 min que `blockQuery` ja aplica.

## Componentes e modulos impactados

- `art56_server_v3/src/functions/report-visit-study.ts` e o spec ao lado. Calcula o bloco. `wallClockNow` mora neste arquivo.
- `art56_server_v3/src/repositories/interface/data-event-repository-interface.ts` e `proposal-repository-interface.ts`, com a implementacao Prisma: tres leituras, sem N+1.
- `art56_server_v3/src/use-cases/venue/reports/visit-study/` no molde de `event-origin` (use case, factory, controller ja existente).
- `art56_server_v3/src/router/venue.ts`: `GET /reports/visits` ao lado de `event-origin`.
- `eventhub-vista-dashboard`: `venue.service.ts`, `hooks/venue/queries/venueReportBlocks.ts`, `components/reports/VisitStudyCard.tsx`, `EventsReport.tsx`.
- `project/api-endpoints.md#Venue, precos e configuracao` e `topics/reports-and-kpis.md#Blocos agregados`.

## Reuso previsto

- `reportParamsSchema`, `ReportController`, `reportEnvelope`, `reportYearRange`, `ReportAuthorizer`.
- `OCCUPANCY_GROUPS.events` como lista de fechamento.
- `median` de `report-lead-time.ts`; `civilDayNumber` e `localDateParts` de `local-date.ts`.
- `ReportBlock`, `formatRate`, `formatDays`, `blockQuery`.

## Contratos e dados

`GET /venue/reports/visits?venueId&year`. `month` e `eventCategory` sao aceitos pelo schema e ignorados.

Leituras:

1. `DateEvent` do espaco, `type = VISIT`, `startDate` no `reportYearRange`: `proposalId`, `startDate`.
2. `Proposal` desses `proposalId` nao nulos: `id`, `approved`. Mais os `DateEvent` de fechamento desses ids: `proposalId`, `createdAt`.
3. `Proposal` do espaco com `startDate` no ano: `id`, `approved`, e o conjunto de ids que tem algum `VISIT` em qualquer data.

A funcao pura recebe essas listas e um `now: Date` (instante real). O use case passa `new Date()`.

```ts
type VisitStudyReport = {
  year: number;
  visits: { held: number; upcoming: number; unlinked: number };
  conversion: { considered: number; approved: number; rate: number | null; closedBeforeVisit: number };
  comparison: {
    withVisit: { total: number; approved: number; rate: number | null };
    withoutVisit: { total: number; approved: number; rate: number | null };
  };
  medianDays: number | null;
};
```

Envelope: `{ success, message, data, count: 1, type: "VisitStudyReport" }`.

Card, titulo "Estudo de visitas", subtitulo "Visitas com data em {year}":

- `formatRate(conversion.rate)` e o texto `{approved} de {considered}`
- uma linha com `closedBeforeVisit` ja fechados antes da visita
- tres contagens: realizadas, futuras, sem orcamento
- duas taxas da comparacao, com o total de cada lado
- `formatDays(medianDays)`
- `isEmpty` so quando `held + upcoming + unlinked = 0` e os dois `total` da comparacao sao 0

## Falhas, casos de borda e invariantes

- `held + upcoming + unlinked` = quantidade de `VISIT` com `startDate` no ano.
- `conversion.approved <= conversion.considered` e `closedBeforeVisit <= conversion.approved`.
- `rate` e `null` se o denominador e 0; senao `approved / total` do proprio grupo.
- Ancora = menor `startDate` realizada daquele orcamento no ano.
- Fechamento considerado = menor `createdAt` de parede entre `OCCUPANCY_GROUPS.events`. Sem nenhum: fora de `closedBeforeVisit` e da mediana.
- `medianDays` nao recebe quem tem fechamento `<=` ancora.
- `endDate` da visita nao entra.
- Visita de dezembro conta no ano do `startDate` dela, mesmo que o evento da proposta seja no ano seguinte.

`wallClockNow(instant)` monta um `Date` UTC com ano, mes, dia, hora, minuto e segundo de `America/Sao_Paulo`. Comparar `startDate` e o `createdAt` de parede com esse relogio. Nao comparar `startDate` com `new Date()` cru.

## Decisoes arquiteturais importantes

- A conta fica numa funcao pura para o teste nao precisar de banco. Descartado: agregar so no Prisma, porque a borda de fuso e de coorte ficaria invisivel.
- A comparacao e outra populacao (propostas do ano), nao um recorte da taxa. Descartado: usar a taxa tambem como "com visita", porque ela ignora proposta sem visita e visita fora do ano.
- Sem coluna nova. Descartado: gravar resultado da visita, porque o schema nao tem status e a v1 nao pede isso.

## Riscos e mitigacoes

- Corte de fuso empurra visita de hoje para realizada ou futura. Mitigacao: `wallClockNow` e um teste com instante UTC que ainda e futuro em Sao Paulo.
- Contar linha em vez de orcamento infla a taxa. Mitigacao: `Set` de `proposalId` no teste de duas visitas.

## Rollout, observabilidade e rollback

Sem migration e sem flag. Rollback e remover a rota e o card. Falha do GET deixa o card em erro com tentar de novo; o resto da aba segue.

## Estrategia de validacao

- `T-01`: vitest da funcao, com `now` injetado.
- `T-02`: use case com repositorio falso; sem permissao nao chama a leitura. `npm test` no arquivo, nao a suite global.
- `T-03`: vitest do card com payload e com vazio. Browser autenticado fica fora desta spec, como nos outros cards de relatorio parados no login.

## Fontes que fecharam a solucao

- `task-requests/estudo-de-visitas-request.md`
- `topics/reports-and-kpis.md#Blocos agregados`
- `project/project-decisions.md#D-06`
- `project/api-endpoints.md#Venue, precos e configuracao`
- codigo: `report-controller.ts`, `use-case-get-event-origin-report.ts`, `report-lead-time.ts#median`, `report-occupancy.ts#OCCUPANCY_GROUPS`, `local-date.ts`, `venueReportBlocks.ts`, `EventsReport.tsx`, `ReportBlock.tsx`
- libs: so o indice. A estrutura local dos blocos ja responde o desenho; nao houve leitura de `rules/` nem `skills/`.
