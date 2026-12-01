# Sidebar do painel no celular

## Identificacao

- nome da feature: Sidebar do painel otimizada para celular
- slug: `sidebar-mobile-painel`
- status: spec pronta para revisao
- origem: [task-request](../../task-requests/sidebar-mobile-painel-request.md)
- owner: a definir

## Objetivo rapido

- problema que resolve: no celular o menu do painel nao rola e passa da tela visivel
- resultado esperado: folha da esquerda, rolavel ate o ultimo item, fechavel, com toque de 44px; desktop igual

## Contexto base

- requests relacionados: [sidebar-mobile-painel-request.md](../../task-requests/sidebar-mobile-painel-request.md)
- documentos de produto relacionados: nenhum; nao muda regra de negocio
- topics relacionados: [frontend-application.md](../../topics/frontend-application.md) (mapa do `SidebarNav`)
- ADRs relacionados: nenhum

## Estado atual da feature

- fase atual: `T-01` e `T-02` no codigo; vitest da sidebar verde; browser parado no login
- task em andamento: nenhuma
- proxima task recomendada: nenhuma nesta spec; falta a prova no celular logado

## Observacoes

- restricoes: so frontend; rotas, permissoes e o desktop ficam de fora
- riscos principais: prender o scroll da pagina ou mostrar dois menus
