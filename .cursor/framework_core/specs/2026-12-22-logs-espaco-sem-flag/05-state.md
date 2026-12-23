# Estado · Logs do espaço sem flag

## Snapshot

- status: publicada na `main`; API e painel em produção
- ultima task concluida: T-03
- task em andamento: nenhuma
- proxima task exata: homologar a lista autenticada e uma ação nova em cada espaço usado
- prova mais recente: em 22/12/2026 a API `e70953d4` ficou Ready em `https://art56-server-v3.vercel.app` e o painel `6499484` ficou Ready em `https://event-hub-dashboard.vercel.app`. `GET /venue/:id/audit-events` sem sessão respondeu 401. O bundle publicado não contém a frase de histórico inativo.

## Delta da ultima task

- mudou: a API captura e lista Logs em qualquer espaço. O painel deixou de tratar o histórico como inativo.
- ficou pendente: prova autenticada da lista e de uma ação nova depois da publicação
- lacunas de prova: consulta autenticada e ação coberta em produção ainda não foram exercidas nesta sessão

## Decisoes recentes

- Logs permanente em todos os espaços, sem flag e sem piloto.
- Leitura continua com `VIEW_VENUE_LOGS` e permissão da área.
- Sem backfill de ações anteriores nem de permissão.
- T-03 publicou a API e depois o painel, a pedido de subir para a `main`.

## Riscos ou bloqueios

- Criador de espaço novo ainda não recebe `VIEW_VENUE_LOGS`, salvo mudança da premissa.
- Ações feitas antes da publicação não entram na trilha.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: `project/adrs/logs-por-espaco-auditoria-transacional.md`

## Veredito

- veredito: publicação concluída
- bloqueantes: nenhum para o código publicado
- achados: 401 sem sessão permanece; a frase de histórico inativo saiu do bundle
