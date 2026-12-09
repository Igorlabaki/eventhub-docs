# Estado · Resultado financeiro por evento

## Snapshot

- status: `T-01` a `T-04` no código; revisão de entrega não rodou
- ultima task concluida: `T-04`, Reconciliar proposta de teste
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta spec
- prova mais recente: Vitest do evento 4, rateio 5, agenda 7, série 7; painel 3; `prisma validate` ok

## Delta da ultima task

- mudou: entrega, recebimento, previsão e cancelamento no backend; `GET explain`; painel na ficha da proposta. Quem só vê despesa não recebe o caixa nem por margem, saldo ou texto.
- ficou pendente: aplicar `fin_center`, `fin_allocation`, `fin_cost_plan`, `fin_delivery`, `fin_event_receipt` e `fin_forecast` na `main`. A jornada autenticada no navegador não foi aberta.
- lacunas de prova: sem navegador. O agrupamento de várias festas na mesma proposta continua em aberto e não foi homologado.

## Decisoes recentes

- a primeira revisão da entrega é o contratado; a última é o reconhecido. O cancelamento acrescenta revisão, não apaga a primeira.
- o espelho do pagamento é único por origem e tipo. Corpo diferente na mesma origem é conflito.
- `VIEW_VENUE_EXPENSES` não lê caixa, saldo, margem nem vencimentos da previsão.

## Riscos ou bloqueios

- o schema da fase 3 está só no Prisma local. Gravar no banco real depende de deploy request autorizado.
- propostas com festas independentes ainda não têm unidade de agrupamento.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote `T-02` a `T-04` no código, review de entrega não rodou
- bloqueantes: schema da fase 3 fora da `main`; agrupamento de várias festas em aberto para homologação
- achados: a revisão prévia da spec não tinha parecer
