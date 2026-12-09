# Estado · Fundação financeira e Despesas

## Snapshot

- status: lote T-01 a T-05 no código; schema na `main` (deploy request 63)
- ultima task concluida: `T-05`, com prova local
- task em andamento: nenhuma
- proxima task exata: nenhuma neste lote; falta a review de entrega
- prova mais recente: Vitest backend 7 da agenda + 11 de relatórios + 1 de análise; Vitest frontend 5 (cache, lote, painel)

## Delta da ultima task

- mudou: agenda nova em `art56_server_v3/src/finance`, rotas `/finance/v1`, publicidade e análise de despesa leem a agenda, tela `VenueExpenses` mostra a agenda.
- ficou pendente: `prisma generate` (DLL travada pelo `npm run dev`). O schema já está na `main` (deploy request 63).
- lacunas de prova: sem MySQL de teste; sem browser logado; ISO e REPLAY rodaram no store em memória.

## Decisoes recentes

- corte de despesas em [D-10](../../project/project-decisions.md). Nenhuma linha de `expense` vira baixa.
- `FIN_*` entra na concessão de espaço novo e a agenda também aceita `VIEW/EDIT_VENUE_EXPENSES`. Sem backfill na `main`.

## Riscos ou bloqueios

- As dez tabelas `fin_*` estão na `main`. A agenda grava nelas; os relatórios de despesa leem a agenda e não leem `expense`.

## Memoria promovida

- topics atualizados: `reports-and-kpis.md`, `permissions-catalog.md`
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: lote executado sem review prévia; entrega não revisada
- bloqueantes: prova de banco real ausente
- achados: agenda vazia, sem `legacyId` e sem escrita nas tabelas preservadas
