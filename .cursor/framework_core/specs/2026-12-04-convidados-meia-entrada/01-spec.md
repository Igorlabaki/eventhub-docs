# Spec — Convidados que pagam meia na locação

## Problema

No orçamento por pessoa o dono informa quantos convidados não pagam a locação. Quem paga metade hoje só cabe como isento ou como pagante inteiro.

## Objetivos

No painel, ao lado dos isentos, uma quantidade de meia faz a locação e a hora extra cobrarem 50% do preço unitário por essa pessoa. A quantidade persiste, volta na edição e aparece onde a proposta já mostra isentos.

## Fora de escopo

- formulário público de captação
- percentual livre, diferente de 50%
- meia em `PER_DAY`, `PER_PERSON_DAY` ou `TIERED`
- quantidade de serviço, lotação, agenda ou serviço obrigatório
- desconto percentual, preço negociado, cortesia de hora extra e total digitado à mão
- deploy da coluna na `main` do PlanetScale

## User stories ou cenarios principais

- Com 80 convidados, 70 isentos e 4 de meia, a locação cobra 6 inteiras e 4 metades.
- Proposta antiga, sem o campo, continua cobrando como hoje.
- No link, a linha de convidados da locação inclui a meia quando ela for maior que zero.

## Criterios de aceite

- `R-01`: Em criação, edição e opções, `PER_PERSON` e `PER_PERSON_HOUR` mostram **Convidados meia** ao lado de **Convidados isentos**. Fora dessas modalidades o campo não aparece.
- `R-02`: Meia e isentos são inteiros de zero até o total. A soma dos dois não passa do total. Valor maior, negativo, fracionado ou a soma estourada aparece no campo e impede salvar.
- `R-03`: A base da locação é `(convidados − isentos − meia) × unitário + meia × unitário / 2`. `PER_PERSON_HOUR` usa essa base na parcela por hora. A hora extra, quando a tarifa nasce dessa base, usa a mesma base.
- `R-04`: Lotação, agenda, serviços obrigatórios e quantidade de serviço por pessoa continuam no total de convidados.
- `R-05`: Piso e desconto percentual continuam na etapa em que o pipeline já os aplica. Total digitado à mão continua vencendo o pipeline.
- `R-06`: Se o total de convidados cair abaixo de isentos + meia, o campo mostra erro. A quantidade não é reduzida sozinha no painel.
- `R-07`: Salvar e reabrir devolve a meia. Proposta e opção antigas equivalem a zero. Com meia maior que zero, o painel e o link mostram inteira, meia e isentos. Com meia zero, o texto atual de pagantes e isentos permanece.
- `R-08`: Só o operador autorizado do espaço grava a meia. O recálculo público não lê meia do corpo; usa a quantidade salva e, se isentos + meia passarem do novo total, reduz a meia primeiro e os isentos depois.

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: mesmas rotas autenticadas da isenção; nenhuma rota nova
- erros e mensagens esperadas: erro no campo, em português, sem mensagem técnica do backend
- observabilidade minima: o 400 de validação já existente basta; sem métrica nova
- concorrencia, idempotencia ou retry: uma gravação por submit; sem fila
- rollout, fallback ou degradacao: coluna `NOT NULL DEFAULT 0`; cliente antigo que omite o campo grava zero

## Casos de erro e borda obrigatorios

- caso: meia ímpar com preço unitário que gera meio centavo
  impacto: a base não pode promover a pessoa a inteira nem inventar arredondamento novo
  cobertura esperada: unitário de `calcProposalAmounts`
- caso: modalidade sem isenção e `halfGuestCount` maior que zero
  impacto: 400, sem gravar
  cobertura esperada: unitário do use case
- caso: corpo público manda `halfGuestCount`
  impacto: o valor enviado é ignorado
  cobertura esperada: unitário do recálculo público
- caso: opção publicada sem a chave
  impacto: leitura trata como zero
  cobertura esperada: teste do payload de opção

## Impacto esperado

O preço da locação passa a distinguir inteira e meia. Serviços e o rótulo `R$ / pessoa` do Total, que divide pelo total de convidados, não mudam.

## Areas impactadas

- `art56_server_v3`: `proposal-amounts`, schemas Zod, criar, editar, cotar, recalcular e opções
- `eventhub-vista-dashboard`: campo no painel, resumo e leitura pública da proposta
- `proposal.halfGuestCount` e a mesma chave no JSON da opção

## Restricoes e cuidados

- a conta mora em `proposal-amounts.ts`
- dinheiro segue `Float`, sem regra nova de arredondamento (`topics/pricing-and-proposal-calculation.md#Riscos registrados`)
- migration aditiva no arquivo Prisma; aplicar na `main` exige aprovação nomeada (`project/planetscale.md`)

## Dependencias

A isenção já está no código e na spec [2026-12-03-isencao-convidados-orcamento](../2026-12-03-isencao-convidados-orcamento/00-overview.md). A meia acompanha esse contrato.

## Mapeamento leve requisito -> task -> prova

- `R-02`, `R-03`, `R-04`, `R-05`, `R-08` -> `T-01` -> unitário
- `R-01`, `R-06`, `R-07` -> `T-02` -> unitário de componente
- `R-01` a `R-08` -> `T-03` -> fluxo no navegador

## Perguntas em aberto

Nenhuma bloqueante. Premissas e o risco de cada uma estão em [02-clarify.md](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: `T-03`
- execucao recomendada: `smart`
- repo-local: `ainda nao`
- review pre-implementacao: `pulada; o lote foi pedido direto`
- proxima acao: `executar task`
- entrada publica recomendada: `fw:run`
