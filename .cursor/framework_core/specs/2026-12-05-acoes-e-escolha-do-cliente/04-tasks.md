# Tarefas

### T-01 - Alinhar as ações públicas

- objetivo: Alinhar as ações públicas.
- cobre requisitos: R-01, R-04.
- depende de: —.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: ProposalView, PublicShareButton.
- prompt recomendado: normal
- estrategia de teste: testes focados e homologação com dados sintéticos.
- cenarios obrigatorios: Verificar as ações condicionais, o link da lista e as posições em desktop e celular.
- definition of done: critérios verificados e evidência registrada na spec.

#### Context Pack

- frente principal: Apresentação e navegação.
- superficie sensivel: não, interface e verificação.
- risco principal: cliente e espaço visualizarem composições diferentes.
- repos tocados: frontend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Verificar as ações condicionais, o link da lista e as posições em desktop e celular.
- criterio de escalada: quebra de compatibilidade com propostas existentes ou das travas de confirmação.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Apresentação e navegação`.
- libs obrigatorias: react.
- documentos obrigatorios: `03-design.md#Apresentação e navegação`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: ProposalView, PublicShareButton.
- palavras-chave ou simbolos de busca: Alinhar as ações públicas.
- testes provaveis: Verificar as ações condicionais, o link da lista e as posições em desktop e celular.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-02 - Cotar ajustes isolados por alternativa

- objetivo: Cotar ajustes isolados por alternativa.
- cobre requisitos: R-02, R-03, R-07.
- depende de: T-01.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: RecalculateProposalDialog, UpdateProposalServicesDialog, proposal-options.ts.
- prompt recomendado: normal
- estrategia de teste: testes focados e homologação com dados sintéticos.
- cenarios obrigatorios: Testar alteração de data e serviços, preço negociado, pernoite e isolamento das demais alternativas.
- definition of done: critérios verificados e evidência registrada na spec.

#### Context Pack

- frente principal: Ajuste e cotação.
- superficie sensivel: sim, cotação ou confirmação pública.
- risco principal: cliente e espaço visualizarem composições diferentes.
- repos tocados: backend e frontend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Testar alteração de data e serviços, preço negociado, pernoite e isolamento das demais alternativas.
- criterio de escalada: quebra de compatibilidade com propostas existentes ou das travas de confirmação.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Ajuste e cotação`.
- libs obrigatorias: react, node, architecture, security.
- documentos obrigatorios: `03-design.md#Ajuste e cotação`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: RecalculateProposalDialog, UpdateProposalServicesDialog, proposal-options.ts.
- palavras-chave ou simbolos de busca: Cotar ajustes isolados por alternativa.
- testes provaveis: Testar alteração de data e serviços, preço negociado, pernoite e isolamento das demais alternativas.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-03 - Confirmar a composição e dar feedback

- objetivo: Confirmar a composição e dar feedback.
- cobre requisitos: R-05, R-06, R-07.
- depende de: T-02.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: ProposalOptionConfirmation, ProposalOptionsOverview, proposal-options.ts.
- prompt recomendado: normal
- estrategia de teste: testes focados e homologação com dados sintéticos.
- cenarios obrigatorios: Testar escolha ajustada, credencial inválida, versão conflitante, repetição e visibilidade no painel com permissão de valores.
- definition of done: critérios verificados e evidência registrada na spec.

#### Context Pack

- frente principal: Escolha e painel.
- superficie sensivel: sim, cotação ou confirmação pública.
- risco principal: cliente e espaço visualizarem composições diferentes.
- repos tocados: backend e frontend.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Testar escolha ajustada, credencial inválida, versão conflitante, repetição e visibilidade no painel com permissão de valores.
- criterio de escalada: quebra de compatibilidade com propostas existentes ou das travas de confirmação.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Escolha e painel`.
- libs obrigatorias: react, node, architecture, security.
- documentos obrigatorios: `03-design.md#Escolha e painel`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: ProposalOptionConfirmation, ProposalOptionsOverview, proposal-options.ts.
- palavras-chave ou simbolos de busca: Confirmar a composição e dar feedback.
- testes provaveis: Testar escolha ajustada, credencial inválida, versão conflitante, repetição e visibilidade no painel com permissão de valores.
- nao ler por padrao: histórico fora do fluxo de orçamento.

### T-04 - Homologar os dois fluxos

- objetivo: Homologar os dois fluxos.
- cobre requisitos: R-01, R-02, R-03, R-04, R-05, R-06, R-07.
- depende de: T-01 a T-03.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: Testes de propostas e seletor.
- prompt recomendado: normal
- estrategia de teste: testes focados e homologação com dados sintéticos.
- cenarios obrigatorios: Registrar provas de desktop, celular, orçamento comum e confirmação de uma entre três alternativas.
- definition of done: critérios verificados e evidência registrada na spec.

#### Context Pack

- frente principal: Homologação.
- superficie sensivel: não, interface e verificação.
- risco principal: cliente e espaço visualizarem composições diferentes.
- repos tocados: backend, frontend e docs.
- fora de escopo desta task: mudanças tarifárias e deploy.
- prova minima desta task: Registrar provas de desktop, celular, orçamento comum e confirmação de uma entre três alternativas.
- criterio de escalada: quebra de compatibilidade com propostas existentes ou das travas de confirmação.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Homologação`.
- libs obrigatorias: react.
- documentos obrigatorios: `03-design.md#Homologação`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: Testes de propostas e seletor.
- palavras-chave ou simbolos de busca: Homologar os dois fluxos.
- testes provaveis: Registrar provas de desktop, celular, orçamento comum e confirmação de uma entre três alternativas.
- nao ler por padrao: histórico fora do fluxo de orçamento.
