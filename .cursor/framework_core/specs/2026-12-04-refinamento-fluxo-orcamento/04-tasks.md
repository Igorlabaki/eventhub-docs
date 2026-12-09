# Tarefas

| Task | Repo | Dependência | Requisitos | Entrega e prova |
|---|---|---|---|---|
| T-01 — Preservar preço da Opção 1 | `backend` e `frontend` | — | R-02, R-10 | Estender a composição de opções, a inicialização e a cotação para preço manual explícito. Vitest para diária manual com serviços, cotação automática, desconto, ajustes existentes e aplicação da opção escolhida à proposta. |
| T-02 — Persistir e validar rascunho | `backend` e `docs` | T-01 | R-04, R-05, R-06, R-09 | Evoluir o contrato autenticado em `proposal-options.ts`. Testar opção incompleta, recarga, preço indisponível, versão concorrente, cotação alterada desde a revisão e falha atômica de publicação. Atualizar catálogo da API. |
| T-03 — Unificar criação, editor e revisão | `frontend` | T-01, T-02 | R-01, R-03 a R-06 | Reusar formulários e editor no fluxo na mesma aba. Adicionar lista de opções, duplicação, proteção de saída e revisão. Provar criação, retomada e publicação em desktop e celular, em cenários por pessoa, diária e pernoite. |
| T-04 — Comparar opções e mostrar a escolha | `frontend` | T-03 | R-06, R-07, R-10 | Atualizar componente público compartilhado com a prévia. Provar uma e três opções, detalhes abertos em paralelo, foco por teclado, visual móvel e publicação legada com código. |
| T-05 — Evoluir confirmação para link individual | `backend`, `frontend` e `docs` | T-04 | R-08 a R-10 | Revisar autorização e atualizar ADR. Implementar emissão, regeneração, revogação e confirmação. Testar ausência de credencial, outra proposta ou revisão, token revogado, GET sem efeito, repetição e corrida entre duas escolhas. Provar convivência com códigos vigentes. |
| T-06 — Homologar fluxo integrado | `backend`, `frontend` e `docs` | T-04 para primeira entrega, T-05 para link individual | R-01 a R-10 | Fazer duas rodadas, com código e com link individual. Registrar prova de criação, recuperação, publicação, revisão concorrente, escolha e composição consumida pelo fechamento. Executar testes, build e lint do painel e validar Prisma se houver mudança no schema. |

## Leitura dirigida

