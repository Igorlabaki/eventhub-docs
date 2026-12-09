# Design

## Visão geral da solução

O backend acrescenta `contractedCount` a cada serviço da listagem somente para quem tem `VIEW_VENUE_SERVICES` naquele espaço. O frontend tira os três selects e escolhe o mais e o menos contratado no catálogo já carregado.

## Passada transversal

- architecture: não. Continua no `GET /service/list` do domínio `service`, sem serviço novo nem outro fluxo.
- database: sim, só como leitura. Sem schema, migration ou índice. A conta usa `proposalId` e `serviceId` das propostas aprovadas do espaço.
- design: sim. Saem três selects e muda o conteúdo de dois cards, inclusive vazio, empate e nome longo.
- observability: não. Não há serviço nem sinal novo. A falha da listagem já aparece na tela.
- security: sim, na borda da listagem pública. Sem a permissão de ver os serviços do espaço, a resposta não leva a contagem. Não é pagamento, PII nem webhook.
- patterns `rules/06`: não. Leitura síncrona, sem fila, cache, retry ou escrita concorrente.

## Componentes e módulos impactados

- `art56_server_v3`: `GET /service/list`, o use case de listagem, o repositório de serviço e `ServiceAuthorizer`.
- `eventhub-vista-dashboard`: `service-list.tsx`, `service-catalog.ts`, o tipo `Service` e a store que já guarda `serviceList`.
- `project/api-endpoints.md`: a linha de `GET /service/list` passa a dizer que `contractedCount` é condicional.

## Reuso previsto

- `useServiceStore.fetchServices` continua a única origem do catálogo. O campo novo viaja no mesmo `Service`.
- `readListFilter` já ignora chave que saiu do default. Reduzir o filtro a `{ q: "" }` aposenta cobrança, foto e ordem gravadas.
- A ideia de "propostas distintas" é a de `functions/report-service-adherence.ts`, sem o filtro de ano e sem a permissão de relatórios.
- O cartão visual continua o das KPIs atuais da tela, no padrão de Contatos.

## Contratos e dados

`GET /service/list?venueId` permanece público e 200.

Com `VIEW_VENUE_SERVICES` no espaço pedido, cada item de `data.serviceList` ganha `contractedCount: number`. Serviço sem proposta aprovada recebe 0.

Sem usuário, com token inválido, sem a permissão ou com permissão de outro espaço, o item segue como hoje: o campo não existe. A listagem não passa a responder 401 ou 403 por causa da contagem.

A leitura, no repositório, seleciona só `serviceId` e `proposalId` onde a proposta está aprovada naquele `venueId` e o serviço também pertence a esse `venueId`. Uma função pura conta `proposalId` distintos por `serviceId`. Não usar `groupBy` com `_count`: `ProposalService` não é único por proposta e serviço, e a contagem de linhas dobraria a proposta.

O painel envia o Bearer quando há `@EventHub:token`. Quem consulta a tela já precisa de `VIEW_VENUE_SERVICES`.

## Falhas, casos de borda e invariantes

- Proposta não aprovada, de outro espaço, ou serviço de outro espaço não entra.
- Duas linhas do mesmo serviço na mesma proposta contam uma vez.
- Cortesia e valor zero contam. A presença da linha basta.
- Não há corte por ano. O relatório de adesão continua sendo outra leitura.
- Ranking no cliente, com o mesmo collator `pt-BR` já usado na grade. Maior contagem primeiro no mais contratado; menor no menos contratado; empate pelo nome A–Z.
- Maior contagem zero, ou catálogo vazio: **Nenhum** nos dois cards, sem nome.
- Campo ausente em qualquer item: **—** nos dois cards, sem tratar ausência como zero.
- A busca não entra no ranking.
- Nome do card: no máximo duas linhas. A contagem ao lado do nome é `1 contrato` ou `N contratos`.

## Decisões arquiteturais importantes

- O número mora na listagem que o painel já busca, não num endpoint novo. A tela não ganha uma segunda fonte de estado.
- O campo fica de fora da resposta pública. `D-05` impede confiar no `ProtectedRoute`.
- `ServiceAuthorizer.assert` continua exigindo edição. A listagem ganha uma consulta que devolve falso, sem lançar, quando não há `VIEW_VENUE_SERVICES`.
- Sem migration. Os índices atuais de `Proposal.venueId`, `ProposalService.proposalId` e `ProposalService.serviceId` bastam. `approved` não tem índice próprio; o recorte é um espaço.

Alternativas descartadas: contar no browser a partir dos orçamentos, porque a tela não carrega esse volume; reutilizar o relatório de adesão, porque a permissão e o ano são outros; colocar o campo sempre na resposta, porque `GET /service/list` não tem `ensureAuthenticate`.

## Riscos e mitigacoes

- Vazar o volume na rota pública: teste negativo sem usuário e com permissão de outro espaço.
- Confundir ausência com zero: o card mostra **—** quando o campo não veio.
- API nova no ar antes do painel: o campo extra não quebra o parser atual. O painel novo, antes da API, mostra **—**.

## Rollout, observabilidade e rollback

Publicar a API antes do painel. Sem métrica nova. Reverter o painel devolve os filtros e os cards de preço; reverter a API só faz os cards novos caírem em **—**.

## Estratégia de validação

`T-01`: Vitest do use case com propostas aprovadas, em aberto, duplicadas e de outro espaço, mais a omissão do campo. `T-02`: Vitest do filtro, do ranking e do markup dos cards; no navegador, a tela sem os três selects e com os nomes nos cards. Build e lint do que a task mudar. Atualizar a linha do endpoint em `project/api-endpoints.md` na `T-01`.

## Fontes que fecharam o desenho

- `topics/pricing-and-proposal-calculation.md`, estado `approved`
- `topics/reports-and-kpis.md`, adesão por propostas distintas e a diferença de permissão
- `project/project-decisions.md`, `D-02` e `D-05`
- `art56_server_v3/src/router/service.ts` e `service-authorizer.ts`
- `framework-libs/design/rules/07_data_display_and_dashboards.md`, número com contexto
- `framework-libs/security/index.md`, leitura de auth quando a resposta passa a depender de permissão
