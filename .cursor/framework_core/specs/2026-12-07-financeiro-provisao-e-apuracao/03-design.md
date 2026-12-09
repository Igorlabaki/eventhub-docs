# Design · Provisão tributária e apuração

## Visao geral da solucao

Guardar estimativas gerenciais e reconciliá-las com apuração aprovada. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Definir perfis, regras e exceções

Resolver item, contribuinte, vigência e prioridade entre herança e exceção. Dividir base quando houver mais de um responsável e exigir motivo e evidência para exceção. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: TaxProfile, TaxRule, TaxChoice, C31–C33.
- Fatos observáveis: Uma proposta com locação e serviço admite tratamentos e sujeitos separados. Ausência de enquadramento gera revisão explícita e acesso fiscal é restrito.

### Tarefa T-02 · Versionar estimativa explicável

Salvar base, taxa, origem, resultado, retenção informada e versão. Tratar valor zero demonstrado, cálculo indisponível e edição como estados distintos. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Provision, TaxMode, C34.
- Fatos observáveis: Trocar percentual cria nova memória e mantém a previsão anterior consultável. Zero validado permanece zero em relatórios e falha mantém pendência.

### Tarefa T-03 · Consolidar apuração e gerar guia

Agrupar contribuinte, período, tributo e jurisdição e atribuir parcelas. Substituir estimativas, segregar retenção e registrar título exigível uma vez. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Assessment, GuideShare, Bill, C35–C36, C06.
- Fatos observáveis: Estimativas de 300 e 200 dão lugar a apuração única de 550, repartida em 330 e 220. Receita externa e retenção reconciliam com a guia sem duplicar gasto.

### Tarefa T-04 · Mostrar fila de revisão fiscal

Exibir responsável, origem, pendência, estimado, apurado, retido e pago. Exigir justificação em exceções e explicar diferença em prévia de guia. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: ProposalDetails.tsx, VenueSettings.tsx, GET reports/tax.
- Fatos observáveis: Contador abre os itens que compõem a apuração e identifica o pagador. Perfil sem direito fiscal não recebe valores ou documentos da fila.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/05-tributacao/provisao-e-apuracao.md) e [regra complementar](../../../../../eventhub-financial-feature/05-tributacao/validacoes-contabeis.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Usar cálculo assistido, com pendências explícitas e regra versionada. O acesso fiscal é `FIN_TAX`, separado da leitura da agenda. A guia grava título com origem `TAX_GUIDE`, de fora do somatório de despesa. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Bloquear automatização e selo quando enquadramento ou prova estiverem pendentes.

## Rollout, observabilidade e rollback

Monitorar estimativas vencidas, guias duplicadas e diferenças por competência. Suspender cálculos novos e continuar revisão assistida com histórico. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/backend-api.md).
