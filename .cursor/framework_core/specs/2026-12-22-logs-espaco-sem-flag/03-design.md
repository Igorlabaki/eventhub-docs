# Design · Logs do espaço sem flag

## Visao geral da solucao

Tirar o interruptor de ambiente. Captura e consulta passam a valer em qualquer espaço. A autorização continua em `VIEW_VENUE_LOGS` mais a permissão da área. O painel deixa de tratar `enabled: false` como estado de produto.

## Passada transversal

- architecture: não. Continua o monólito e a tabela `venue_audit_event`. Muda só o gate de liberação da ADR, que previa piloto por espaço.
- database: não. Sem schema novo. A tabela já está na `main`. Volume passa a crescer em todas as casas depois da publicação.
- design: sim, só o estado da tela. Sai a mensagem de histórico inativo. Permanecem carregando, vazio, erro e acesso negado.
- observability: não. Sem dashboard novo. A prova é Vitest, ausência da leitura da allowlist e, em T-03, a API publicada.
- security: sim. A trilha passa a existir em todas as casas. Isolamento, 401/403 e recorte por categoria não mudam.
- patterns: sim, só no gate. A escrita continua na transação atual. Sem fila, retry ou cache novos.

## Componentes e modulos impactados

- `store.ts`: `venueAuditEnabled` deixa de existir como allowlist. `appendVenueAudit` grava sempre que o caso de uso pedir o evento.
- `proposal-audit.ts`: `bindAuditContext` sempre vincula o contexto. `proposalAuditRequested` deixa de exigir a variável. Snapshots e negações deixam de consultar a allowlist.
- `venue-audit.ts`: lista, pessoas e detalhe deixam de devolver desligado ou 404 por flag.
- Chamadas restantes: `proposal-in-prisma-repository.ts`, `proposal-options.ts`, `proposal-service-revision.ts`, `proposal-option-polls.ts`, `expense-in-prisma-repository.ts`, `venue-domain-in-prisma-repository.ts`, `date-event-in-prisma-repository.ts`, `tasks/write.ts`, `venue-access/manage.ts`, `venue-access/organization.ts`, `venue-documentation/library.ts`.
- Testes que hoje fazem `stubEnv("VENUE_AUDIT_SPACE_IDS", ...)`.
- `.env.example`.
- `VenueLogs.tsx`: remover o ramo `page?.enabled === false`.

## Reuso previsto

Permissões e `auditReadScope` atuais. Transação e `appendVenueAudit`. Mensagens de lista vazia, erro e acesso negado já existentes na página.

## Contratos e dados

Rotas permanecem `GET /venue/:venueId/audit-events`, `/people` e `/:eventId`. Lista autorizada devolve `enabled: true`. Sem evento no período: `items: []`. Sem permissão: 403. Sem sessão: 401. Detalhe inexistente ou de outro espaço: 404.

## Falhas, casos de borda e invariantes

- Variável antiga no ambiente é ignorada.
- Contexto de auditoria precisa existir nas rotas que já montam `proposalAuditContext` ou `publicProposalAuditContext`. Sem contexto, os fluxos que hoje exigem `proposalAuditRequested` continuam sem gravar; a correção é ligar o contexto sempre, não inventar ator.
- Evento de um espaço não aparece em outro.
- Categoria comercial sem `VIEW_AMOUNTS` continua fora da lista.
- Falha de escrita do evento na mesma transação reverte a mutação.

## Decisoes arquiteturais importantes

- Logs fica permanente, como a Documentação depois da retirada de `VENUE_DOCUMENTATION_SPACE_IDS`. Alternativa descartada: preencher a allowlist com todos os IDs, porque casa nova nasceria desligada e o usuário recusou piloto.
- Permissão continua o único interruptor de leitura. Alternativa descartada: abrir Logs para qualquer membro, porque a trilha expõe condição comercial.
- Sem backfill histórico. Alternativa descartada: importar `History`, `TaskChange` e `VenueAccessAudit` nesta correção, porque isso é F04 e o usuário pediu o interruptor.
- Sem ADR novo. A execução atualiza a ADR proposta para registrar que a liberação por allowlist deixou de valer.

## Riscos e mitigacoes

Abrir captura em todas as casas é o efeito pedido. Mitigação: manter 403, recorte por área e isolamento. Publicar API antes do painel evita tela nova contra API antiga que ainda devolve `enabled: false`.

## Rollout, observabilidade e rollback

1. T-01 e T-02 no código, sem publicar.
2. T-03 publica a API, depois o painel, só com aprovação.
3. Conferir que a lista autorizada não devolve `enabled: false`.
4. Fazer uma ação já coberta e ver o registro.

Rollback: republicar a API anterior, que volta a exigir a allowlist. Não apagar `venue_audit_event`.

## Estrategia de validacao

Vitest de `venue-audit.spec.ts`, `proposal-audit.spec.ts` e dos specs que stubavam a allowlist, sem definir `VENUE_AUDIT_SPACE_IDS`. Busca no backend por `VENUE_AUDIT_SPACE_IDS` e `venueAuditEnabled` sem ocorrência de runtime. Teste da página sem a frase de histórico inativo. Build do painel. Em T-03, uma consulta autenticada e uma ação nova.

## Docs determinantes

[ADR](../../project/adrs/logs-por-espaco-auditoria-transacional.md) · [F01](../2026-12-19-logs-espaco-f01-comercial/03-design.md) · [api-endpoints](../../project/api-endpoints.md) · [auth](../../../../framework_global/framework-libs/security/references/auth-and-access-control.md) · [entrypoint](../../project/agent-entrypoint.md)
