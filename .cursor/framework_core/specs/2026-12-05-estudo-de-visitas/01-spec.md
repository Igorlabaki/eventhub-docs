# Spec — Estudo de visitas

## Problema

A aba EVENTO mede horas de visita na ocupacao e nao diz se a visita virou evento fechado.

## Objetivos

Na aba EVENTO, no ano selecionado, o operador ve a porcentagem dos orcamentos com visita ja realizada que fecharam, o volume das visitas, a comparacao com quem nao visitou e a mediana de dias ate o fechamento.

## Fora de escopo

- visita da pagina publica (`public_surface_*`)
- comparecimento, falta, cancelamento e quem conduziu a visita
- schema novo ou migration
- quebra por `trafficSource`, categoria, porte, dia da semana ou `knowsVenue`
- ticket e duracao da visita

## User stories ou cenarios principais

- O operador abre Relatorios, aba EVENTO, escolhe o ano e le o card Estudo de visitas.
- Um orcamento com duas visitas no ano conta uma vez na taxa.
- Visita ainda nao iniciada e visita sem orcamento aparecem no volume e ficam fora da taxa.

## Criterios de aceite

- `R-01`: `GET /venue/reports/visits?venueId&year` exige auth e `VIEW_VENUE_ANALYSIS` e devolve o envelope com `type: "VisitStudyReport"`.
- `R-02`: a taxa e orcamentos com visita ja iniciada no ano e `approved = true`, divididos por esses orcamentos; cada orcamento entra uma vez.
- `R-03`: o volume parte as linhas `VISIT` do ano em realizadas, futuras e sem orcamento, sem contar a mesma linha em dois grupos.
- `R-04`: quem ja estava fechado antes da visita entra na taxa e numa contagem ao lado, e fica fora da mediana.
- `R-05`: a mediana usa so o fechamento cujo instante de parede e posterior a visita ancora, em dias civis.
- `R-06`: a comparacao usa propostas com `startDate` no ano; "com visita" e qualquer `VISIT` ligado a proposta, em qualquer data.
- `R-07`: taxas sao fracao 0–1 ou `null` quando o denominador e 0; o payload nao traz id de proposta, nome nem contato.
- `R-08`: `month` e `eventCategory` na query nao filtram este bloco.
- `R-09`: o card na aba EVENTO mostra taxa, volume, comparacao e mediana, com carregamento, erro com tentar de novo e vazio.
- `R-10`: "ja iniciada" e "depois da visita" usam o relogio de parede `America/Sao_Paulo`, nao o instante UTC cru.

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: o mesmo `ReportAuthorizer` dos outros `GET /venue/reports/*` (401, 403, 404); 400 pelo zod quando `year` sai de 2000–2100
- erros e mensagens esperadas: o card reusa `ReportBlock`; taxa sem base usa `formatRate(null)`
- observabilidade minima: nenhuma metrica nova; a prova e o teste da funcao e o card
- concorrencia, idempotencia ou retry: GET idempotente; sem fila
- rollout, fallback ou degradacao: o card some o conteudo so quando nao ha visita no ano nem proposta na comparacao; volume restante continua visivel

## Casos de erro e borda obrigatorios

- caso: visita futura ou sem `proposalId`
  impacto: entra no volume e sai da taxa
  cobertura esperada: `T-01`
- caso: duas visitas no mesmo orcamento
  impacto: uma unidade na taxa
  cobertura esperada: `T-01`
- caso: fechamento anterior a visita, ou aprovado sem `DateEvent` de fechamento
  impacto: o anterior entra em `closedBeforeVisit` e sai da mediana; aprovado sem fechamento fica so na taxa
  cobertura esperada: `T-01`
- caso: visita em dezembro e evento em janeiro
  impacto: a taxa usa o ano da visita
  cobertura esperada: `T-01`
- caso: usuario sem `VIEW_VENUE_ANALYSIS`
  impacto: o agregado nao sai
  cobertura esperada: `T-02`
- caso: ano sem visita e sem proposta na comparacao
  impacto: o card mostra o vazio do bloco
  cobertura esperada: `T-03`

## Impacto esperado

Um endpoint de leitura e um card. A ocupacao, a origem e os outros blocos permanecem.

## Areas impactadas

- `art56_server_v3`: funcao pura, repositorio, use case, rota
- `eventhub-vista-dashboard`: service, hook, card, aba EVENTO
- docs: `project/api-endpoints.md`, `topics/reports-and-kpis.md`

## Restricoes e cuidados

- `DateEvent.startDate` e wall-clock (`D-06`); `createdAt` do fechamento e instante real
- sem escrever no banco
- tipos de fechamento = grupo `events` da ocupacao: `EVENT`, `OVERNIGHT`, `PRODUCTION`, `BARTER`

## Dependencias

- `DateEvent.type = VISIT` e `Proposal.approved` ja gravados
- aba EVENTO e `VIEW_VENUE_ANALYSIS` ja existentes

## Mapeamento leve requisito -> task -> prova

- `R-02` `R-03` `R-04` `R-05` `R-06` `R-07` `R-10` -> `T-01` -> unitario
- `R-01` `R-08` -> `T-02` -> unitario
- `R-09` -> `T-03` -> unitario

## Perguntas em aberto

Nenhuma bloqueante. Premissas em `02-clarify.md`.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `smart`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `dividir por repo`
- entrada publica recomendada: `fw:split`
