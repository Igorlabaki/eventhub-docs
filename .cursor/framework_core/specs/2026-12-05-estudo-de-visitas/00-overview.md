# Estudo de visitas

## Identificacao

- nome da feature: estudo de visitas na aba EVENTO
- slug: `estudo-de-visitas`
- status: `T-01` a `T-03` no codigo; browser fora da prova
- origem: `task-requests/estudo-de-visitas-request.md`
- owner: nao definido

## Objetivo rapido

- problema que resolve: a aba EVENTO nao mostra quantas visitas do ano fecharam
- resultado esperado: um bloco agregado com taxa, volume, comparacao e mediana de dias

## Contexto base

- requests relacionados: `task-requests/estudo-de-visitas-request.md`
- topics relacionados: `topics/reports-and-kpis.md#Blocos agregados`
- ADRs relacionados: nenhum
- decisao local: `project/project-decisions.md#D-06`

## Estado atual da feature

- fase atual: codigo das tres tasks; falta review se pedirem
- task em andamento: nenhuma
- proxima task recomendada: nenhuma

## Observacoes

- restricoes: sem schema, sem comparecimento, sem quebra por origem; resposta sem id, nome ou contato
- riscos principais: contar visita futura, visita sem orcamento ou o mesmo orcamento duas vezes
- multi-repo: derivar com `spec-driven/spec-repo-split-prompt.md` antes de executar
