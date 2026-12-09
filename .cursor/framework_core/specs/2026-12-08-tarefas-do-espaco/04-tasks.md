# Plano de implementação

Executar após revisão. Cada item indica a prova mínima.

### T-01 - Contrato e regressão

- objetivo: backend + frontend. Confirmar contrato, escopo de permissões e decisões de [produto](02-clarify.md). Registrar comportamento atual de criação, recorrência e análise de Expense como regressão A10.
- cobre requisitos: `R-10`
- depende de: nenhuma
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: regressão de Despesas
- cenarios obrigatorios: A10 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: backend e frontend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: divergência entre formulário e API
- repos tocados: backend e frontend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: contrato atual documentado e testado
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security, node, database, patterns, react, design
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: src/zod/expense e src/types/expense.ts
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: contrato atual documentado e testado
- nao ler por padrao: módulos sem relação com os cenários da etapa

### T-02 - Persistência e acesso

- objetivo: backend. Modelar tarefas, vínculos, histórico, anexos e idempotência. Preparar migração aditiva e concessões. Validar Prisma e provar que despesas existentes permanecem intactas.
- cobre requisitos: `R-01`, `R-07`
- depende de: T-01
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: validação Prisma e comparação antes/depois
- cenarios obrigatorios: A1, A7 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: backend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: perda de dados existentes
- repos tocados: backend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: schema válido e registros preservados
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security, node, database, patterns
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: prisma/schema.prisma
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: schema válido e registros preservados
- nao ler por padrao: módulos sem relação com os cenários da etapa

### T-03 - Operação das tarefas

- objetivo: backend. Implementar CRUD, filtros, resumo, transições, isolamento e anexos. Testar A1, A2, A6–A8.
- cobre requisitos: `R-01`, `R-02`, `R-06`, `R-07`, `R-08`
- depende de: T-02
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: testes de API
- cenarios obrigatorios: A1, A2, A6, A7, A8 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: backend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: acesso entre espaços
- repos tocados: backend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: negação de acesso cruzado
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security, node, database, patterns
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: src/router e src/use-cases
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: negação de acesso cruzado
- nao ler por padrao: módulos sem relação com os cenários da etapa

### T-04 - Integração com Expense

- objetivo: backend. Reutilizar criação de Expense em transação, busca, vínculo, revisão e tratamento de edição/exclusão. Testar A3–A5, A9 e A10 com concorrência e falha simulada.
- cobre requisitos: `R-03`, `R-04`, `R-05`, `R-09`, `R-10`
- depende de: T-03
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: integração transacional
- cenarios obrigatorios: A3, A4, A5, A9, A10 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: backend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: duplicação de despesa
- repos tocados: backend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: reenvio sem duplicação
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security, node, database, patterns
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: src/use-cases/expense e src/repositories
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: reenvio sem duplicação
- nao ler por padrao: módulos sem relação com os cenários da etapa

### T-05 - Lista e detalhe

- objetivo: frontend. Criar rota, menu, painel, lista responsiva, detalhe, histórico, evento e captura rápida. Testar A1, A7 e A8.
- cobre requisitos: `R-01`, `R-07`, `R-08`
- depende de: T-04
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: componentes e navegador
- cenarios obrigatorios: A1, A7, A8 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: frontend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: cache de outro espaço
- repos tocados: frontend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: lista em duas larguras
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security,  react, design
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: src/pages e src/components
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: lista em duas larguras
- nao ler por padrao: módulos sem relação com os cenários da etapa

### T-06 - Conclusão e despesas

- objetivo: frontend. Integrar diálogo de conclusão, campos compartilhados, seletor, comprovantes, retorno em Despesas e atualização de dados. Testar A2–A6 e A10.
- cobre requisitos: `R-02`, `R-03`, `R-04`, `R-05`, `R-06`, `R-10`
- depende de: T-05
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: formulário e integração
- cenarios obrigatorios: A2, A3, A4, A5, A6, A10 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: frontend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: conclusão parcial
- repos tocados: frontend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: fluxos com e sem gasto
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security,  react, design
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: src/components/expense e src/store/expenseStore.ts
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: fluxos com e sem gasto
- nao ler por padrao: módulos sem relação com os cenários da etapa

### T-07 - Validação da entrega

- objetivo: ambos. Executar [aceite completo](01-spec.md), testes backend, validação Prisma, testes frontend, lint e build. Registrar evidências, atualizar contratos, permissões, documentação e quadro.
- cobre requisitos: `R-01`, `R-02`, `R-03`, `R-04`, `R-05`, `R-06`, `R-07`, `R-08`, `R-09`, `R-10`
- depende de: T-06
- pode rodar em paralelo com: nenhuma na sequência proposta
- reusa: cadastro Expense e padrões de 03-design.md
- prompt recomendado: normal
- estrategia de teste: suíte completa e navegador
- cenarios obrigatorios: A1, A2, A3, A4, A5, A6, A7, A8, A9, A10 de 01-spec.md no escopo desta etapa
- definition of done: objetivo entregue com evidências da etapa registradas em 05-state.md

#### Context Pack

- frente principal: backend e frontend
- superficie sensivel: acesso por espaço e dados de despesas
- risco principal: regressão em Despesas
- repos tocados: backend e frontend
- fora de escopo desta task: reformular Despesas ou alterar recorrências
- prova minima desta task: aceite A1 a A10 documentado
- criterio de escalada: mudança de contrato incompatível, alteração destrutiva ou acesso à produção
- nivel de autonomia: implementação local após revisão da spec

#### Minimal Read Set

- ler primeiro: 05-state.md e critérios desta etapa em 01-spec.md#criterios-de-aceite
- libs obrigatorias: security, node, database, patterns, react, design
- documentos obrigatorios: 03-design.md#acesso e catálogo de permissões
- caminhos candidatos: testes dos dois repositórios e project/api-endpoints.md
- palavras-chave ou simbolos de busca: Expense, venueId, VenueTask
- testes provaveis: aceite A1 a A10 documentado
- nao ler por padrao: módulos sem relação com os cenários da etapa


## Publicação e reversão

Seguir o processo aditivo do PlanetScale e as aprovações do projeto. Publicar suporte no backend antes de expor a interface. Em regressão, desativar acessos à funcionalidade e preservar vínculos, histórico e despesas criadas. Manter tratamento de edição e exclusão para vínculos existentes.
