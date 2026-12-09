# Solicitacao da Tarefa

## Nome sugerido da tarefa

Estudo de visitas na aba EVENTO dos relatorios

## Resumo da solicitacao

Na aba EVENTO dos relatorios, um card mostra a porcentagem dos orcamentos com visita ja realizada no ano que fecharam, o volume das visitas, a comparacao com quem fechou sem visita e a mediana de dias ate o fechamento.

## Context Pack

- frente principal: produto (relatorio agregado no backend e um bloco na aba EVENTO)
- superficie sensivel: nao — a resposta fica so agregada, no mesmo contrato dos outros blocos de `/venue/reports/*`
- risco principal: contar visita futura, visita sem orcamento ou a mesma proposta duas vezes e a taxa deixar de ser "quem visitou e fechou"
- repos tocados: `backend` (`art56_server_v3/`), `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: visita da pagina publica (`public_surface_*`), comparecimento, cancelamento, schema novo, quebra por origem, categoria, porte, dia da semana ou `knowsVenue`
- prova minima desta execucao: na aba EVENTO, o card mostra a taxa, o volume (realizadas, futuras, sem orcamento), a comparacao com e sem visita e a mediana de dias; a funcao pura deixa visita futura e visita sem `proposalId` fora da taxa e conta o orcamento uma vez; `GET` sem `VIEW_VENUE_ANALYSIS` nao devolve o agregado
- criterio de escalada: promover para `spec` antes de executar — backend e frontend, endpoint novo e regra de coorte
- nivel de autonomia: `L2`
- flags transversais: `security` nao; `database` nao (sem migration; leitura de `DateEvent` e `Proposal`); `design` sim (card na aba EVENTO); `observability` nao; `patterns` sim (bloco no padrao dos relatorios atuais)

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/topics/reports-and-kpis.md#Blocos agregados`
- libs obrigatorias: `node`, `patterns`, `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/agent-entrypoint.md#Provas`
  - `.cursor/framework_core/topics/reports-and-kpis.md#Blocos agregados`
  - `.cursor/framework_core/project/api-endpoints.md#Venue, precos e configuracao`
- caminhos candidatos: `art56_server_v3/src/functions/report-occupancy.ts`; `art56_server_v3/src/use-cases/venue/reports/`; `eventhub-vista-dashboard/src/components/reports/EventsReport.tsx`; `EventOriginCard.tsx`; `hooks/venue/queries/venueReportBlocks.ts`
- palavras-chave ou simbolos de busca: `VISIT`, `approved`, `proposalId`, `VIEW_VENUE_ANALYSIS`, `ReportAuthorizer`, `ReportBlock`, `EventsReport`
- testes provaveis: spec da funcao pura (futura e sem orcamento fora da taxa; duas visitas no mesmo orcamento contam uma vez; mediana so quando o fechamento nasce depois da visita); use case recusa quem nao tem `VIEW_VENUE_ANALYSIS`; teste do card com numeros e vazio
- nao ler por padrao: `security`; `topics/` alem de `reports-and-kpis.md`; metricas do link tree; spec de origem dos eventos alem do padrao de bloco que este request ja cita

## Contexto informado na entrada

Pedido em chat, na aba EVENTO dos relatorios. Falta um card de estudo de visitas, com a porcentagem das visitas que converteram. A conversa fechou o que o schema sustenta.

Visita da agenda e `DateEvent` com `type = VISIT`, com `proposalId` opcional. Fechar e `Proposal.approved = true`. Agendar visita nao marca `approved`. Marcam `approved` os tipos `EVENT`, `PRODUCTION` e `BARTER` no mesmo dia, e `OVERNIGHT`, `PRODUCTION` e `BARTER` no pernoite. Nao ha campo de compareceu, faltou ou cancelou. Apagar a visita remove a linha. O historico so guarda o texto de que a visita foi agendada.

A ocupacao ja mede horas de `VISIT`. Este card mede conversao.

