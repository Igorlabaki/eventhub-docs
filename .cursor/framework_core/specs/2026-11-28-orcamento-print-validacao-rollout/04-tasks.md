# Tasks — Validação e liberação

## Ordem macro

`T-01` prepara a base da fase. `T-02` fecha a integração ou validação com base nessa entrega.

## Tasks

### T-01 - Montar conjunto de prova e medir extração

- objetivo: Montar conjunto de prova e medir extração.
- cobre requisitos: R-01, R-02
- depende de: [Revisão e aplicação no modal](../2026-11-28-orcamento-print-integracao-modal/00-overview.md)
- pode rodar em paralelo com: preparação das amostras da fase 4
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: Vitest onde aplicável e verificação em navegador do comportamento integrado
- cenarios obrigatorios: Matriz esperado versus observado, com latência e falhas por campo, sem números reais de clientes.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Precisão e latência ainda sem medição. Disponibilidade de ambiente autenticado de teste deve ser confirmada antes do aceite.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Matriz esperado versus observado, com latência e falhas por campo, sem números reais de clientes.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: Testes Vitest do frontend, modal interno em `VenueBudgets.tsx` e evidências em `reviews/` da spec.
- palavras-chave ou simbolos de busca: Vitest, VenueBudgets, proposal/quote
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.

### T-02 - Validar fluxo e preparar liberação

- objetivo: Validar fluxo e preparar liberação.
- cobre requisitos: R-01, R-02, R-03
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma task da fase
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: Vitest onde aplicável e verificação em navegador do comportamento integrado
- cenarios obrigatorios: Build, lint e testes; prova das duas modalidades, fallback manual, inspeção de rede e instrução de reversão.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Precisão e latência ainda sem medição. Disponibilidade de ambiente autenticado de teste deve ser confirmada antes do aceite.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Build, lint e testes; prova das duas modalidades, fallback manual, inspeção de rede e instrução de reversão.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: Testes Vitest do frontend, modal interno em `VenueBudgets.tsx` e evidências em `reviews/` da spec.
- palavras-chave ou simbolos de busca: Vitest, VenueBudgets, proposal/quote
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.
