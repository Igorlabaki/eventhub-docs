# Tarefas

### T-01 - Modelar enquete e escopos de acesso

- objetivo: Modelar enquete e escopos de acesso.
- cobre requisitos: R-01, R-05, R-07.
- depende de: —.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: proposal-options.ts, Prisma, router público.
- prompt recomendado: normal
- estrategia de teste: casos focados e dados sintéticos.
- cenarios obrigatorios: Criar com duas opções da revisão certa. Recusar vínculo cruzado e operação de gerência com link de votação.
- definition of done: critérios comprovados e evidência registrada na spec.

#### Context Pack

- frente principal: Dados e autorização.
- superficie sensivel: sim, votação pública ou autorização de gerência.
- risco principal: perda de isolamento entre votação, gerência e confirmação.
- repos tocados: backend, docs.
- fora de escopo desta task: convites nominativos e deploy.
- prova minima desta task: Criar com duas opções da revisão certa. Recusar vínculo cruzado e operação de gerência com link de votação.
- criterio de escalada: mudança das permissões comerciais ou falta de ambiente de teste.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Dados e autorização`.
- libs obrigatorias: node, database, architecture, security.
- documentos obrigatorios: `03-design.md#Dados e autorização`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: proposal-options.ts, Prisma, router público.
- palavras-chave ou simbolos de busca: Modelar enquete e escopos de acesso.
- testes provaveis: Criar com duas opções da revisão certa. Recusar vínculo cruzado e operação de gerência com link de votação.
- nao ler por padrao: histórico fora de propostas e votação.

### T-02 - Persistir votos e contagens

- objetivo: Persistir votos e contagens.
- cobre requisitos: R-03, R-04, R-05, R-06, R-07.
- depende de: T-01.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: Repositório de enquetes, escolha de opção e publicação.
- prompt recomendado: normal
- estrategia de teste: casos focados e dados sintéticos.
- cenarios obrigatorios: Registrar, trocar e deduplicar votos concorrentes. Encerrar por prazo, manualmente e ao republicar ou confirmar.
- definition of done: critérios comprovados e evidência registrada na spec.

#### Context Pack

- frente principal: Votação e resultado.
- superficie sensivel: sim, votação pública ou autorização de gerência.
- risco principal: perda de isolamento entre votação, gerência e confirmação.
- repos tocados: backend.
- fora de escopo desta task: convites nominativos e deploy.
- prova minima desta task: Registrar, trocar e deduplicar votos concorrentes. Encerrar por prazo, manualmente e ao republicar ou confirmar.
- criterio de escalada: mudança das permissões comerciais ou falta de ambiente de teste.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Votação e resultado`.
- libs obrigatorias: node, database, security.
- documentos obrigatorios: `03-design.md#Votação e resultado`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: Repositório de enquetes, escolha de opção e publicação.
- palavras-chave ou simbolos de busca: Persistir votos e contagens.
- testes provaveis: Registrar, trocar e deduplicar votos concorrentes. Encerrar por prazo, manualmente e ao republicar ou confirmar.
- nao ler por padrao: histórico fora de propostas e votação.

### T-03 - Integrar lista e página de votação

- objetivo: Integrar lista e página de votação.
- cobre requisitos: R-01, R-02, R-03, R-04, R-06.
- depende de: T-01, T-02.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: ProposalView, ProposalOptionList e contrato de enquetes.
- prompt recomendado: normal
- estrategia de teste: casos focados e dados sintéticos.
- cenarios obrigatorios: Criar enquetes com e sem preços e compartilhar os links. Votar no celular. Conferir o total publicado no modo com preços e sua ausência na página e na resposta pública no modo sem preços.
- definition of done: critérios comprovados e evidência registrada na spec.

#### Context Pack

- frente principal: Interfaces.
- superficie sensivel: sim, votação pública ou autorização de gerência.
- risco principal: perda de isolamento entre votação, gerência e confirmação.
- repos tocados: frontend, docs.
- fora de escopo desta task: convites nominativos e deploy.
- prova minima desta task: abrir links nos dois modos e verificar a exibição e a resposta pública.
- criterio de escalada: mudança das permissões comerciais ou falta de ambiente de teste.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Interfaces`.
- libs obrigatorias: react, design, security.
- documentos obrigatorios: `03-design.md#Interfaces`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: ProposalView, ProposalOptionList e contrato de enquetes.
- palavras-chave ou simbolos de busca: Integrar lista e página de votação.
- testes provaveis: alternar o modo de preço na criação e conferir os cards em outro navegador.
- nao ler por padrao: histórico fora de propostas e votação.

### T-04 - Homologar da votação à escolha

- objetivo: Homologar da votação à escolha.
- cobre requisitos: R-01, R-02, R-03, R-04, R-05, R-06, R-07.
- depende de: T-01 a T-03.
- pode rodar em paralelo com: preparação dos cenários de homologação.
- reusa: Seletor, confirmação e Visão Geral.
- prompt recomendado: normal
- estrategia de teste: casos focados e dados sintéticos.
- cenarios obrigatorios: Provar contagem, troca, empate, prazo, nova publicação e diferença observável entre voto e escolha no painel.
- definition of done: critérios comprovados e evidência registrada na spec.

#### Context Pack

- frente principal: Homologação.
- superficie sensivel: não, verificação em ambiente de teste.
- risco principal: perda de isolamento entre votação, gerência e confirmação.
- repos tocados: backend, frontend, docs.
- fora de escopo desta task: convites nominativos e deploy.
- prova minima desta task: Provar contagem, troca, empate, prazo, nova publicação e diferença observável entre voto e escolha no painel.
- criterio de escalada: mudança das permissões comerciais ou falta de ambiente de teste.
- nivel de autonomia: implementação local e homologação em ambiente de teste.

#### Minimal Read Set

- ler primeiro: `03-design.md#Homologação`.
- libs obrigatorias: node, react.
- documentos obrigatorios: `03-design.md#Homologação`, `01-spec.md#Criterios de aceite`.
- caminhos candidatos: Seletor, confirmação e Visão Geral.
- palavras-chave ou simbolos de busca: Homologar da votação à escolha.
- testes provaveis: Provar contagem, troca, empate, prazo, nova publicação e diferença observável entre voto e escolha no painel.
- nao ler por padrao: histórico fora de propostas e votação.
