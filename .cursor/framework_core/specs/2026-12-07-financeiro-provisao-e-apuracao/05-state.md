# Estado · Provisão tributária e apuração

## Snapshot

- status: `T-01` a `T-04` no código; revisão de entrega não rodou
- ultima task concluida: `T-04`, Mostrar fila de revisão fiscal
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta spec
- prova mais recente: Vitest fiscal 5; painel 2; `prisma validate` ok

## Delta da ultima task

- mudou: perfil, regra, escolha, memória de estimativa, apuração, guia local e fila em `GET /finance/v1/venues/:venueId/reports/tax`.
- ficou pendente: aplicar `fin_tax_profile`, `fin_tax_rule`, `fin_tax_choice`, `fin_provision`, `fin_assessment` e `fin_guide_share` na `main`. A jornada autenticada no navegador não foi aberta.
- lacunas de prova: sem navegador e sem parecer contábil dos casos CT. Quem já tem espaço não recebe `FIN_TAX` até backfill.

## Decisoes recentes

- sem regra vigente a escolha fica em revisão e o cálculo não sela previsão.
- trocar taxa cria revisão nova e conserva a estimativa anterior. Zero com prova permanece zero. Sem estimativa, a linha fica pendente.
- 300 e 200 viram apuração de 550 repartida em 330 e 220. A guia local fecha bruto menos parcela externa menos retenção e não entra no somatório de despesa.
- `FIN_TAX` é o único direito que lê ou grava a fila. `taxEnabled=false` bloqueia comando novo e mantém os fatos.

## Riscos ou bloqueios

- o schema da fase 5 está só no Prisma local. Gravar no banco real depende de deploy request autorizado.
- as fases 3 e 4 também seguem fora da `main`.

## Memoria promovida

- topics atualizados: `topics/permissions-catalog.md`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote `T-01` a `T-04` no código, review de entrega não rodou
- bloqueantes: schema da fase 5 fora da `main`
- achados: referência de outro espaço não vira título local
