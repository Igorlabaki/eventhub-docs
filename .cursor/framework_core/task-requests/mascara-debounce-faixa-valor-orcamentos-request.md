# Solicitacao da Tarefa

## Nome sugerido da tarefa

Mascara de dinheiro e busca ao parar de digitar na faixa de valor

## Resumo da solicitacao

Nos campos Minimo e Maximo da lista de orcamentos, formatar o valor como dinheiro enquanto a pessoa digita e disparar a busca sozinha pouco depois que ela para, sem precisar apertar Enter.

## Context Pack

- frente principal: frontend, campos Minimo e Maximo em `/venue/budgets`
- superficie sensivel: nao
- camadas transversais: `design`; `security` nao; `database` nao; `observability` nao; `patterns` nao
- risco principal: campo vazio virar `R$ 0,00` e filtrar por zero, ou a formatacao reescrever o texto no meio da digitacao e a busca sair com o minimo acima do maximo
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: contrato da API, coluna Criado em, filtro Criado ha, slider antigo e mascaras de preco em outras telas
- prova minima desta execucao: em `/venue/budgets`, digitar em Minimo e Maximo mostra reais formatados a cada tecla; ao parar, tabela e cards filtram sem Enter; apagar o campo tira o filtro e nao busca zero; minimo acima do maximo mostra o erro e nao troca a lista; vitest de `budget-amount-range` verde
- criterio de escalada: permanece `smart`; sobe para `normal` se a mascara exigir mudanca no parser ou no contrato de `minAmount`/`maxAmount`
- nivel de autonomia: `L2`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx` nos inputs Minimo/Maximo, em `commitAmounts` e no debounce de `searchInput`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- caminhos candidatos: `eventhub-vista-dashboard/src/lib/budget-amount-range.ts` (`parseAmountInput`, `formatAmountInput`, `amountRangeCommit`); `eventhub-vista-dashboard/src/lib/budget-amount-range.test.ts`; `eventhub-vista-dashboard/src/components/service/service-form.tsx` (`formatCurrency`, `handleCurrencyChange`)
- palavras-chave ou simbolos de busca: `minAmountInput`, `maxAmountInput`, `commitAmounts`, `amountRangeCommit`, `parseAmountInput`, `searchInput`
- testes provaveis: `budget-amount-range.test.ts` (vazio nao filtra; `R$ 1.234` le 1234; minimo acima do maximo nao consulta)
- nao ler por padrao: `security`, `database`, backend, `topics/` e a spec inteira da faixa de valor

## Contexto informado na entrada

Pedido em chat, com o print dos campos Minimo e Maximo: ao digitar, o valor vai virando dinheiro; ao parar de digitar, a lista busca sem Enter.

Na mesma conversa o codigo atual foi conferido. Os dois inputs em `VenueBudgets.tsx` so chamam `commitAmounts` no Enter e no blur. Nome e WhatsApp ja esperam 300 ms. `parseAmountInput` ja le `R$ 1.234,56`. O teste da faixa exige que vazio nao vire zero.

## Problema atual

Minimo e Maximo aceitam texto solto. A lista so atualiza no Enter ou quando o campo perde o foco. Enquanto a pessoa digita, o valor nao aparece como dinheiro.

## Objetivo da mudanca

Digitar em Minimo ou Maximo formata o valor como dinheiro na hora, e a lista filtra sozinha pouco depois que a digitacao para.

## Escopo inicial percebido

So a interacao dos dois inputs na lista de orcamentos do painel. O filtro `minAmount`/`maxAmount` que ja existe permanece.

## Itens incluidos neste request

- mascara de dinheiro em Minimo e Maximo enquanto a pessoa digita
- busca disparada ao parar de digitar, no mesmo espirito do debounce de nome e WhatsApp
- campo vazio continua sem filtro
- erro de minimo acima do maximo continua visivel e nao aplica a faixa invalida

## Requisitos implicitos ja visiveis

- a formatacao usa reais, com `R$` e virgula, no padrao dos outros campos de dinheiro do painel
- tabela e cards continuam no mesmo filtro
- trocar mes ou ano pode continuar limpando a faixa, como hoje
- a largura do campo cabe um valor formatado, por exemplo `R$ 12.345,67`

## Casos de erro e borda ja percebidos

- apagar tudo nao mostra `R$ 0,00` e nao filtra por zero
- so um lado preenchido filtra so esse lado
- minimo maior que maximo mantem a mensagem atual e a lista anterior
- digitar no meio da mascara nao pode pular nem duplicar centavos

## Dependencias

- spec [criacao e faixa de valor](../specs/2026-11-30-criacao-e-faixa-de-valor-orcamentos/00-overview.md): a faixa ja filtra a lista; este request so muda como o valor e digitado e quando a busca dispara

## Restricoes e cuidados

- nao alterar o contrato de `GET /proposal/list`
- nao reabrir a coluna Criado em nem o filtro Criado ha
- nao aplicar esta mascara em metas, servicos ou despesas nesta task; o formulario de servico so serve de referencia da mascara de centavos

## Perguntas em aberto

- A mascara e de centavos, como em servico e despesa, em que `250000` vira `R$ 2.500,00`? Premissa default: sim.
- Quanto esperar depois da ultima tecla? Premissa default: 300 ms, igual nome e WhatsApp.
- Enter e blur ainda aplicam a busca na hora? Premissa default: sim; o debounce cobre quem nao aperta Enter.

## Prioridade sugerida

Media. Acompanha a faixa de valor que ja esta na lista.

## Faixa sugerida para task workflow

- `A` = executar com `tasking/task-workflow-prompt-smart.md`
- motivo: dois inputs no frontend, sem contrato novo

## Candidato a spec

- `nao`
- motivo: a faixa de valor ja tem spec. Este request e o comportamento dos dois campos.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `mascara-debounce-faixa-valor-orcamentos-request.md`

## Operacao

- tipo: `task-request`
- faixa: `A`
- candidato a spec: `nao`
- execucao recomendada: `smart`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:run`
- derivacao repo-local: `nao se aplica`
