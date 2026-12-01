# Spec Overview

## Identificacao

- nome da feature: dominio proprio por espaco
- slug: dominio-proprio-por-espaco
- status: codigo das quatro tasks, review de entrega pendente
- origem: `task-requests/dominio-proprio-por-espaco-request.md` e `plans/2026-11-21-dominio-proprio-por-espaco-plan.md`
- owner: nao documentado

## Objetivo rapido

- problema que resolve: o link tree publico so existe no host fixo do dashboard
- resultado esperado: com dominio ativo, `https://{host}/links` abre o link tree e o QR usa esse host; sem dominio, o host padrao continua

## Contexto base

- requests relacionados: `task-requests/dominio-proprio-por-espaco-request.md`
- documentos de produto relacionados: nenhum alem do plano de descoberta
- topics relacionados: `topics/public-pages-and-branding.md`
- ADRs relacionados: `project/adrs/0001-hostname-ativo-identifica-o-espaco.md`

## Estado atual da feature

- fase atual: `T-01` a `T-04` no codigo
- task em andamento: nenhuma
- proxima task recomendada: `fw:review` entrega, se o humano pedir

## Observacoes

- restricoes: nao mover `www.ar756.com` nesta spec; token da Vercel so no servidor
- riscos principais: esse hostname ja serve um site Next.js (`DR-10`)
