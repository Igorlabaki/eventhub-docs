# Estado · Fechamentos, extratos e repasses

## Snapshot

- status: `T-01` a `T-04` no código; revisão de entrega não rodou
- ultima task concluida: `T-04`, Homologar ciclo e correção
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta spec
- prova mais recente: Vitest `closing.spec.ts` 8; painel 2; regressão titulares 7, fiscal 5, agenda 7, evento 4. `prisma validate` ok. Schema fora da `main`

## Delta da ultima task

- mudou: prévia, selo, reabertura, aprovação, extrato, repasse e a revisão no painel.
- ficou pendente: review de entrega e schema na `main`.
- lacunas de prova: sem banco real; repasse segue bloqueado até `payoutPolicy=approved`.

## Decisoes recentes

- O corte lê entregas, obrigações em aberto e guias de origem `guide` ou `tax`. A conferência manual é o banco.
- `FIN_CLOSE` entra só na criação do espaço. Sem backfill.

## Riscos ou bloqueios

- Repasse bloqueado sem política aprovada. Excesso pago vira compensação na revisão sucessora.

## Memoria promovida

- topics atualizados: `topics/permissions-catalog.md`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote `T-01` a `T-04` no código, review de entrega não rodou
- bloqueantes: schema `fin_approval`, `fin_closing` e `fin_statement` fora da `main`
- achados: aceite formal da fase 5 continua em aberto; o lote usa as fontes já gravadas no código
