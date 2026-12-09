# Estado · Titulares, participações e reembolsos

## Snapshot

- status: `T-01` a `T-04` no código; revisão de entrega não rodou
- ultima task concluida: `T-04`, Conferir trilha individual
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta spec
- prova mais recente: Vitest titulares 7; painel 1; `prisma validate` ok

## Delta da ultima task

- mudou: participação com vigência, vínculo revogável, crédito externo, ressarcimento e extrato preliminar no perfil do titular.
- ficou pendente: aplicar `fin_participation`, `fin_owner_grant` e `fin_owner_entry` na `main`. A jornada autenticada no navegador não foi aberta.
- lacunas de prova: sem navegador. Quem confirma o reembolso no mês continua premissa, não decisão de produto.

## Decisoes recentes

- fração anterior permanece quando a vigência fecha; início antes do histórico exige revisão e alcance.
- crédito sem comprovante limpo ou sem partição 1 no dia fica pendente e não entra no banco do espaço.
- o ressarcimento grava só o próprio movimento. Estorno desfaz os dois e conserva o histórico.
- `holdersEnabled=false` bloqueia comando novo e mantém o extrato.

## Riscos ou bloqueios

- o schema da fase 4 está só no Prisma local. Gravar no banco real depende de deploy request autorizado.
- a fase 3 também segue fora da `main`; o aceite formal dela não foi revisado.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote `T-01` a `T-04` no código, review de entrega não rodou
- bloqueantes: schema da fase 4 fora da `main`
- achados: sem partição ou comprovante o valor permanece pendente, como previsto
