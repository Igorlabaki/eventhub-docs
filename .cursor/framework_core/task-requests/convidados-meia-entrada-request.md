# Solicitacao da Tarefa

## Nome sugerido da tarefa

Convidados que pagam meia na locação

## Resumo da solicitacao

No orçamento por pessoa do painel, ao lado de **Convidados isentos**, um campo informa quantas pessoas pagam meia. Cada uma entra na locação pela metade do preço por pessoa.

## Context Pack

- frente principal: cálculo da locação no orçamento por pessoa (criação, edição e opções)
- superficie sensivel: sim (preço cobrado da locação; não é pagamento, webhook nem PII)
- risco principal: a base da locação e da hora extra divergirem da regra já usada para isentos
- repos tocados: `art56_server_v3`, `eventhub-vista-dashboard`
- fora de escopo operacional: formulário público do cliente, PDF, contrato, desconto, preço negociado e deploy da coluna na `main` do PlanetScale
- prova minima desta execucao: com 80 convidados, 70 isentos e 4 de meia, a locação cobra 6 inteiras mais 4 metades; isentos + meia acima de 80 é recusado; o texto do campo mostra inteira, meia e isentos
- criterio de escalada: já é faixa C; se a meia tiver de valer em diária, no link do cliente ou com percentual diferente de 50%, a spec absorve isso antes de codar
- nivel de autonomia: `L2`
- camadas: `database`, `design`; sem `security`, `observability` ou `patterns`

## Minimal Read Set

- ler primeiro: `topics/pricing-and-proposal-calculation.md` (entrada de preço do `agent-entrypoint`)
- libs obrigatorias: `framework-libs/database/index.md`, `framework-libs/design/index.md`
- documentos obrigatorios: `project/agent-entrypoint.md#Regras de ouro`, `project/planetscale.md`, `specs/2026-12-03-isencao-convidados-orcamento/00-overview.md#Objetivo`
- caminhos candidatos: `art56_server_v3/src/functions/proposal-amounts.ts`, `eventhub-vista-dashboard/src/components/proposal/GuestExemptionField.tsx`
- palavras-chave ou simbolos de busca: `exemptGuestCount`, `payingGuests`, `GuestExemptionField`, `supportsGuestExemption`
- testes provaveis: `art56_server_v3/src/functions/proposal-amounts.spec.ts`; teste do campo no painel
- nao ler por padrao: `security`; specs de desconto, cortesia de hora extra e preço negociado

## Contexto informado na entrada

No formulário do painel, **Convidados** e **Convidados isentos** ficam lado a lado. No exemplo, 80 convidados e 70 isentos, com o aviso "10 de 80 convidados pagantes na locação". O pedido é mais um input: pessoas que pagam meia.

A isenção já existe só em `PER_PERSON` e `PER_PERSON_HOUR`. A locação usa `convidados − isentos`. A spec [Convidados isentos na locação](../specs/2026-12-03-isencao-convidados-orcamento/00-overview.md) está em execução.

## Problema atual

Dá para zerar a locação de uma pessoa, mas não para cobrar metade. Quem paga meia hoje só entra como isento ou como pagante inteiro.

## Objetivo da mudanca

No painel, com convidados, isentos e meia informados, a locação cobra o preço cheio de quem não é isento nem meia, e metade do preço por pessoa de quem é meia.

## Escopo inicial percebido

Campo no painel (criação por pessoa, edição e opções), quantidade persistida e a mesma conta na cotação, na criação, na edição e no recálculo. Coluna nova aditiva, no mesmo estilo de `exemptGuestCount`.

## Itens incluidos neste request

- input **Convidados meia** ao lado dos isentos, nas mesmas modalidades
- quantidade inteira persistida na proposta e nas opções
- locação e hora extra usando inteira mais metade da meia
- texto de ajuda com inteira, meia e isentos
- leitura dessa quantidade onde a proposta já mostra isentos

## Requisitos implicitos ja visiveis

- meia é 50% do preço unitário da locação, não um percentual livre
- isentos e meia somados não passam do total de convidados
- zero é válido e equivale a não usar o campo
- o rótulo `R$ / pessoa` continua sobre o total de convidados
- formulário público do cliente não ganha o campo nesta entrega
- migration de produção é aditiva e não entra na `main` sem aprovação nomeada

## Casos de erro e borda ja percebidos

- meia ou isentos acima do total, valor quebrado ou negativo: recusar, como a isenção já recusa
- modalidade sem isenção (`PER_DAY`, `PER_PERSON_DAY`): o campo não aparece e quantidade maior que zero é recusada
- meia ímpar: a metade do preço pode cair em centavos; a conta não pode arredondar uma pessoa para inteira
- proposta antiga sem o campo: tratar como zero

## Dependencias

A isenção de convidados já está no código e na spec `2026-12-03-isencao-convidados-orcamento`. A meia acompanha esse contrato; não redefine a isenção.

## Restricoes e cuidados

- não criar outra fórmula de locação fora de `proposal-amounts`
- não aplicar DDL direto na `main`; deploy request só com aprovação nomeada
- a execução futura é multi-repo e pode ser derivada com `tasking/task-request-repo-split-prompt.md` depois da spec

## Perguntas em aberto

- O rótulo do campo é "Convidados meia"? Premissa: sim.
- Meia conta também na hora extra da locação? Premissa: sim, na mesma base da locação.
- As opções do orçamento guardam a quantidade, como os isentos? Premissa: sim.
- A coluna sobe para a `main` nesta entrega? Premissa: não. Fica no repositório até aprovação nomeada.

## Prioridade sugerida

Média. Completa a isenção que já está no painel; não desbloqueia outro fluxo.

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: coluna nova, mudança de preço e contrato entre API e painel (criação, edição, cotação, recálculo e opções). Não cabe numa task isolada.

## Sugestao de slug da spec

- `framework_core/specs/2026-12-04-convidados-meia-entrada/`

## Sugestao de nome do arquivo

- `convidados-meia-entrada-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `spec-driven`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-04-convidados-meia-entrada/`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `fw:split` após a spec canônica
