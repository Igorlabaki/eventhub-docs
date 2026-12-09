# Tarefas · Provisão tributária e apuração

## Ordem macro

`T-01` → `T-02` → `T-03` → `T-04`. Ao fechar a fase, registrar provas e pendências em [estado](05-state.md).

## Tasks

### T-01 — Definir perfis, regras e exceções

- objetivo: Resolver item, contribuinte, vigência e prioridade entre herança e exceção.
- cobre requisitos: `R-01`, `R-02`, `R-03`. Backlog FIN-019.
- depende de: pré-requisitos da fase em 01-spec.md.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: TaxProfile, TaxRule, TaxChoice, C31–C33.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Uma proposta com locação e serviço admite tratamentos e sujeitos separados. Ausência de enquadramento gera revisão explícita e acesso fiscal é restrito.
- definition of done: Dividir base quando houver mais de um responsável e exigir motivo e evidência para exceção. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Ausência de enquadramento gera revisão explícita e acesso fiscal é restrito.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Emissão, transmissão e motor externo em produção.
- prova minima desta task: CT1–CT7 com contador, troca de regra e autorização.
- criterio de escalada: Bloquear automatização e selo quando enquadramento ou prova estiverem pendentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-01 · Definir perfis, regras e exceções`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 5](../../../../../eventhub-financial-feature/16-implementacao/fase-05-impostos.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/provisao-e-apuracao.md) e [regra complementar](../../../../../eventhub-financial-feature/05-tributacao/validacoes-contabeis.md).
- caminhos candidatos: art56_server_v3/prisma/schema.prisma e src/zod/.
- palavras-chave ou simbolos de busca: TaxProfile, TaxRule, TaxChoice, C31–C33.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-02 — Versionar estimativa explicável

- objetivo: Salvar base, taxa, origem, resultado, retenção informada e versão.
- cobre requisitos: `R-04`, `R-05`. Backlog FIN-020.
- depende de: `T-01`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Provision, TaxMode, C34.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Trocar percentual cria nova memória e mantém a previsão anterior consultável. Zero validado permanece zero em relatórios e falha mantém pendência.
- definition of done: Tratar valor zero demonstrado, cálculo indisponível e edição como estados distintos. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Zero validado permanece zero em relatórios e falha mantém pendência.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Emissão, transmissão e motor externo em produção.
- prova minima desta task: CT6, CT7, taxa sem cobertura e cálculo com revisão concorrente.
- criterio de escalada: Bloquear automatização e selo quando enquadramento ou prova estiverem pendentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-02 · Versionar estimativa explicável`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 5](../../../../../eventhub-financial-feature/16-implementacao/fase-05-impostos.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/provisao-e-apuracao.md) e [regra complementar](../../../../../eventhub-financial-feature/05-tributacao/validacoes-contabeis.md).
- caminhos candidatos: art56_server_v3/src/functions/ e src/services/.
- palavras-chave ou simbolos de busca: Provision, TaxMode, C34.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-03 — Consolidar apuração e gerar guia

- objetivo: Agrupar contribuinte, período, tributo e jurisdição e atribuir parcelas.
- cobre requisitos: `R-06`, `R-07`. Backlog FIN-021.
- depende de: `T-02`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: Assessment, GuideShare, Bill, C35–C36, C06.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Estimativas de 300 e 200 dão lugar a apuração única de 550, repartida em 330 e 220. Receita externa e retenção reconciliam com a guia sem duplicar gasto.
- definition of done: Substituir estimativas, segregar retenção e registrar título exigível uma vez. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: backend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Receita externa e retenção reconciliam com a guia sem duplicar gasto.
- repos tocados: `backend` e `docs`.
- fora de escopo desta task: Emissão, transmissão e motor externo em produção.
- prova minima desta task: CT14, CT15 e caso multiespaço, replay e retificação.
- criterio de escalada: Bloquear automatização e selo quando enquadramento ou prova estiverem pendentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-03 · Consolidar apuração e gerar guia`.
- libs obrigatorias: node, patterns, database, security e observability.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 5](../../../../../eventhub-financial-feature/16-implementacao/fase-05-impostos.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/provisao-e-apuracao.md) e [regra complementar](../../../../../eventhub-financial-feature/05-tributacao/validacoes-contabeis.md).
- caminhos candidatos: art56_server_v3/src/repositories/in-prisma/ e prisma/schema.prisma.
- palavras-chave ou simbolos de busca: Assessment, GuideShare, Bill, C35–C36, C06.
- testes provaveis: Vitest e integração autorizada do domínio em base de teste.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.

### T-04 — Mostrar fila de revisão fiscal

- objetivo: Exibir responsável, origem, pendência, estimado, apurado, retido e pago.
- cobre requisitos: `R-08`, `R-09`, `R-10`. Backlog FIN-019 FIN-020 FIN-021.
- depende de: `T-03`.
- pode rodar em paralelo com: preparação das massas sintéticas e dos roteiros de aceite. Integração após o contrato da tarefa de origem.
- reusa: ProposalDetails.tsx, VenueSettings.tsx, GET reports/tax.
- prompt recomendado: `normal`
- estrategia de teste: provar a regra e os caminhos negados para o escopo da tarefa.
- cenarios obrigatorios: Contador abre os itens que compõem a apuração e identifica o pagador. Perfil sem direito fiscal não recebe valores ou documentos da fila.
- definition of done: Exigir justificação em exceções e explicar diferença em prévia de guia. Guardar evidências da tarefa e atualizar a memória do core afetada.

#### Context Pack

- frente principal: frontend.
- superficie sensivel: sim, dados ou operações financeiras no escopo da fase.
- risco principal: Perfil sem direito fiscal não recebe valores ou documentos da fila.
- repos tocados: `frontend` e `docs`.
- fora de escopo desta task: Emissão, transmissão e motor externo em produção.
- prova minima desta task: Vitest, jornada com erro por item e revisão contábil em sandbox.
- criterio de escalada: Bloquear automatização e selo quando enquadramento ou prova estiverem pendentes.
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Tarefa T-04 · Mostrar fila de revisão fiscal`.
- libs obrigatorias: react, design e security.
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `02-clarify.md#Itens bloqueantes`, [plano da fase 5](../../../../../eventhub-financial-feature/16-implementacao/fase-05-impostos.md) e [regra principal](../../../../../eventhub-financial-feature/05-tributacao/provisao-e-apuracao.md) e [regra complementar](../../../../../eventhub-financial-feature/05-tributacao/validacoes-contabeis.md).
- caminhos candidatos: eventhub-vista-dashboard/src/pages/ProposalDetails.tsx e src/pages/VenueSettings.tsx.
- palavras-chave ou simbolos de busca: ProposalDetails.tsx, VenueSettings.tsx, GET reports/tax.
- testes provaveis: Vitest e jornada no painel autenticado.
- nao ler por padrao: configurações privadas, módulos de fases futuras ou rotas públicas sem relação com a entrega.
