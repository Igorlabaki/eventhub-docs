# Estado — Estudo de visitas

## Snapshot

- status: `T-01` a `T-03` no codigo
- ultima task concluida: `T-03`
- task em andamento: nenhuma
- proxima task exata: nenhuma
- prova mais recente: vitest back 8+2+11; vitest front 4 no card e 5 na origem

## Delta da ultima task

- mudou: `GET /venue/reports/visits`, card `VisitStudyCard` abaixo da origem, linha em `topics/reports-and-kpis.md` e em `project/api-endpoints.md`
- ficou pendente: browser autenticado, de proposito fora da prova
- lacunas de prova: a aba EVENTO nao foi aberta no navegador

## Decisoes recentes

- volume em tres grupos disjuntos; corte por `wallClockNow` em `America/Sao_Paulo`
- comparacao e outra populacao: propostas com `startDate` no ano
- fechamento = `OCCUPANCY_GROUPS.events`
- a derivacao repo-local nao rodou: a execucao pedida foi o lote inteiro

## Riscos ou bloqueios

- nenhum bloqueio
- fuso do corte coberto pelo teste do instante UTC que ainda e futuro em Sao Paulo

## Memoria promovida

- topics atualizados: `topics/reports-and-kpis.md#Blocos agregados`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: execucao sem review
- bloqueantes: nenhum
- achados: nenhum
