# Tasks — Preço negociado por item do orçamento

## T-01 — Aplicar regra na cotação e na persistência

- Repo e requisitos: `backend`, R-01 a R-09.
- Dependências: revisão da spec.
- Reuso e prompt: Use cases de prévia, criação e edição, schemas Zod e funções de preço. Prompt `normal`.
- Cenários e DoD: Cobrir cálculos em Vitest, payload inválido e acesso negado. Verificar a equivalência entre prévia e leitura após a gravação. Documentar contrato em `project/api-endpoints.md`.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [contrato](03-design.md#contrato-e-persistência) e [ciclo](../../flows/proposal-lifecycle-current.md).

## T-02 — Editar no painel e mostrar no link

- Repo e requisitos: `frontend`, R-01 a R-09.
- Dependências: contrato de T-01.
- Reuso e prompt: Formulários atuais, ProposalQuoteSummary e ProposalView. Prompt `normal`.
- Cenários e DoD: Cobrir controle condicional, erro no campo, atualização de cotação e leitura pública legada. Rodar testes focados e build.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [interfaces](03-design.md#interfaces) e [mapa frontend](../../project/frontend-map.md).

## T-03 — Verificar o fluxo integrado

- Repo e requisitos: `frontend`, R-01 a R-09.
- Dependências: T-01 e T-02.
- Reuso e prompt: Fixtures de cotação e páginas existentes. Prompt `normal`.
- Cenários e DoD: Cobrir 2 h × R$ 250, cortesia na mesma linha, serviço fixo e por pessoa, mudar quantidade, restaurar referência, remover serviço, rejeitar unidade incompatível e acesso indevido. Conferir que link reaberto mostra somente o valor efetivo após uma alteração no catálogo.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [interfaces](03-design.md#interfaces) e [mapa frontend](../../project/frontend-map.md).
