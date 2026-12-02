# Tasks — Edição de pernoite

## T-01 — Implementar o contrato de intervalo da API

- Objetivo e requisitos: aceitar intervalo na prévia e atualização, R-02 a R-07.
- Dependências: nenhuma. T-02 pode preparar campos e fixtures enquanto o contrato é implementado.
- Reuso: helpers wall-clock, regras de diária e cotação de serviços. Prompt: `normal`.
- Cenários e testes: schema e use cases para data única, duas noites com checkout em hora menor, checkout alterado, intervalo inválido, acesso negado e preservação de valor manual e desconto.
- DoD: testes verdes, contrato documentado em `project/api-endpoints.md` e rejeição antes da escrita.
- Context Pack: `backend`; preços e autorização são sensíveis; risco de perder período ou preço; criação pública e schema fora do escopo. Prova mínima: comparar prévia e gravação de duas noites. Escalar se a solução exigir ampliar acesso ou alterar política comercial. Autonomia `L2`.
- Minimal Read Set: [contrato](03-design.md#contrato-e-fronteiras) e [requisitos](01-spec.md#requisitos); libs `node`, `patterns`, `architecture`, `security`; use cases de quote e update por pessoa e diária, schemas e `transformDate`; buscar `differenceInCalendarDays`, `NO_DISCOUNT` e `assertChosenServiceHours`; rodar testes focados desses use cases. Rotas externas à proposta ficam fora da leitura.

## T-02 — Exibir e salvar as datas no painel

- Objetivo e requisitos: hidratar e editar check-in e checkout e enviar o intervalo para cotação e atualização, R-01 a R-09.
- Dependências: contrato de T-01 para integração.
- Reuso: campos do fluxo por diária, helpers wall-clock e `stayEventHours`. Prompt: `normal`.
- Cenários e testes: categoria `EVENT` com pernoite, evento convencional, duas noites, checkout ausente ou inválido.
- DoD: formulário e payload cobertos, edição comum preservada e prévia e persistência alimentadas pelas mesmas datas.
- Context Pack: `frontend`; valor exibido é sensível; risco de enviar só a primeira data; criação e página pública fora do escopo. Prova mínima: editar outro campo, reabrir e depois alterar checkout em uma proposta fictícia. Escalar se o modo não puder ser determinado pelo espaço ou pelo intervalo existente. Autonomia `L2`.
- Minimal Read Set: [frontend](03-design.md#frontend) e [requisitos](01-spec.md#requisitos); libs `react`, `design` e `security`; `ProposalEdit.tsx`, `PerDayProposalForm.tsx`, `proposal-quote-input.ts` e DTOs; buscar `hasOvernightStay` e `stayEventHours`; testes focados e build. Backend apenas pelo contrato de T-01.

## T-03 — Verificar o fluxo integrado

- Objetivo e requisitos: verificar o comportamento dos dois repos, R-01 a R-09.
- Dependências: T-01 e T-02.
- Reuso: fixtures das tasks anteriores. Prompt: `smart`.
- Cenários e testes: navegador com pernoite, alteração de checkout, evento de um dia e tentativa de salvar checkout inválido.
- DoD: evidência registrada com o ambiente e ordem de publicação confirmada.
- Context Pack: `frontend`, `backend`; dados de cliente e valores são sensíveis; produção e clientes reais fora da validação. Prova mínima: comparar período e valores da prévia com o GET depois de salvar o orçamento fictício. Escalar divergência de preço, acesso ou dados. Autonomia `L2`.
- Minimal Read Set: [requisitos](01-spec.md#requisitos) e [rollout](03-design.md#rollout-e-validação); libs `react`, `node` e `security`; testes e rotas de T-01/T-02, buscar `startDay` e `endDay`; rodar suíte focada e teste em navegador. Demais fluxos do painel ficam fora da bateria.
