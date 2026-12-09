# Tarefas e critérios de aceite

## Ordem macro

T-01 estabelece o cadastro e o contrato. T-04 pode avançar em paralelo com T-02. A correção base da agenda em T-03 começa em paralelo, com integração comercial após T-02. T-05 consome a cotação de T-02 e a mensagem de conflito de T-03. T-06 integra e homologa a jornada.

## Tasks

### T-01 - Categorias, regras e compatibilidade de cadastro

- objetivo: adicionar schema, migração e cadastro autenticado com nome livre, regras isoladas e vínculo opcional com o preço atual. Preparar a criação inicial de Eventos na AR756 e Estadia na Guaecá House.
- cobre requisitos: R-01, R-02, R-04, R-10, R-11.
- depende de: revisão pré-implementação da spec.
- pode rodar em paralelo com: correção base de T-03.
- reusa: regras de taxas, metas e mínimos atuais e `VenuePriceAuthorizer`.
- prompt recomendado: normal.
- estrategia de teste: casos de uso e integração Prisma em branch de teste.
- cenarios obrigatorios: dois vínculos iniciais corretos e catálogo vazio nas demais casas, reexecução sem duplicatas nem reativação, nome livre e renomeação, múltiplas categorias com a mesma unidade, edição sem permissão, cópia isolada e desvínculo sem alterar o preço atual.
- definition of done: cadastro e regras seguem o contrato para a próxima frente, e a configuração anterior continua legível nas APIs atuais.

#### Context Pack

- frente principal: `backend`.
- superficie sensivel: sim, configuração comercial e autorização por espaço.
- risco principal: mesclar regras entre categorias, criar registros fora das duas casas especificadas ou alterar o preço legado.
- repos tocados: `backend`, `docs` para contrato.
- fora de escopo desta task: cálculo por hora, agenda e UI.
- prova minima desta task: `prisma validate`, execução da migration em branch de teste e testes de cadastro e isolamento.
- criterio de escalada: DDL destrutivo, perda de paridade no preço atual ou mudança de permissão de endpoint legado.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: `03-design.md#cadastro-e-persistência`.
- libs obrigatorias: node, database, security e patterns.
- documentos obrigatorios: `03-design.md#vínculos-iniciais-de-preço`, `03-design.md#contrato-e-autorização`, `../../topics/data-and-migrations.md#regras`, `../../topics/permissions-catalog.md#onde-o-backend-verifica`.
- caminhos candidatos: `prisma/schema.prisma`, `src/router/venue.ts`, `src/use-cases/minimum-price-period/`, módulos de taxas e metas.
- palavras-chave ou simbolos de busca: `SeasonalFee`, `MinimumPricePeriod`, `VenuePriceAuthorizer`, `EDIT_VENUE_PRICES`.
- testes provaveis: `minimum-price-period.spec.ts` e novos casos de escopo, migração e concorrência da versão.
- nao ler por padrao: integrações externas e histórico completo de migrações.

### T-02 - Cotação por categoria, gravação e revisões

- objetivo: resolver uma categoria por proposta e calcular, persistir e publicar a locação usando o mesmo contrato.
- cobre requisitos: R-04, R-05, R-06, R-07, R-08, R-10, R-11, R-12.
- depende de: T-01.
- pode rodar em paralelo com: T-04 e base de T-03.
- reusa: `proposal-amounts`, `resolveProposalPeriod`, `resolveMinimumPrice`, `quoteServiceLines` e transações de publicação e aceite das opções.
- prompt recomendado: normal.
- estrategia de teste: unidade para dinheiro e período, casos de uso de criação, edição e cotação pública, integração de publicação e aceite.
- cenarios obrigatorios: 4h30 com nome livre, duração mínima e sábado recusado, sexta com adicional, piso mais serviços, fallback compatível sem categoria explícita, seleção explícita com precedência, tipo legado incompatível preservado e revisão publicada preservada após alterações no cadastro.
- definition of done: cotação, gravação e revisão publicada têm composição consistente e o detalhamento está disponível para o frontend.

#### Context Pack

- frente principal: `backend`.
- superficie sensivel: sim, cálculo e valores confirmados.
- risco principal: recalcular silenciosamente um valor enviado ou aplicar regras de outra categoria.
- repos tocados: `backend`, `docs` para contrato.
- fora de escopo desta task: UI, cobrança integrada e migração geral de dinheiro.
- prova minima desta task: unitários de cálculo e integração de criação, persistência, leitura e aceite das revisões.
- criterio de escalada: diferença em totais legados, mudança em documentos ou cobrança existente ou divergência não explicada entre cotação e gravação.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: `03-design.md#motor-de-cotação-e-versões`.
- libs obrigatorias: node, database, patterns e security.
- documentos obrigatorios: `03-design.md#contrato-e-autorização`, `../../topics/pricing-and-proposal-calculation.md#onde-cada-caminho-roda`, `../../project/adrs/0003-versoes-e-escolha-no-orcamento.md#adr-0003--versões-e-escolha-no-orçamento`.
- caminhos candidatos: `src/functions/proposal-amounts.ts`, `src/use-cases/proposal/`, `src/zod/proposal/`, repositórios de proposta e espaço.
- palavras-chave ou simbolos de busca: `adjustVenueUnitPrice`, `calcProposalAmounts`, `snapshotOptions`, `recalculate-public-proposal`, `pricingModel`.
- testes provaveis: `proposal-amounts.spec.ts`, `quote-proposal.spec.ts`, testes de ajustes e aceite das opções.
- nao ler por padrao: emissão fiscal, credenciais de link e anexos sem relação com a locação.

