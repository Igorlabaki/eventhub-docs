# Tasks

## Ordem macro

T-01 resolve a autorização e o contrato. T-02 entrega a API. T-03 pode montar a interface em paralelo com respostas simuladas e termina com a integração real.

## Tasks

### T-01 - Fechar a autorização global e a fronteira do contrato

- objetivo: Registrar a decisão de armazenamento, concessão e revogação. Revisar o contrato compartilhado.
- cobre requisitos: R-07, R-08
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma
- reusa: modelo de autenticação e catálogo de permissões
- prompt recomendado: normal
- estrategia de teste: revisão documental
- cenarios obrigatorios: primeira concessão, revogação, admin local e conta sem vínculos
- definition of done: decisão registrada no core com procedimento e critérios de acesso

#### Context Pack

- frente principal: docs
- superficie sensivel: sim
- risco principal: autoridade global mal definida
- repos tocados: docs
- fora de escopo desta task: estatísticas de uso e edição de cadastros
- prova minima desta task: mecanismo e procedimento revisáveis
- criterio de escalada: escrita em produção
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: `03-design.md#autorização-global`
- libs obrigatorias: architecture
- documentos obrigatorios: 02-clarify.md#decisões-em-aberto; topics/auth-and-security.md#estado-atual
- caminhos candidatos: project/adrs/; management/decision-register.md
- palavras-chave ou simbolos de busca: ensureAuthenticate, User.id
- testes provaveis: não se aplica
- nao ler por padrao: integrações, financeiro ou agenda

### T-02 - Implementar consulta administrativa no backend

- objetivo: Entregar autorização global e consultas paginadas de espaços e usuários.
- cobre requisitos: R-01, R-02, R-03, R-04, R-05, R-07 e R-08
- depende de: T-01
- pode rodar em paralelo com: T-03 pode avançar com contrato simulado
- reusa: JWT, Prisma, Zod e camadas existentes
- prompt recomendado: normal
- estrategia de teste: integração HTTP com dados representativos
- cenarios obrigatorios: 401, 403, revogação, duas organizações, vínculos duplicados, usuário sem vínculo, busca, paginação, parâmetros inválidos e projeção mínima
- definition of done: contrato e testes HTTP passando, rotas registradas no mapa da API

#### Context Pack

- frente principal: backend
- superficie sensivel: sim
- risco principal: exposição de dados entre organizações
- repos tocados: backend, docs
- fora de escopo desta task: estatísticas de uso e edição de cadastros
- prova minima desta task: teste HTTP de acesso negado e teste de contagem global
- criterio de escalada: mudança de schema ou concessão em produção
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: `03-design.md#contrato-de-consulta`
- libs obrigatorias: node, patterns, database, security
- documentos obrigatorios: 03-design.md#autorização-global; 03-design.md#validação-e-entrega
- caminhos candidatos: src/server.ts; src/router/; src/repositories/in-prisma/; prisma/schema.prisma
- palavras-chave ou simbolos de busca: ensureAuthenticate, Venue, User
- testes provaveis: suite HTTP do router administrativo
- nao ler por padrao: integrações, financeiro ou agenda

### T-03 - Implementar dashboard e validar integração

- objetivo: Entregar tela interna e integração com as consultas globais.
- cobre requisitos: R-02, R-04 a R-06 e R-08
- depende de: T-01 para o contrato; T-02 para validar integração
- pode rodar em paralelo com: T-02 durante a montagem com respostas simuladas
- reusa: componentes do painel, cliente HTTP e TanStack React Query
- prompt recomendado: normal
- estrategia de teste: testes de interface e verificação em navegador
- cenarios obrigatorios: entrada restrita, dois cards, buscas independentes, ausência de data, carregamento, vazio, busca sem resultado e falha com nova tentativa
- definition of done: tela integrada e verificada com conta global e conta local, inclusive no celular

#### Context Pack

- frente principal: frontend
- superficie sensivel: sim
- risco principal: renderização de dados de sessão anterior
- repos tocados: frontend
- fora de escopo desta task: estatísticas de uso e edição de cadastros
- prova minima desta task: teste de busca preservando total e checagem de rota com conta local
- criterio de escalada: alteração do contrato ou da origem da capacidade global
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: `03-design.md#interface`
- libs obrigatorias: react, design, security
- documentos obrigatorios: 03-design.md#contrato-de-consulta; 03-design.md#validação-e-entrega
- caminhos candidatos: src/App.tsx; src/pages/; src/services/; src/hooks/
- palavras-chave ou simbolos de busca: ProtectedRoute, useQuery, logout
- testes provaveis: Vitest e verificação no navegador
- nao ler por padrao: integrações, financeiro ou agenda
