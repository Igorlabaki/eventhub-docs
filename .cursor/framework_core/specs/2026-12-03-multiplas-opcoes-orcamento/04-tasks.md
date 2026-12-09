# Tasks — Várias opções no mesmo orçamento

## T-01 — Fechar contrato de versão e escolha

- Repo e requisitos: `docs`, R-04, R-07 a R-11.
- Dependências: nenhuma.
- Reuso e prompt: Ciclo da proposta e rotas existentes. Prompt `normal`.
- Cenários e DoD: Registrar ADR, autorização de confirmação e contrato de conflito. Revisar link encaminhado e proposta sem e-mail.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [contrato](03-design.md#contrato-e-persistência) e [ciclo](../../flows/proposal-lifecycle-current.md).

## T-02 — Persistir rascunhos, publicar e confirmar escolha

- Repo e requisitos: `backend`, R-01 a R-07.
- Dependências: T-01.
- Reuso e prompt: Use cases de proposta e snapshots. Prompt `normal`.
- Cenários e DoD: Cobrir três opções, revisão concorrente, falha atômica, escrita idempotente, link encaminhado e referência de outro espaço.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [contrato](03-design.md#contrato-e-persistência) e [ciclo](../../flows/proposal-lifecycle-current.md).

## T-03 — Integrar escolha ao fechamento

- Repo e requisitos: `backend`, R-07 a R-11.
- Dependências: T-02.
- Reuso e prompt: Agenda, contrato, cobrança e relatórios. Prompt `normal`.
- Cenários e DoD: Provar proposta escolhida e revisada, fechamento bloqueado com versão obsoleta e uma única contagem na agenda e receita.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [contrato](03-design.md#contrato-e-persistência) e [ciclo](../../flows/proposal-lifecycle-current.md).

## T-04 — Editar, prever e publicar no painel

- Repo e requisitos: `frontend`, R-01 a R-04.
- Dependências: contrato de T-02.
- Reuso e prompt: VenueBudgets, ProposalEdit e formulários de evento e pernoite. Prompt `normal`.
- Cenários e DoD: Criar três opções, alternar preservando edições e conferir prévia, publicação e recuperação de erro.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [interfaces](03-design.md#interfaces) e [mapa frontend](../../project/frontend-map.md).

## T-05 — Apresentar opções e confirmar escolha

- Repo e requisitos: `frontend`, R-05 a R-11.
- Dependências: T-02 a T-04.
- Reuso e prompt: ProposalView e link público atual. Prompt `normal`.
- Cenários e DoD: Validar opção única e três ou mais opções, cópia e isolamento, rascunho oculto, falha de publicação, diffs após republicação, escolha repetida, concorrência, versão desatualizada, link compartilhado, fechamento com snapshot, agenda, contratos, pagamentos e relatórios. Provar em desktop e celular que editar ou comparar muitas opções mantém o caminho de escolha acessível.
- Context Pack: autonomia `L2`. Risco de divergência entre cotação, gravação e link. Catálogo e alterações de acesso fora do escopo. Escalar mudança de política de cobrança, ampliação da superfície pública ou migração destrutiva. Prova mínima no DoD.
- Minimal Read Set: [requisitos](01-spec.md#requisitos), [interfaces](03-design.md#interfaces) e [mapa frontend](../../project/frontend-map.md).