### T-03 - Agenda compartilhada e fechamento concorrente

- objetivo: corrigir a validação de intervalos e tornar atômico o fechamento que disputa o mesmo espaço.
- cobre requisitos: R-08, R-09.
- depende de: T-02 para integrar a validação comercial. A correção de intervalos pode começar antes.
- pode rodar em paralelo com: T-01, T-02 e T-04 na parte de sobreposição.
- reusa: `DateEvent`, `checkAvailability`, `assertProposalOptionClosure` e conversão civil do calendário.
- prompt recomendado: normal.
- estrategia de teste: regressão de interseção e integração transacional em banco de teste.
- cenarios obrigatorios: reservas de categorias distintas com choque parcial, encaixe no horário final, editar sem colidir consigo mesma, permissão de espaço, falha transacional, duas confirmações simultâneas e pernoite legado.
- definition of done: uma confirmação conflitante falha com motivo identificável, inclusive sob concorrência, e a proposta perdedora permanece aberta.

#### Context Pack

- frente principal: `backend`.
- superficie sensivel: sim, disponibilidade e aprovação comercial.
- risco principal: dupla reserva ou aprovação sem agendamento.
- repos tocados: `backend`.
- fora de escopo desta task: redesign visual da agenda e calendário externo novo.
- prova minima desta task: teste concorrente com banco e regressões de limites e atualização.
- criterio de escalada: estratégia de bloqueio incompatível com o ambiente do PlanetScale ou mudança de tipos que bloqueiam a agenda.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: `03-design.md#agenda-e-consistência-do-fechamento`.
- libs obrigatorias: node, database e patterns.
- documentos obrigatorios: `../../project/project-decisions.md#decisoes-ativas`, `../../project/planetscale.md#fluxo-real-de-schema`.
- caminhos candidatos: `src/use-cases/data-event/`, `src/repositories/in-prisma/date-event-in-prisma-repository.ts`, `src/functions/assert-proposal-option-closure.ts`.
- palavras-chave ou simbolos de busca: `checkAvailability`, `startDate`, `endDate`, `approved`.
- testes provaveis: regressões novas de agenda, teste de abertura e fechamento de opções.
- nao ler por padrao: setup OAuth ou integrações externas sem relação com as escritas de agenda.

### T-04 - Tela de Metas e Preços por categoria

- objetivo: implementar seleção e edição por categoria, incluindo as regras e a aba de metas do espaço.
- cobre requisitos: R-01, R-02, R-03, R-04, R-11.
- depende de: contrato de T-01.
- pode rodar em paralelo com: T-02 e T-03.
- reusa: `VenueGoals`, navegação de abas, formulários de taxas, descontos, mínimos e permissões do painel.
- prompt recomendado: normal.
- estrategia de teste: teste de componente com resposta de API simulada e inspeção da interface com teclado em desktop e celular.
- cenarios obrigatorios: primeira visita sem categorias nos demais espaços, Eventos e Estadia visíveis apenas nas respectivas casas no cadastro inicial, campo de nome em branco, vínculo manual, troca entre categorias, cópia, falha de gravação e perfil de leitura.
- definition of done: a equipe cria, renomeia e edita suas próprias categorias. A troca de seleção mostra as regras corretas, e o preço atual e as metas continuam acessíveis.

#### Context Pack

- frente principal: `frontend`.
- superficie sensivel: sim, edição de preços.
- risco principal: gravar na categoria errada após a troca de seleção ou sobrescrever mudanças.
- repos tocados: `frontend`.
- fora de escopo desta task: formulários de proposta e engine de cálculo.
- prova minima desta task: testes focados, inspeção responsiva e fluxo de erro com seleção preservada.
- criterio de escalada: contrato incapaz de identificar a categoria ou permissões incompatíveis com o cadastro.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: `03-design.md#tela-metas-e-preços`.
- libs obrigatorias: react e design.
- documentos obrigatorios: `03-design.md#contrato-e-autorização`, `../../topics/frontend-application.md#componentes-por-dominio`, `../../topics/permissions-catalog.md#onde-o-frontend-verifica`.
- caminhos candidatos: `src/pages/VenueGoals.tsx`, `src/components/goal/`, `src/services/venue.service.ts`.
- palavras-chave ou simbolos de busca: `GoalsPanelSections`, `MinimumPricesTab`, `FeesTab`, `DiscountsTab`.
- testes provaveis: testes de metas e regras, mais navegação e edição por categoria.
- nao ler por padrao: formulários de proposta e configuração de pagamentos.

