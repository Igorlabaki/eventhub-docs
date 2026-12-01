# Overview

## Identificacao

- nome da feature: URLs publicas no dominio de cada espaco, so nos caminhos
- slug: `urls-publicas-no-dominio-do-espaco`
- status: codigo das quatro tasks escrito; sem review de entrega
- origem: `task-requests/urls-publicas-no-dominio-do-espaco-request.md`
- owner: nao atribuido

## Objetivo rapido

- problema que resolve: o link compartilhado do espaco nasce no host do dashboard, e o cadastro de dominio anexa o hostname inteiro a SPA
- resultado esperado: com hostname salvo, os links publicos nascem em `https://{hostname}/{caminho}`; a tela lista os redirects; a Vercel nao e chamada

## Contexto base

- requests relacionados: `task-requests/urls-publicas-no-dominio-do-espaco-request.md`; `task-requests/dominio-proprio-por-espaco-request.md` so como contexto do que nao repetir
- documentos de produto relacionados: nenhum
- topics relacionados: `topics/public-pages-and-branding.md#Demais paginas publicas`
- ADRs relacionados: `project/adrs/0001-hostname-ativo-identifica-o-espaco.md` — esta feature deixa de usar o hostname como host que serve a pagina

## Estado atual da feature

- fase atual: `T-01` a `T-04` escritas
- task em andamento: nenhuma
- proxima task recomendada: nenhuma; review de entrega se for pedida

## Observacoes

- restricoes: nao criar redirect no provedor, nao anexar dominio na Vercel, nao mudar schema
- riscos principais: um save que ainda chame `registrar.add` tira do ar o site que ja responde naquele hostname
