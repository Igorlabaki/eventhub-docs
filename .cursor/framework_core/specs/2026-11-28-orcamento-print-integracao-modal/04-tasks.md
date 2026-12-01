# Tasks — Revisão e aplicação no modal

## Ordem macro

`T-01` prepara a base da fase. `T-02` fecha a integração ou validação com base nessa entrega.

## Tasks

### T-01 - Construir revisão e encaixar no modal

- objetivo: Construir revisão e encaixar no modal.
- cobre requisitos: R-01
- depende de: [Extração e validação das sugestões](../2026-11-28-orcamento-print-extracao-campos/00-overview.md)
- pode rodar em paralelo com: preparação das amostras da fase 4
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: Vitest onde aplicável e verificação em navegador do comportamento integrado
- cenarios obrigatorios: Duas modalidades, navegação por teclado, foco contido, progresso acessível e valores manuais preservados.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Sobrescrever preenchimento manual, aplicar horário inválido ou confundir categoria do evento com modalidade/tipo.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Duas modalidades, navegação por teclado, foco contido, progresso acessível e valores manuais preservados.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`, `design`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: `src/pages/VenueBudgets.tsx`, `src/components/proposal/forms/PerPersonProposalForm.tsx`, `PerDayProposalForm.tsx` e `src/lib/proposal-quote-input.ts`.
- palavras-chave ou simbolos de busca: VenueBudgets, setValue, createProposalPerPerson, createProposalPerDay
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.

### T-02 - Aplicar aos formulários e validar contratos

- objetivo: Aplicar aos formulários e validar contratos.
- cobre requisitos: R-02, R-03
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma task da fase
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: Vitest onde aplicável e verificação em navegador do comportamento integrado
- cenarios obrigatorios: Data sem ano, diária com 23h, EVENT versus outros tipos, capacidade, estimativa existente e único POST de criação após salvar.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Sobrescrever preenchimento manual, aplicar horário inválido ou confundir categoria do evento com modalidade/tipo.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Data sem ano, diária com 23h, EVENT versus outros tipos, capacidade, estimativa existente e único POST de criação após salvar.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`, `design`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: `src/pages/VenueBudgets.tsx`, `src/components/proposal/forms/PerPersonProposalForm.tsx`, `PerDayProposalForm.tsx` e `src/lib/proposal-quote-input.ts`.
- palavras-chave ou simbolos de busca: VenueBudgets, setValue, createProposalPerPerson, createProposalPerDay
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.
