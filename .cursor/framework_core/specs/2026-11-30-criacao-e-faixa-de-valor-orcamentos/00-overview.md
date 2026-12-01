# Coluna de criacao e faixa de valor na lista de orcamentos

## Identificacao

- nome da feature: coluna de criacao e faixa de valor na lista de orcamentos
- slug: `criacao-e-faixa-de-valor-orcamentos`
- status: `T-01` e `T-02` no codigo; browser parado no login
- origem: `task-requests/coluna-criacao-e-faixa-valor-orcamentos-request.md`
- owner: nao definido

## Objetivo rapido

- problema que resolve: a lista so corta pela data do evento, e o valor so tem piso
- resultado esperado: coluna "Criado em", filtro de 7, 15, 30 ou 60 dias, e minimo e maximo opcionais

## Contexto base

- requests relacionados: `task-requests/coluna-criacao-e-faixa-valor-orcamentos-request.md`
- documentos de produto relacionados: nenhum
- topics relacionados: nenhum
- ADRs relacionados: nenhum; valem `project/project-decisions.md#D-06`, `#D-07` e `#D-09`

## Estado atual da feature

- fase atual: codigo das duas tasks escrito
- task em andamento: nenhuma
- proxima task recomendada: prova da tela logada

## Observacoes

- restricoes: sem migration; lista de eventos fora; sem data livre de criacao
- riscos principais: o corte valer so na pagina, ou o Valor no mes seguir minimo e maximo
