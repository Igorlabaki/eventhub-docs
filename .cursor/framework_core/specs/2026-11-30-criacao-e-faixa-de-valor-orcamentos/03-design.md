# Design — Coluna de criacao e faixa de valor na lista de orcamentos

## Visao geral da solucao

`GET /proposal/list` passa a devolver `createdAt` e a aceitar `createdWithinDays` e `maxAmount`. A pagina de orcamentos mostra a coluna, um select de idade e dois campos no lugar do arraste. A lista de eventos nao muda.

A idade e `createdAt >= agora - N * 24h`, com N em 7, 15, 30 ou 60. Ela se soma ao intervalo wall-clock de `startDate`. O use case calcula o intervalo absoluto e o repositorio so aplica `createdAt` nesse intervalo, em `list`, `summarize` e `summarizeWindow`.

Minimo e maximo seguem o caminho de `minAmount`: `list` e `summarize`. `summarizeWindow` nao recebe nenhum dos dois. Por isso o Valor no mes, `daily.amount`, `amountMax` e `change.monthAmount` ignoram a faixa e acompanham a idade.

## Componentes e modulos impactados

- `art56_server_v3/src/zod/proposal/list-proposal-query-schema.ts` — `createdWithinDays` e `maxAmount`
- `art56_server_v3/src/use-cases/proposal/list-proposal/use-case-list-proposal.ts` — corte, faixa invertida e janela anual
- `art56_server_v3/src/repositories/interface/proposal-repository-interface.ts` — `ProposalListRow.createdAt`, `maxAmount` e o intervalo de `createdAt` em `ListProposalDbQuery` e na query da janela
- `art56_server_v3/src/repositories/in-prisma/proposal-in-prisma-repository.ts` — `select`, `where` e o SQL de `summarize` e `summarizeWindow`
- `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx` — select, dois campos, fim do slider
- `eventhub-vista-dashboard/src/components/proposal/ProposalTable.tsx` — coluna e ordenacao so com `kind="budgets"`
- `eventhub-vista-dashboard/src/services/proposal.service.ts` e `src/types/proposal.ts` — parametros novos
- `eventhub-vista-dashboard/src/pages/VenueEvents.tsx` — nao muda; o tipo de ordenacao da tabela precisa continuar aceitando o conjunto atual

## Reuso previsto

- `blankToUndefined`, a validacao de `minAmount` e o `emptyList` de dia invalido
- `sort` com desempate por `id`
- `toLocaleDateString("pt-BR")`, ja usado em `ProposalDetails.tsx` para "Data do orcamento"
- `changeSort` de `VenueBudgets.tsx`: troca de coluna volta a `asc`
- o select pill de Status para o select "Criado ha"
- `ProposalTable.test.tsx` para a coluna condicionada a `kind`

## Contratos e dados

- `createdWithinDays`: ausente, vazio ou omitido nao filtra. Presente so aceita 7, 15, 30 ou 60. Qualquer outro inteiro, ou texto, responde 400.
- Corte atual: `createdAt >= now - N * 86_400_000`, sem teto. O relogio e o do servidor.
- Ano anterior, so quando `summary` pede a comparacao: `createdAt >= now - 1 ano - N dias` e `createdAt < now - 1 ano`, junto com o mes do evento ja recuado. Sem `createdWithinDays`, a comparacao anual fica como hoje.
- `maxAmount`: mesma coercao de `minAmount` (vazio vira ausente; negativo ou nao numerico responde 400; 0 e valido). `totalAmount <= maxAmount` em `list` e `summarize`.
- `minAmount > maxAmount`, ambos presentes: o use case devolve a lista vazia de dia invalido, sem consultar o banco.
- `sortBy` ganha `createdAt`. O padrao continua `startDate`.
- A linha passa a incluir `createdAt` no `select`. O indice usado continua `@@index([venueId, startDate])`. Sem indice novo: o mes do espaco ja limita o conjunto, e a tela sempre manda mes e ano.
- `amountMax` permanece na resposta. A lista de eventos ainda usa esse numero como ponta do arraste.

## Falhas, casos de borda e invariantes

- idade e faixa valem para o `count` da paginacao, nao so para as 10 linhas
- `summarizeWindow` recebe a idade e nao recebe `minAmount` nem `maxAmount`
- `daily.count` e `daily.conversionRate` seguem idade e faixa; `daily.amount` segue so a idade
- trocar mes ou ano limpa minimo e maximo; nao limpa "Criado ha"
- faixa invertida na tela: nao chama `fetchProposals` e mostra o aviso junto dos campos; a tabela permanece a ultima resposta valida
- campos enviados no blur e no Enter
- coluna, skeleton e `colSpan` so quando `kind="budgets"`
- `createdAt` invalido na celula renderiza `-`

## Decisoes arquiteturais importantes

- a janela de idade e rolante, em horas, e nao um dia de calendario. `D-06` deixa wall-clock para `startDate`.
- a comparacao anual recua a janela um ano. Sem esse recuo, o ano anterior cairia inteiro fora de "ultimos N dias" e o percentual do card zeria.
- nao ha feature flag. A API nova convive com a tela antiga porque os parametros sao opcionais e o campo extra na linha e ignorado.
- alternativa descartada: indice `(venueId, createdAt)`. Nao ha medicao de query lenta, e o filtro de mes ja entra por `(venueId, startDate)`.

## Riscos e mitigacoes

- aplicar `maxAmount` em `summarizeWindow` faria o Valor no mes cair junto com a faixa. O parametro nao entra nessa query.
- ordenar `createdAt` antes da API aceitar o valor responde 400. `T-02` so anda depois de `T-01`.
- a lista de eventos compartilha `ProposalTable`. A coluna fica atras de `kind="budgets"`.

## Rollout, observabilidade e rollback

- ordem: API e docs, depois a tela
- sem dashboard novo. O teste do use case e a prova de contrato
- rollback da tela: voltar o arraste e omitir os parametros. Rollback da API: os parametros extras deixam de ser lidos; a coluna some junto com a tela

## Passada transversal

- architecture: nao. O mesmo `GET /proposal/list` e a mesma pagina; sem fronteira nova
- database: sim na query, nao no schema. Sem migration e sem indice novo; vale `D-09`
- design: sim. Coluna, select de idade, dois campos e o aviso de faixa invertida
- observability: nao. Sem servico novo; a lista ja devolve os numeros que provam o corte
- security: nao. A rota segue com JWT; `createdAt` nao abre superficie nova
- patterns/06: nao ha gatilho novo. A listagem continua paginada; sem retry, fila, cache nem corrida

## Estrategia de validacao

- `T-01`: `npm test -- --run` em `use-case-list-proposal.spec.ts`, mais o schema
- `T-02`: `ProposalTable.test.tsx` para a coluna e a ausencia dela em eventos; a pagina de orcamentos no browser, com idade, faixa e a lista de eventos ainda no arraste
- docs de contrato atualizados na `T-01`, antes da tela depender deles

## Fontes determinantes

- `project/project-decisions.md#D-06`, `#D-07`, `#D-09`
- `docs/referencias/API_CONTRACTS.md#GET /proposal/list`
- `art56_server_v3/prisma/schema.prisma` modelo `Proposal`
- `art56_server_v3/src/use-cases/proposal/list-proposal/use-case-list-proposal.ts` e o teste que exige `minAmount` fora de `summarizeWindow`
- `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx`, `ProposalTable.tsx`, `ProposalDetails.tsx`
- `framework-libs/design/index.md#Formularios e fluxos de entrada`
