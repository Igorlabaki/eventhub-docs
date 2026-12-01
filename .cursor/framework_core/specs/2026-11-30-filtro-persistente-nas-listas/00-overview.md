# Segurar o filtro ao voltar para a lista

## Identificacao

- nome da feature: Segurar o filtro ao voltar para a lista
- slug: `filtro-persistente-nas-listas`
- status: em execucao; lote no codigo, review pendente
- origem: [task-request](../../task-requests/filtro-persistente-nas-listas-request.md)
- owner: a definir

## Objetivo rapido

- problema que resolve: o filtro da lista morre quando a tela desmonta
- resultado esperado: voltar pelo menu ou pelo navegador devolve o mesmo filtro, na mesma aba, sem recarregar

## Contexto base

- requests relacionados: [filtro-persistente-nas-listas-request.md](../../task-requests/filtro-persistente-nas-listas-request.md)
- documentos de produto relacionados: nenhum; nao muda regra de negocio
- topics relacionados: [frontend-application.md](../../topics/frontend-application.md) (React Query e Zustand coexistem)
- ADRs relacionados: nenhum

## Estado atual da feature

- fase atual: `T-01` a `T-05` no codigo
- task em andamento: nenhuma
- proxima task recomendada: review de entrega (`fw:review` + `entrega`)

## Observacoes

- restricoes: so frontend; sem `sessionStorage`, sem URL e sem reload
- riscos principais: filtro de um espaco vazar para outro, ou a reidratacao zerar a pagina
