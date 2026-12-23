# Logs do espaço sem flag

## Identificacao

- slug: 2026-12-22-logs-espaco-sem-flag
- status: publicada na main; API e painel em produção
- origem: chat de 22/12/2026. A tela de Logs mostrou “O histórico ainda não está ativo neste espaço.” O usuário recusou flag, ativação e espaço piloto.
- owner: a confirmar

## Objetivo rapido

- problema que resolve: Logs só grava e lista quando o ID da casa está em `VENUE_AUDIT_SPACE_IDS`. Lista vazia desliga o histórico em todas as casas.
- resultado esperado: qualquer espaço captura e consulta Logs. Login, vínculo e permissão continuam obrigatórios.

## Contexto base

- [Roadmap de Logs](../../roadmaps/logs-por-espaco.md) · [F01](../2026-12-19-logs-espaco-f01-comercial/00-overview.md) · [ADR](../../project/adrs/logs-por-espaco-auditoria-transacional.md)
- Gate atual: `art56_server_v3/src/use-cases/venue-audit/store.ts` · consulta: `src/router/venue-audit.ts` · tela: `eventhub-vista-dashboard/src/pages/VenueLogs.tsx`

## Estado atual da feature

- fase atual: publicada
- task em andamento: nenhuma
- proxima task recomendada: homologar lista autenticada e uma ação nova

## Observacoes

- restricoes: não ampliar cobertura de ações; não reconstruir histórico anterior; não publicar nesta spec sem aprovação.
- riscos principais: abrir a trilha em todas as casas; criador de espaço novo ainda não recebe `VIEW_VENUE_LOGS`.