### T-05 - Jornadas de orçamento, link e contrato

- objetivo: selecionar categoria nos formulários, manter a unidade correta na edição e apresentar o detalhamento no link e nos documentos.
- cobre requisitos: R-05, R-06, R-07, R-08, R-10, R-11, R-12.
- depende de: contrato de T-02, com T-03 para aceite integrado.
- pode rodar em paralelo com: T-04 após contrato.
- reusa: formulários e serviços de cotação, editor de opções e apresentação pública atuais.
- prompt recomendado: normal.
- estrategia de teste: testes de contrato e componentes e jornada em ambiente de teste.
- cenarios obrigatorios: fluxo legado com zero categorias, seleção usando o nome cadastrado, uma única categoria pré-selecionada, cotação por 4h30, sábado recusado, link preservado após renomear, conflito no fechamento e PDF por hora.
- definition of done: cotação, proposta e contrato apresentam a unidade e os valores esperados em desktop e celular, com compatibilidade para campos opcionais legados.

#### Context Pack

- frente principal: `frontend`.
- superficie sensivel: sim, dados comerciais que aparecem no link e no contrato.
- risco principal: exibir preço por pessoa numa locação horária ou mostrar valor divergente da revisão publicada.
- repos tocados: `frontend`.
- fora de escopo desta task: redesenho de catálogo, contrato antigo ou site Guaecá.
- prova minima desta task: fluxo real de teste de formulário, publicação ou link e PDF, mais regressões de leitura antiga.
- criterio de escalada: quebra de link legado, divergência de preço ou exposição de configuração interna no público.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: `03-design.md#frontend-de-orçamento-e-contrato`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `03-design.md#motor-de-cotação-e-versões`, `03-design.md#contrato-e-autorização`, `../../topics/public-pages-and-branding.md#pedido-de-orcamento-espacocasaformulario`.
- caminhos candidatos: `src/pages/VenueBudgets.tsx`, `src/pages/ProposalForm.tsx`, `src/pages/ProposalEdit.tsx`, `src/pages/ProposalView.tsx`, `src/components/proposal/forms/`.
- palavras-chave ou simbolos de busca: `useProposalQuote`, `ProposalOptionEditor`, `hasOvernightStay`, `perPersonPrice`.
- testes provaveis: cotação por categoria, opções, formulário público e PDF.
- nao ler por padrao: integrações de pagamentos e documentos de identidade.

### T-06 - Homologação e liberação por espaço

- objetivo: comprovar as jornadas antiga e nova e preparar a ativação controlada.
- cobre requisitos: R-04, R-06, R-07, R-08, R-09, R-10, R-11, R-12.
- depende de: T-01 a T-05.
- pode rodar em paralelo com: revisão documental durante a integração.
- reusa: scripts e suítes dos repositórios, validação de migration e registro de entrega do framework.
- prompt recomendado: smart.
- estrategia de teste: cenário ponta a ponta e comparação de propostas legadas de cada modalidade em teste.
- cenarios obrigatorios: AR756 cotando Eventos pelo fluxo de evento, site Guaecá criando Estadia pela rota de diária, catálogo vazio nas demais casas, categoria explícita prevalecendo, conflito de agenda, escolha de opção e link antigo.
- definition of done: evidências registradas, mapa de API atualizado e procedimento de ativação e reversão testado.

#### Context Pack

- frente principal: integração de `backend` e `frontend`.
- superficie sensivel: sim, migração e liberação.
- risco principal: habilitar a tela antes da API retrocompatível ou perder a leitura de uma proposta nova após rollback.
- repos tocados: `backend`, `frontend`, `docs`.
- fora de escopo desta task: alteração de runtime no site Guaecá e acesso a produção sem autorização.
- prova minima desta task: suítes, lint e build pertinentes, Prisma validado, jornada registrada em teste e reversão comprovada.
- criterio de escalada: acesso a produção, mudança de DDL na main ou perda de paridade legada.
- nivel de autonomia: L2.

#### Minimal Read Set

- ler primeiro: `03-design.md#rollout-observabilidade-e-rollback`.
- libs obrigatorias: database e observability.
- documentos obrigatorios: `../../project/planetscale.md#fluxo-real-de-schema`, `../../project/api-endpoints.md#proposta-e-operacao-do-evento`, `05-state.md#snapshot`.
- caminhos candidatos: suites do backend e frontend, `guaeca-house-escapade/src/components/sections/BookingSection.tsx` e mapa da API.
- palavras-chave ou simbolos de busca: `createPerDay`, `legacyRentalCategoryId`, `rentalCategoriesPublicEnabled`, `rentalCategoryId`.
- testes provaveis: fluxo de 4h30, regressão de estadia, concorrência, links existentes e desativação.
- nao ler por padrao: outros checkouts e planos de pagamento fora da jornada.
