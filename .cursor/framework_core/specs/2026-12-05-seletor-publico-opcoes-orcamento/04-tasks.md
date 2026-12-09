# Tarefas

### T-01 - Restaurar as duas ações no painel

- objetivo: Restaurar as duas ações no painel.
- cobre requisitos: R-01, R-02, R-03.
- depende de: —.
- pode rodar em paralelo com: T-02.
- reusa: PerPersonProposalForm.tsx, PerDayProposalForm.tsx.
- prompt recomendado: normal
- estrategia de teste: testes focados e roteiro com dados sintéticos.
- cenarios obrigatorios: Clicar em cada botão com os mesmos dados e verificar caminhos, reset, preço e permissões.
- definition of done: requisitos cobertos conferidos e evidência registrada na spec.

#### Context Pack

- frente principal: Criação interna.
- superficie sensivel: não.
- risco principal: encaminhar o cliente para uma opção ou fluxo diferente do pretendido.
- repos tocados: frontend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Clicar em cada botão com os mesmos dados e verificar caminhos, reset, preço e permissões.
- criterio de escalada: inconsistência com a publicação existente ou falta de ambiente seguro de teste.
- nivel de autonomia: execução local e verificação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Criação interna`.
- libs obrigatorias: react, design.
- documentos obrigatorios: `03-design.md#Criação interna`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: PerPersonProposalForm.tsx, PerDayProposalForm.tsx.
- palavras-chave ou simbolos de busca: Restaurar as duas ações no painel.
- testes provaveis: Clicar em cada botão com os mesmos dados e verificar caminhos, reset, preço e permissões.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-02 - Construir lista pública e rotas

- objetivo: Construir lista pública e rotas.
- cobre requisitos: R-04, R-05, R-09.
- depende de: —.
- pode rodar em paralelo com: T-01.
- reusa: App.tsx, ProposalView.tsx, proposal-options.ts.
- prompt recomendado: normal
- estrategia de teste: testes focados e roteiro com dados sintéticos.
- cenarios obrigatorios: Testar proposta comum, rascunho, publicação e cards sem valores. Abrir detalhe direto e validar vínculo e versão.
- definition of done: requisitos cobertos conferidos e evidência registrada na spec.

#### Context Pack

- frente principal: Lista pública.
- superficie sensivel: sim, leitura pública e vínculo da opção.
- risco principal: encaminhar o cliente para uma opção ou fluxo diferente do pretendido.
- repos tocados: frontend, backend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Testar proposta comum, rascunho, publicação e cards sem valores. Abrir detalhe direto e validar vínculo e versão.
- criterio de escalada: inconsistência com a publicação existente ou falta de ambiente seguro de teste.
- nivel de autonomia: execução local e verificação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Lista pública`.
- libs obrigatorias: react, node, architecture.
- documentos obrigatorios: `03-design.md#Lista pública`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: App.tsx, ProposalView.tsx, proposal-options.ts.
- palavras-chave ou simbolos de busca: Construir lista pública e rotas.
- testes provaveis: Testar proposta comum, rascunho, publicação e cards sem valores. Abrir detalhe direto e validar vínculo e versão.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-03 - Reusar a apresentação completa

- objetivo: Reusar a apresentação completa.
- cobre requisitos: R-06, R-08, R-09.
- depende de: T-02.
- pode rodar em paralelo com: preparação de dados de homologação.
- reusa: ProposalView.tsx, proposal-options.ts.
- prompt recomendado: normal
- estrategia de teste: testes focados e roteiro com dados sintéticos.
- cenarios obrigatorios: Abrir três alternativas com datas, serviços e preços distintos e conferir cada seção. Confirmar apenas após ação explícita.
- definition of done: requisitos cobertos conferidos e evidência registrada na spec.

#### Context Pack

