# Clarify — Estudo de visitas

## Perguntas criticas

- A taxa quebra por `trafficSource`? Nao. Premissa do request. Risco se estiver errada: o card fica curto e a origem continua so no card de eventos.
- "Com visita" na comparacao exige visita dentro do ano? Nao. Qualquer `VISIT` da proposta com `startDate` no ano. Risco se estiver errada: a comparacao mistura visita antiga com o ano selecionado.

## Respostas confirmadas

- Visita da agenda e `DateEvent.type = VISIT`. Fechar, para a taxa, e `Proposal.approved = true`.
- Agendar visita nao marca `approved`. Nao ha campo de compareceu ou cancelou.
- O ano da visita e `startDate` no `reportYearRange`, o mesmo wall-clock da ocupacao.
- A unidade da taxa e o orcamento.

## Requisitos implicitos confirmados

- Envelope, zod e `ReportAuthorizer` iguais aos blocos atuais.
- Taxa `null` com denominador 0, formatada no front por `formatRate`.
- `month` e `eventCategory` chegam no schema compartilhado e este bloco ignora os dois, como a origem dos eventos.

## Premissas assumidas

- Volume e particao das linhas `VISIT` com `startDate` no ano: sem `proposalId` (qualquer data); com orcamento e `startDate >= agora` (futuras); com orcamento e `startDate < agora` (realizadas). Uma linha entra num grupo so.
- "Agora" e o relogio de parede `America/Sao_Paulo` (`REPORT_TIME_ZONE`), escrito como componentes UTC, igual ao wall-clock da agenda. `startDate` igual a esse instante ainda e futura.
- Visita ancora do orcamento: a `VISIT` realizada mais cedo no ano.
- Fechamento: o `DateEvent` mais cedo entre `OCCUPANCY_GROUPS.events`. "Depois" compara o `createdAt` convertido para o mesmo relogio de parede com o `startDate` da ancora, estrito `>`.
- Dias da mediana: dia civil desse `createdAt` em `America/Sao_Paulo` menos o dia civil UTC do `startDate` da ancora. Reusa `median` de `report-lead-time.ts`.
- Aprovado sem nenhum fechamento conta na taxa, nao em `closedBeforeVisit` e nao na mediana.
- Proposta citada pela visita e ausente na leitura fica fora da taxa; a linha segue no volume pelo `proposalId` e pela data. O `onDelete: Cascade` torna isso raro.
- Card vazio so quando as tres contagens de volume sao 0 e as duas populações da comparacao sao 0.
- Posicao do card: abaixo de `ServiceAdherenceCard`, largura inteira, antes de `EventOriginCard`.

## Perguntas de erro e borda ainda abertas

Nenhuma. As bordas de `01-spec.md` ja tem premissa aqui.

## Itens bloqueantes

Nenhum.

## O que pode seguir mesmo com lacunas

A formula, o contrato e a tela. Nao ha pergunta de negocio esperando resposta.
