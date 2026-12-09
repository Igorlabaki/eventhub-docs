# Design

## Visao geral da solucao

O modal "Alterar orcamento" troca o numero de horas por dois selects, inicio e fim. A lista e a de `generateTimeOptions(openingHour, closingHour)` em `ClientPerPersonProposalForm`. O `PUT` publico passa a receber esses relogios, monta `startDate` e `endDate` com o `transformDate` que ja existe e segue o calculo atual.

Passada transversal:

- architecture: nao. O mesmo `PUT /proposal/presentation/:proposalId/recalculate` muda o corpo; nao ha fronteira nova nem ADR.
- database: nao. `startDate` e `endDate` ja persistem o intervalo. Sem migration.
- design: sim. Dois selects, texto da faixa, erro no campo e os bloqueios que o modal ja tem.
- observability: nao. Sem metrica nova. O historico da proposta continua o rastro.
- security: sim. A rota publica grava horario e valor. A faixa vale no servidor. A resposta nao leva tabela de preco.
- patterns `rules/06`: nao. Sem fila, cache ou retry novo. A chave de revisao e o `expectedUpdatedAt` da locacao por categoria permanecem.

## Componentes e modulos impactados

- `art56_server_v3/src/zod/proposal/recalculate-public-proposal-schema.ts`
- `art56_server_v3/src/use-cases/proposal/recalculate-public-proposal/use-case-recalculate-public-proposal.ts`
- testes desse use case, do schema e do controller
- `eventhub-vista-dashboard/src/components/proposal/RecalculateProposalDialog.tsx`
- `eventhub-vista-dashboard/src/services/proposal.service.ts` no tipo de `recalculatePublicProposal`
- `eventhub-vista-dashboard/src/pages/ProposalView.tsx`, so para passar `openingHour` e `closingHour` de `house`
- lista extraida para um helper em `eventhub-vista-dashboard/src/lib/`, importada pelo formulario publico e pelo modal

## Reuso previsto

- `transformDate` com `date`, `startHour` e `endHour`; nao somar horas em cima do inicio antigo
- `calcProposalAmounts` e `quoteRental` recebem as datas novas e nao ganham formula
- `quoteServiceLines` segue com as horas e a cortesia ja gravadas, `courtesyMode: "clamp"`
- bloqueios de aprovado, pago e mais de um dia, e as mensagens `CONFIRMED_MESSAGE` e `MULTI_DAY_MESSAGE`
- previa `preview` e `reviewKey` quando existe `rentalPricing`
- `generateTimeOptions` do formulario publico, movida para `src/lib/venue-time-options.ts` sem mudar o resultado

Alternativa descartada: manter `hours` no corpo e derivar o fim no cliente. O inicio continuaria fixo para quem chamasse a API direto.

Alternativa descartada: input `type="time"` livre, como o modal de opcao publicada. A casa define a grade de 30 minutos.

## Contratos e dados

`PUT /proposal/presentation/:proposalId/recalculate`

```json
{
  "date": "YYYY-MM-DD",
  "guestNumber": 1,
  "startHour": "HH:mm",
  "endHour": "HH:mm",
  "preview": true,
  "reviewKey": "64 hex"
}
```

`preview` e `reviewKey` continuam opcionais e exclusivos do fluxo de revisao. `hours` sai do schema. `discountPercent` no corpo continua ignorado.

`startHour` e `endHour` casam `^([01]\d|2[0-3]):(00|30)$`.

Faixa, a mesma de `generateTimeOptions`:

- minuto so 00 ou 30, hora de 00 a 23
- sem abertura e sem fechamento: 00:00 a 23:30
- so uma ponta cadastrada: a que falta e 00:00 na abertura ou 24:00 no fechamento
- as duas cadastradas: o minuto do horario fica entre as duas pontas, inclusive
- se nenhuma meia hora cabe, a faixa e vazia

Gravacao:

- se `startHour` e `endHour` forem os relogios ja gravados, a faixa nao barra
- se um dos dois diferir, os dois enviados precisam estar na faixa; faixa vazia recusa horario novo
- fim em minutos precisa ser maior que o inicio, no mesmo dia civil
- a excecao atual de locacao por hora que termina 00:00 no dia seguinte sai desta rota e cai em `MULTI_DAY_MESSAGE`
- `unchanged` do desconto passa a exigir o mesmo dia, os mesmos convidados e os mesmos instantes de inicio e fim
- historico: "Cliente atualizou data, horario e convidados pelo link", mais o sufixo de desconto removido que ja existe

Mensagens novas, em portugues, no corpo 400:

- fora da faixa, com as duas pontas: `O horário precisa ficar entre {abertura} e {fechamento}.`
- so uma ponta: a mensagem cita a ponta que existe
- faixa vazia: `O horário da casa não forma uma faixa no mesmo dia. Para mudar o horário, fale com a equipe.`
- fim que nao e posterior: `O horário de fim deve ser posterior ao horário de início.`

O modal repete a faixa vazia antes do envio. Os outros erros de campo nascem do Zod. Erro do servidor usa a mensagem do 400, como o modal ja faz.

Resposta `data` permanece a atual: datas, convidados, base, horas extras, desconto e a composicao de locacao. Sem preco de catalogo.

## Falhas, casos de borda e invariantes

- o select inclui o relogio gravado quando ele nao esta na faixa, para o campo nao abrir vazio
- duracao de meia hora nao vira hora extra inteira, porque `calcEventDuration` arredonda para baixo
- servico por hora acima da duracao nova falha com `serviceHoursOverEventMessage`; a linha nao e encurtada
- falha de rede nao altera o total mostrado
- dois cliques usam a chave de revisao ja existente; conflito `P2025` continua a mensagem de recalcular de novo

## Decisoes arquiteturais importantes

- a regra da faixa mora no helper do frontend e numa funcao no use case, com os mesmos exemplos de teste; nao ha pacote compartilhado entre os repos
- o painel pode gravar horario fora da faixa; o link so impede o cliente de escolher outro fora da faixa
- nao ha schema, allowlist nova nem fechamento da rota

## Riscos e mitigacoes

- tela e servidor divergirem na meia hora: os testes dos dois lados usam 10:00-22:00, 09:30 recusado, 22:00 aceito, e fechamento 02:00 com abertura 18:00 sem opcao
- pagina antiga mandar `hours`: o schema responde 400; a publicacao e conjunta
- desconto cair ao deslocar o horario: e a premissa; o aviso de desconto que o modal ja mostra continua

## Rollout, observabilidade e rollback

- publicar a API e o frontend no mesmo passo
- o historico da proposta e o sinal de que o cliente alterou
- rollback: voltar os dois deploys; nao ha migration para desfazer

## Estrategia de validacao

- `npm test -- --run` no backend, no spec de `recalculate-public-proposal`
- `npm test` no frontend, no helper da lista e no modal
- no browser, em `/proposal/:id/view`: par dentro da faixa atualiza horario e total; horario fora nao grava; aprovado ou pago explica o bloqueio

## Fontes

- `product/02-business-rules.md#Proposal` e `#Precificacao`
- `topics/pricing-and-proposal-calculation.md` pipeline, desconto e a linha do `PUT` publico
- `project/project-decisions.md#D-06`
- `project/api-endpoints.md` a linha do `PUT .../recalculate`
- `topics/auth-and-security.md` rotas publicas intencionais
- `ClientPerPersonProposalForm` `generateTimeOptions`; `calc-event-duration.ts`; use case `recalculate-public-proposal`