- frente principal: Apresentação da opção.
- superficie sensivel: sim, leitura pública e vínculo da opção.
- risco principal: encaminhar o cliente para uma opção ou fluxo diferente do pretendido.
- repos tocados: frontend, backend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Abrir três alternativas com datas, serviços e preços distintos e conferir cada seção. Confirmar apenas após ação explícita.
- criterio de escalada: inconsistência com a publicação existente ou falta de ambiente seguro de teste.
- nivel de autonomia: execução local e verificação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Apresentação da opção`.
- libs obrigatorias: react, node, architecture.
- documentos obrigatorios: `03-design.md#Apresentação da opção`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: ProposalView.tsx, proposal-options.ts.
- palavras-chave ou simbolos de busca: Reusar a apresentação completa.
- testes provaveis: Abrir três alternativas com datas, serviços e preços distintos e conferir cada seção. Confirmar apenas após ação explícita.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-04 - Integrar retorno e prévia

- objetivo: Integrar retorno e prévia.
- cobre requisitos: R-04, R-05, R-07, R-08.
- depende de: T-02, T-03.
- pode rodar em paralelo com: preparação de dados de homologação.
- reusa: ManageProposalButton.tsx, ProposalOptionEditor.tsx.
- prompt recomendado: normal
- estrategia de teste: testes focados e roteiro com dados sintéticos.
- cenarios obrigatorios: Provar o retorno na posição do card, foco, botão flutuante sem sobreposição, desktop e paridade na prévia.
- definition of done: requisitos cobertos conferidos e evidência registrada na spec.

#### Context Pack

- frente principal: Retorno e prévia.
- superficie sensivel: não.
- risco principal: encaminhar o cliente para uma opção ou fluxo diferente do pretendido.
- repos tocados: frontend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Provar o retorno na posição do card, foco, botão flutuante sem sobreposição, desktop e paridade na prévia.
- criterio de escalada: inconsistência com a publicação existente ou falta de ambiente seguro de teste.
- nivel de autonomia: execução local e verificação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Retorno e prévia`.
- libs obrigatorias: react, design.
- documentos obrigatorios: `03-design.md#Retorno e prévia`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: ManageProposalButton.tsx, ProposalOptionEditor.tsx.
- palavras-chave ou simbolos de busca: Integrar retorno e prévia.
- testes provaveis: Provar o retorno na posição do card, foco, botão flutuante sem sobreposição, desktop e paridade na prévia.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-05 - Homologar os dois caminhos

- objetivo: Homologar os dois caminhos.
- cobre requisitos: R-01, R-02, R-03, R-04, R-05, R-06, R-07, R-08, R-09.
- depende de: T-01 a T-04.
- pode rodar em paralelo com: preparação de dados de homologação.
- reusa: Spec e provas dos dois repositórios.
- prompt recomendado: normal
- estrategia de teste: testes focados e roteiro com dados sintéticos.
- cenarios obrigatorios: Rodar build e testes focados. Comparar com a main e registrar vídeo ou capturas em desktop e mobile usando dados sintéticos.
- definition of done: requisitos cobertos conferidos e evidência registrada na spec.

#### Context Pack

- frente principal: Retorno e prévia.
- superficie sensivel: não.
- risco principal: encaminhar o cliente para uma opção ou fluxo diferente do pretendido.
- repos tocados: frontend, backend, docs.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Rodar build e testes focados. Comparar com a main e registrar vídeo ou capturas em desktop e mobile usando dados sintéticos.
- criterio de escalada: inconsistência com a publicação existente ou falta de ambiente seguro de teste.
- nivel de autonomia: execução local e verificação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Retorno e prévia`.
- libs obrigatorias: react, node.
- documentos obrigatorios: `03-design.md#Retorno e prévia`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: Spec e provas dos dois repositórios.
- palavras-chave ou simbolos de busca: Homologar os dois caminhos.
- testes provaveis: Rodar build e testes focados. Comparar com a main e registrar vídeo ou capturas em desktop e mobile usando dados sintéticos.
- nao ler por padrao: histórico fora do fluxo de orçamento.