- T-01 e T-02: [preço e contrato](03-design.md#preço-dados-e-contrato), [cálculo atual](../../topics/pricing-and-proposal-calculation.md#pipeline-atual-proposal-amountsts) e [API de opções](../../project/api-endpoints.md#ajustes-de-orçamento-e-opções).
- T-03 e T-04: [editor e revisão](03-design.md#editor-e-revisão), [página pública](03-design.md#página-pública-e-confirmação) e [requisitos](01-spec.md#criterios-de-aceite).
- T-05 e T-06: [ADR 0003](../../project/adrs/0003-versoes-e-escolha-no-orcamento.md), [regras de segurança](../../topics/auth-and-security.md#regras-de-execucao) e [rollout](03-design.md#rollout-e-provas).

## Tasks

### T-01 - Preservar preço da Opção 1

- objetivo: Preservar preço da Opção 1.
- cobre requisitos: R-02 R-10.
- depende de: —.
- pode rodar em paralelo com: a preparação das provas da etapa seguinte.
- reusa: proposal-options.ts, use-case-quote-proposal.ts.
- prompt recomendado: normal
- estrategia de teste: Vitest de cotação e snapshots.
- cenarios obrigatorios: Diária manual de R$ 5.800 com serviço de R$ 800, preço automático, ajustes e materialização da escolha.
- definition of done: prova registrada no estado da spec.

#### Context Pack

- frente principal: Preço, dados e contrato.
- superficie sensivel: Sim.
- risco principal: Orçamento manual recalculado.
- repos tocados: backend, frontend.
- fora de escopo desta task: alterações tarifárias e deploy.
- prova minima desta task: Vitest de cotação e snapshots.
- criterio de escalada: Cálculo ou plano de dados divergente.
- nivel de autonomia: trabalho local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Preço, dados e contrato`.
- libs obrigatorias: node, react.
- documentos obrigatorios: `03-design.md#Preço, dados e contrato`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: proposal-options.ts, use-case-quote-proposal.ts.
- palavras-chave ou simbolos de busca: Preservar preço da Opção 1.
- testes provaveis: Vitest de cotação e snapshots.
- nao ler por padrao: histórico de artefatos sem relação com esta tarefa.

### T-02 - Persistir e validar rascunho

- objetivo: Persistir e validar rascunho.
- cobre requisitos: R-04 R-05 R-06 R-09.
- depende de: T-01.
- pode rodar em paralelo com: a preparação das provas da etapa seguinte.
- reusa: proposal-options.ts, proposal.ts.
- prompt recomendado: normal
- estrategia de teste: Vitest de revisão parcial, conflito e publicação.
- cenarios obrigatorios: Salvar alternativa incompleta. Rejeitar preço alterado depois da revisão e manter a publicação anterior.
- definition of done: prova registrada no estado da spec.

#### Context Pack

- frente principal: Preço, dados e contrato.
- superficie sensivel: Sim.
- risco principal: Sobrescrita concorrente.
- repos tocados: backend, docs.
- fora de escopo desta task: alterações tarifárias e deploy.
- prova minima desta task: Vitest de revisão parcial, conflito e publicação.
- criterio de escalada: Formato parcial incompatível com versão anterior.
- nivel de autonomia: trabalho local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Preço, dados e contrato`.
- libs obrigatorias: node, architecture.
- documentos obrigatorios: `03-design.md#Preço, dados e contrato`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: proposal-options.ts, proposal.ts.
- palavras-chave ou simbolos de busca: Persistir e validar rascunho.
- testes provaveis: Vitest de revisão parcial, conflito e publicação.
- nao ler por padrao: histórico de artefatos sem relação com esta tarefa.

### T-03 - Unificar criação, editor e revisão

- objetivo: Unificar criação, editor e revisão.
- cobre requisitos: R-01 R-03 R-04 R-05 R-06.
- depende de: T-01 e T-02.
- pode rodar em paralelo com: a preparação das provas da etapa seguinte.
- reusa: PerDayProposalForm.tsx, PerPersonProposalForm.tsx, ProposalOptionEditor.tsx.
- prompt recomendado: normal
- estrategia de teste: Build, Vitest e roteiro no navegador.
- cenarios obrigatorios: Criar, duplicar, salvar, reabrir e publicar por pessoa, por diária e em pernoite.
- definition of done: prova registrada no estado da spec.

#### Context Pack

- frente principal: Editor e revisão.
- superficie sensivel: Não.
- risco principal: Perda de alterações ao sair.
- repos tocados: frontend.
- fora de escopo desta task: alterações tarifárias e deploy.
- prova minima desta task: Build, Vitest e roteiro no navegador.
- criterio de escalada: Bloqueio de navegação ou permissão divergente.
- nivel de autonomia: trabalho local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Editor e revisão`.
- libs obrigatorias: react, design.
- documentos obrigatorios: `03-design.md#Editor e revisão`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: PerDayProposalForm.tsx, PerPersonProposalForm.tsx, ProposalOptionEditor.tsx.
- palavras-chave ou simbolos de busca: Unificar criação, editor e revisão.
- testes provaveis: Build, Vitest e roteiro no navegador.
- nao ler por padrao: histórico de artefatos sem relação com esta tarefa.

### T-04 - Comparar opções e mostrar a escolha

- objetivo: Comparar opções e mostrar a escolha.
- cobre requisitos: R-06 R-07 R-10.
- depende de: T-03.
- pode rodar em paralelo com: a preparação das provas da etapa seguinte.
- reusa: PublishedProposalOptions.tsx, ProposalView.tsx.
- prompt recomendado: normal
- estrategia de teste: Roteiro em desktop e celular.
- cenarios obrigatorios: Comparar uma e três alternativas, detalhes independentes, foco por teclado e publicação legada.
- definition of done: prova registrada no estado da spec.

#### Context Pack

- frente principal: Página pública e confirmação.
- superficie sensivel: Não.
- risco principal: Cliente confundir versões ou valores.
- repos tocados: frontend.
- fora de escopo desta task: alterações tarifárias e deploy.
- prova minima desta task: Roteiro em desktop e celular.
- criterio de escalada: Diferença entre prévia e publicação.
- nivel de autonomia: trabalho local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Página pública e confirmação`.
- libs obrigatorias: react, design.
- documentos obrigatorios: `03-design.md#Página pública e confirmação`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: PublishedProposalOptions.tsx, ProposalView.tsx.
- palavras-chave ou simbolos de busca: Comparar opções e mostrar a escolha.
- testes provaveis: Roteiro em desktop e celular.
- nao ler por padrao: histórico de artefatos sem relação com esta tarefa.

### T-05 - Evoluir confirmação para link individual

- objetivo: Evoluir confirmação para link individual.
- cobre requisitos: R-08 R-09 R-10.
- depende de: T-04.
- pode rodar em paralelo com: a preparação das provas da etapa seguinte.
- reusa: proposal-options.ts, proposal.ts, PublishedProposalOptions.tsx.
- prompt recomendado: normal
- estrategia de teste: Vitest de escolha e roteiro com link individual.
- cenarios obrigatorios: Testar emissão, troca, revogação, versão incompatível, repetição e concorrência. Provar compatibilidade com códigos.
- definition of done: prova registrada no estado da spec.

#### Context Pack

- frente principal: Página pública e confirmação.
- superficie sensivel: Sim.
- risco principal: Credencial revogada ainda permitir escolha.
- repos tocados: backend, frontend, docs.
- fora de escopo desta task: alterações tarifárias e deploy.
- prova minima desta task: Vitest de escolha e roteiro com link individual.
- criterio de escalada: Acesso a produção ou alteração da política de autorização.
- nivel de autonomia: trabalho local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Página pública e confirmação`.
- libs obrigatorias: node, react, security.
- documentos obrigatorios: `03-design.md#Página pública e confirmação`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: proposal-options.ts, proposal.ts, PublishedProposalOptions.tsx.
- palavras-chave ou simbolos de busca: Evoluir confirmação para link individual.
- testes provaveis: Vitest de escolha e roteiro com link individual.
- nao ler por padrao: histórico de artefatos sem relação com esta tarefa.

### T-06 - Homologar fluxo integrado

- objetivo: Homologar fluxo integrado.
- cobre requisitos: R-01 R-02 R-03 R-04 R-05 R-06 R-07 R-08 R-09 R-10.
- depende de: T-04 para código, T-05 para link individual.
- pode rodar em paralelo com: a preparação das provas da etapa seguinte.
- reusa: proposal-options.spec.ts, proposal-options.service.ts, ProposalOptionEditor.tsx.
- prompt recomendado: normal
- estrategia de teste: Build, Vitest, lint e prova visual por modalidade.
- cenarios obrigatorios: Testar criação, retomada, publicação, escolha e composição recebida pelo fechamento em ambiente de teste.
- definition of done: prova registrada no estado da spec.

#### Context Pack

- frente principal: Rollout e provas.
- superficie sensivel: Sim.
- risco principal: API e painel locais sem ambiente integrado de escrita.
- repos tocados: backend, frontend, docs.
- fora de escopo desta task: alterações tarifárias e deploy.
- prova minima desta task: Build, Vitest, lint e prova visual por modalidade.
- criterio de escalada: Ausência de banco de teste ou bloqueio do navegador.
- nivel de autonomia: trabalho local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Rollout e provas`.
- libs obrigatorias: node, react.
- documentos obrigatorios: `03-design.md#Rollout e provas`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: proposal-options.spec.ts, proposal-options.service.ts, ProposalOptionEditor.tsx.
- palavras-chave ou simbolos de busca: Homologar fluxo integrado.
- testes provaveis: Build, Vitest, lint e prova visual por modalidade.
- nao ler por padrao: histórico de artefatos sem relação com esta tarefa.
