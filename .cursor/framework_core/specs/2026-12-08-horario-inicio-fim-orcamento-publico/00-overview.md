# Horario de inicio e fim no orcamento publico

## Identificacao

- nome da feature: Horario de inicio e fim no orcamento publico
- slug: `horario-inicio-fim-orcamento-publico`
- status: codigo de T-01 e T-02 escrito; browser pendente
- origem: `.cursor/framework_core/task-requests/horario-inicio-fim-orcamento-publico-request.md`
- owner: nao documentado

## Objetivo rapido

- problema que resolve: no link enviado o cliente muda a quantidade de horas, e o inicio gravado fica fixo
- resultado esperado: o cliente escolhe inicio e fim dentro da abertura e do fechamento da casa, e o orcamento grava esse intervalo

## Contexto base

- requests relacionados: `task-requests/horario-inicio-fim-orcamento-publico-request.md`
- documentos de produto relacionados: `product/02-business-rules.md#Proposal`
- topics relacionados: `topics/pricing-and-proposal-calculation.md#Onde cada caminho roda`
- ADRs relacionados: nenhum; vale `project/project-decisions.md#D-06`

## Estado atual da feature

- fase atual: codigo escrito; falta a prova no browser
- task em andamento: nenhuma
- proxima task recomendada: nenhuma

## Observacoes

- restricoes: rota publica que ja grava valor; sem schema novo; pernoite e opcao publicada ficam de fora
- riscos principais: horario fora da faixa gravado, ou a tela e o servidor usarem faixas diferentes
