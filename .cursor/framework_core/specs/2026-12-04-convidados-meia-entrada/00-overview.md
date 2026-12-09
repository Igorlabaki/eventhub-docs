# Overview — Convidados que pagam meia na locação

## Identificacao

- nome da feature: Convidados que pagam meia na locação
- slug: `convidados-meia-entrada`
- status: `T-01` e `T-02` no código; navegador pendente
- origem: [task-request](../../task-requests/convidados-meia-entrada-request.md)
- owner: não indicado

## Objetivo rapido

- problema que resolve: o painel isenta ou cobra inteira; não há como cobrar metade da locação
- resultado esperado: em `PER_PERSON` e `PER_PERSON_HOUR`, uma quantidade inteira de meia entra na locação e na hora extra por 50% do preço unitário

## Contexto base

- requests relacionados: [convidados-meia-entrada-request.md](../../task-requests/convidados-meia-entrada-request.md)
- documentos de produto: nenhum capítulo próprio; a regra vive no cálculo do orçamento
- topics relacionados: [pricing-and-proposal-calculation.md](../../topics/pricing-and-proposal-calculation.md)
- ADRs relacionados: nenhum
- spec irmã: [isencao-convidados-orcamento](../2026-12-03-isencao-convidados-orcamento/00-overview.md)

## Estado atual da feature

- fase atual: `T-01` e `T-02` no código; `T-03` aguarda a coluna na `main`
- task em andamento: nenhuma
- proxima task recomendada: `T-03`

## Observacoes

- restricoes: formulário público sem o campo; coluna na `main` só com aprovação nomeada
- riscos principais: locação e hora extra divergirem da base já usada para isentos