## Problema atual

A aba EVENTO nao diz quantas visitas do ano viraram evento fechado, nem como isso se compara com quem fechou sem visitar.

## Objetivo da mudanca

Na aba EVENTO, o operador ve, no ano selecionado, a porcentagem dos orcamentos com visita ja realizada que fecharam, ao lado do volume, da comparacao com quem nao visitou e da mediana de dias ate o fechamento.

## Escopo inicial percebido

Um bloco agregado no padrao de `/venue/reports/*` e um card na aba EVENTO. Sem coluna nova. O ano da visita e o `startDate` em componente UTC, o mesmo wall-clock da ocupacao.

## Itens incluidos neste request

- taxa = orcamentos com pelo menos uma visita ja realizada no ano e `approved = true`, divididos pelos orcamentos com visita ja realizada no ano
- volume: visitas realizadas, futuras (`startDate` ainda nao chegou) e sem `proposalId`
- comparacao: taxa de `approved` das propostas com `startDate` no ano que tem alguma visita, contra as que nao tem
- mediana de dias entre o `startDate` da visita e o `createdAt` do `DateEvent` de fechamento (`EVENT`, `OVERNIGHT`, `PRODUCTION` ou `BARTER`), so quando esse `createdAt` e posterior a visita
- contagem, ao lado da taxa, de quem ja estava fechado antes da visita, fora dessa mediana

## Requisitos implicitos ja visiveis

- a unidade da taxa e o orcamento, nao a linha da agenda
- visita futura e visita sem orcamento entram no volume e ficam fora da taxa
- taxas em fracao 0–1; o front formata, como nos blocos atuais
- seguir envelope, filtro de ano, `VIEW_VENUE_ANALYSIS` e card com carregamento, erro e vazio
- atualizar `project/api-endpoints.md` e `topics/reports-and-kpis.md` no mesmo contrato dos outros `GET /venue/reports/*`
- a execucao futura e multi-repo; depois da spec, derivar com `spec-driven/spec-repo-split-prompt.md`

## Casos de erro e borda ja percebidos

- duas visitas no mesmo orcamento contam um orcamento
- visita em dezembro para evento em janeiro entra no ano da visita
- fechamento anterior a visita continua em `approved` na taxa e fica fora da mediana
- visita com `endDate <= startDate` nao muda a taxa: a conta usa `startDate` e o vinculo com o orcamento
- ano sem visita realizada mostra vazio na taxa, com o volume que existir

## Dependencias

- `DateEvent.type = VISIT` e `Proposal.approved` ja gravados
- aba EVENTO e permissao `VIEW_VENUE_ANALYSIS` ja existentes

## Restricoes e cuidados

- resposta agregada, sem id de proposta, nome ou contato
- sem migration e sem escrever no banco
- rota autenticada, no mesmo gate dos outros blocos de relatorio
- nao misturar com abertura de link nem com o formulario publico

## Perguntas em aberto

- O card tambem quebra a taxa por `trafficSource`? Premissa: nao. A v1 fica nos quatro numeros. Origem dos eventos ja tem card proprio.
- "Com visita" na comparacao exige a visita dentro do ano, ou qualquer visita da proposta? Premissa: qualquer `VISIT` ligado a proposta com `startDate` no ano.

## Prioridade sugerida

Media. Melhora a leitura da aba EVENTO e nao desbloqueia outro fluxo.

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: capacidade nova de relatorio, com endpoint, coorte de visita e tela, nos dois repositorios. A formula ja esta fechada, mas a entrega se quebra em funcao pura, use case e card.

## Sugestao de slug da spec

- `framework_core/specs/2026-12-05-estudo-de-visitas/`

## Sugestao de nome do arquivo

- `estudo-de-visitas-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-05-estudo-de-visitas/`
- entrada publica recomendada: `fw:split`
- derivacao repo-local: `necessaria` depois da spec, com `spec-driven/spec-repo-split-prompt.md`
