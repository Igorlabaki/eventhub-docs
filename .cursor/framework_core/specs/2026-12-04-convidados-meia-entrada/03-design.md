# Design — Convidados que pagam meia na locação

## Visao geral da solucao

A meia é um inteiro ao lado de `exemptGuestCount`. A base da locação deixa de ser só `convidados − isentos` e passa a ser inteira mais metade da meia. O restante do pipeline (sazonal, meta, piso, desconto, total manual, serviços) não muda de etapa.

Exemplo sem piso, desconto e extras: 80 convidados, 70 isentos, 4 de meia, unitário R$ 100. Inteira = 6. Base = `6 × 100 + 4 × 50` = R$ 800.

## Componentes e modulos impactados

- `art56_server_v3/src/functions/proposal-amounts.ts`: validar a meia e calcular a base
- schemas Zod de quote, create e update per person, e o payload de opção
- use cases de cotação, criação, edição, recálculo público e opções
- `eventhub-vista-dashboard`: `GuestExemptionField` (ou o par ao lado dele), `PerPersonProposalForm`, `ProposalEdit`, `ProposalOptionEditor`, `ProposalView`, `PublishedProposalOptions`
- `proposal-quote-input.ts` e os tipos em `src/types/proposal.ts`

## Reuso previsto

- `supportsGuestExemption` decide onde a meia existe
- `GuestExemptionField` é o modelo visual: label visível, `type="number"`, `min=0`, `step=1`, erro em `aria-describedby`
- a cotação continua a fonte do Total estimado; o formulário não recalcula a locação

## Contratos e dados

Coluna `proposal.halfGuestCount Int @default(0) NOT NULL`, migration Prisma no mesmo formato de `exemptGuestCount`. A opção leva a mesma chave no JSON já usado por `exemptGuestCount`. Ausência da chave vale zero.

Entrada autenticada opcional `halfGuestCount` em `POST /proposal/quote`, `POST /proposal/createPerPerson` e `PUT /proposal/updatePerPerson`. Omitido grava zero.

`payingGuestCount` na resposta da cotação continua `convidados − isentos`. A resposta também devolve `halfGuestCount`. O multiplicador da locação é `(payingGuestCount − halfGuestCount) + halfGuestCount / 2`. O controller que lista chaves da cotação inclui `halfGuestCount`.

Recálculo público: ignorar `halfGuestCount` do corpo. Com o total novo `N`, se `exempt + half > N`, `half = min(half, N)` e `exempt = min(exempt, N − half)`.

Texto:

- meia zero: manter "X de Y convidados pagantes na locação" e, no link, "pagantes · isentos"
- meia maior que zero: "6 inteira · 4 meia · 70 isentos"
- a referência de preço por pagante no link, hoje `basePrice / (convidados − isentos)`, passa a `basePrice / (inteira + meia / 2)` quando esse divisor é maior que zero; com divisor zero, mantém o traço

Atualizar na execução `project/api-endpoints.md#Ajustes de orçamento e opções` e o passo de `calcProposalAmounts` em `topics/pricing-and-proposal-calculation.md#Pipeline atual`.

## Falhas, casos de borda e invariantes

- inteiro, `half >= 0`, `exempt >= 0`, `exempt + half <= guestNumber`
- `half > 0` só com `supportsGuestExemption`; senão 400 "Esta modalidade não permite cobrar meia na locação."
- soma inválida no painel: "Isentos e meia, somados, não passam do total de convidados." O painel não reduz sozinho
- meia zero não altera o preço de uma proposta que só tem isentos
- serviços `PER_PERSON` seguem com `guestNumber`

## Decisoes arquiteturais importantes

- Uma coluna inteira, não uma tabela de faixas. A isenção já provou que a quantidade basta.
- 50% fixo no cálculo, não um percentual no contrato. O pedido é meia, não um desconto livre.
- `payingGuestCount` não muda de sentido. Quem já leu "não isentos" continua certo; a meia é chave nova.
- `ADD COLUMN ... NOT NULL DEFAULT 0` segue a migration de `exemptGuestCount`. A lib de banco chama "not null novo" de incompatível; aqui o default constante preenche a linha antiga e não há backfill nem contract.
- Sem ADR. A fronteira API/painel continua a mesma.

Alternativa descartada: contar meia como 0,5 também na quantidade de serviço. A isenção já fixou serviço no total de pessoas.

Alternativa descartada: campo no formulário público. A captação não recebe isenção.

## Riscos e mitigacoes

- Hora extra com base fracionária cai no `toFixed(0)` que já existe em `calcExtraHourPrice`. O teste de `R-03` fixa o número esperado.
- Opção antiga sem a chave precisa do default zero no leitor, não só na coluna.

## Rollout, observabilidade e rollback

- Arquivo de migration no repositório. Sem deploy request na `main` até aprovação nomeada.
- Publicar a API, que aceita o campo omitido, antes do painel que envia `halfGuestCount`.
- Rollback: tirar o painel primeiro. A coluna pode ficar; zero reproduz o preço antigo.
- Sem métrica nova. O 400 de validação é o sinal.

## Estrategia de validacao

- Vitest em `proposal-amounts.spec.ts`: 6 inteira + 4 meia, meia zero igual ao caso só com isentos, soma acima do total, modalidade sem suporte, hora extra com a base reduzida.
- Vitest do recálculo público: corpo com meia ignorado; clamp reduz a meia antes dos isentos.
- Vitest do campo: modalidades, erro da soma, texto com e sem meia.
- `npx prisma validate`.
- Navegador em `T-03`: 80 / 70 / 4, erro ao passar o total, reabrir a proposta, linha no link.

## Passada transversal

- Arquitetura: não. Contrato aditivo no fluxo que já existe.
- Dados: sim. Coluna aditiva com default zero; sem índice e sem deploy na `main` nesta spec.
- Interface: sim. Campo pareado aos isentos, label visível, erro no próprio campo (`design/rules/06_forms_and_input_ux.md#Validacao`).
- Operação: não. Nenhum serviço novo; o 400 atual cobre a prova.
- Segurança: não muda auth, allowlist nem PII. A rota pública continua sem aceitar a quantidade no corpo.
- Consistência (`patterns/rules/06`): não. Sem retry, fila, cache ou concorrência nova.

## Fontes

- [topics/pricing-and-proposal-calculation.md](../../topics/pricing-and-proposal-calculation.md) — pipeline e `Float`
- [project/planetscale.md](../../project/planetscale.md) — DDL aditiva e aprovação nomeada
- [project/api-endpoints.md](../../project/api-endpoints.md) — ajustes já aceitos em `/proposal/quote`
- spec [2026-12-03-isencao-convidados-orcamento](../2026-12-03-isencao-convidados-orcamento/01-spec.md) — contrato que a meia acompanha
- `framework-libs/database/skills/writing-zero-downtime-migrations.md#1. Classificar a mudanca`
- `framework-libs/design/rules/06_forms_and_input_ux.md`
