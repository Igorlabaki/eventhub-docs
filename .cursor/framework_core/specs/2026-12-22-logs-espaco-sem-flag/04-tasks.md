# Tasks · Logs do espaço sem flag

## Ordem macro

T-01 tira o gate no backend. T-02 ajusta a tela. T-03 publica, só com aprovação, API e depois painel.

## Tasks

### T-01 - Tirar a allowlist da captura e da consulta

- objetivo: Logs grava e lista em qualquer espaço. O runtime ignora `VENUE_AUDIT_SPACE_IDS`. Permissão, isolamento e recorte por área permanecem.
- cobre requisitos: R-01, R-02, R-03, R-04, R-05, R-06, R-07, R-08, R-10, R-11
- depende de: tabela `venue_audit_event` já na `main`
- pode rodar em paralelo com: nenhuma
- reusa: `auditReadScope`, `appendVenueAudit` e os contextos de proposta
- prompt recomendado: normal
- estrategia de teste: Vitest sem stub da allowlist; busca por `VENUE_AUDIT_SPACE_IDS` e `venueAuditEnabled` no backend
- cenarios obrigatorios: lista autorizada com `enabled: true` sem variável; 403 sem `VIEW_VENUE_LOGS`; 401 sem sessão; mutação coberta grava evento; variável antiga preenchida não restringe a casa; comercial sem `VIEW_AMOUNTS` continua fora
- definition of done: testes citados verdes, runtime sem leitura da allowlist, `.env.example` atualizado, `05-state.md` atualizado. Sem publicar. Sem backfill. Atualizar ADR e `api-endpoints.md` só se o contrato descrito mudar.

#### Context Pack

- frente principal: backend
- superficie sensivel: sim — auditoria, permissão e valores comerciais
- risco principal: gravar ou listar Logs sem o recorte de permissão, ou deixar algum caminho ainda mudo pela allowlist
- repos tocados: `art56_server_v3`
- fora de escopo desta task: frontend, publicação, backfill de permissão, novas ações na trilha, schema
- prova minima desta task: `venue-audit.spec.ts` e `proposal-audit.spec.ts` verdes sem `VENUE_AUDIT_SPACE_IDS`, mais uma mutação coberta gravando evento
- criterio de escalada: achar outro interruptor de casa, ou a escrita do evento passar a ocorrer fora da transação atual
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `art56_server_v3/src/use-cases/venue-audit/store.ts`
- libs obrigatorias: `node`, `security`
- documentos obrigatorios: `eventhub-docs/.cursor/framework_core/specs/2026-12-22-logs-espaco-sem-flag/03-design.md#Componentes e modulos impactados` · `art56_server_v3/src/router/venue-audit.ts` · `framework_global/framework-libs/security/references/auth-and-access-control.md#Principios`
- caminhos candidatos: `src/use-cases/venue-audit/proposal-audit.ts`, `src/repositories/in-prisma/proposal-in-prisma-repository.ts`, `src/repositories/in-prisma/expense-in-prisma-repository.ts`, `src/use-cases/proposal/proposal-options.ts`
- palavras-chave ou simbolos de busca: `VENUE_AUDIT_SPACE_IDS`, `venueAuditEnabled`, `proposalAuditRequested`, `proposalAuditContext`
- testes provaveis: `venue-audit.spec.ts`, `proposal-audit.spec.ts`, `venue-documentation.spec.ts`
- nao ler por padrao: `.env`, specs F01–F04 inteiras, painel

### T-02 - Tirar o estado de histórico inativo da tela

- objetivo: A página de Logs deixa de mostrar “O histórico ainda não está ativo neste espaço.” Lista vazia, erro e acesso negado continuam.
- cobre requisitos: R-09
- depende de: T-01 no contrato `enabled: true`
- pode rodar em paralelo com: nenhuma publicação
- reusa: `SectionMessage` e as mensagens de vazio e erro já existentes
- prompt recomendado: smart
- estrategia de teste: teste da página ou do ramo de estado; `npm run build` no painel
- cenarios obrigatorios: resposta autorizada sem itens mostra vazio do período; 403 mostra acesso negado; a frase de histórico inativo não existe mais no código da página
- definition of done: frase removida, build ok, `05-state.md` atualizado. Sem publicar.

#### Context Pack

- frente principal: frontend
- superficie sensivel: sim — a tela expõe a trilha autorizada
- risco principal: esconder erro ou acesso negado junto com o estado inativo
- repos tocados: `eventhub-vista-dashboard`
- fora de escopo desta task: backend, filtros, layout, publicação
- prova minima desta task: busca da frase antiga sem ocorrência em `VenueLogs.tsx` e build do painel
- criterio de escalada: a API local ainda devolver `enabled: false` depois de T-01
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/pages/VenueLogs.tsx`
- libs obrigatorias: `react`
- documentos obrigatorios: `eventhub-docs/.cursor/framework_core/specs/2026-12-22-logs-espaco-sem-flag/03-design.md#Contratos e dados` · `framework_global/framework-libs/react/index.md#Implementacao frontend React`
- caminhos candidatos: `src/pages/VenueLogs.tsx`
- palavras-chave ou simbolos de busca: `enabled`, `histórico ainda não está ativo`, `Nenhum registro neste período`
- testes provaveis: teste novo ou existente da página de Logs; build
- nao ler por padrao: backend além do contrato, `.env`, specs F01–F04

### T-03 - Publicar API e painel

- objetivo: Produção captura e lista Logs em qualquer espaço. A tela publicada não mostra histórico inativo.
- cobre requisitos: R-12
- depende de: T-01 e T-02 no código; aprovação nomeada para publicar
- pode rodar em paralelo com: nenhuma
- reusa: publicação já usada pela API `art56-server-v3` e pelo painel `event-hub-dashboard`
- prompt recomendado: normal
- estrategia de teste: API publicada autenticada não devolve `enabled: false` por allowlist; uma ação coberta gera registro; a tela mostra lista ou vazio do período
- cenarios obrigatorios: publicar API antes do painel; consulta autorizada; 403 sem permissão; ação nova aparece
- definition of done: versões publicadas e prova registradas em `05-state.md`. Sem marcar piloto.

#### Context Pack

- frente principal: publicação
- superficie sensivel: sim — produção
- risco principal: painel novo contra API antiga, ou publicar sem o código de T-01
- repos tocados: backend, frontend
- fora de escopo desta task: mudar schema, backfill, novas ações, alterar permissões
- prova minima desta task: API publicada consulta a tabela em espaço qualquer autorizado
- criterio de escalada: tabela ausente, 401/403 inesperados ou publicação sem aprovação
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `eventhub-docs/.cursor/framework_core/specs/2026-12-22-logs-espaco-sem-flag/05-state.md#Snapshot`
- libs obrigatorias: `node`
- documentos obrigatorios: `eventhub-docs/.cursor/framework_core/specs/2026-12-22-logs-espaco-sem-flag/03-design.md#Rollout, observabilidade e rollback`
- caminhos candidatos: rota `/venue/:id/logs` no painel
- palavras-chave ou simbolos de busca: `enabled`, `VIEW_VENUE_LOGS`, `audit-events`
- testes provaveis: a prova da task, não a suíte global
- nao ler por padrao: `.env`, reabrir T-01
