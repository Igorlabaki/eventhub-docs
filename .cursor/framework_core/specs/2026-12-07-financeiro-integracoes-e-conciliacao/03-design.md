# Design · Integrações, importação e conciliação

## Visao geral da solucao

Automatizar só fontes homologadas mantendo revisão humana e retorno. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Importar arquivo por prévia e confirmação

Validar formato, mapeamento, escopo, tamanho e dados em quarentena. Congelar digest e deduplicar por conta, origem e chave externa. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: BankLine, Operation, C43–C44.
- Fatos observáveis: Reimportar o mesmo extrato com nome diferente não duplica linhas confirmadas. Alteração após prévia exige nova revisão e linhas inválidas ficam explicadas.

### Tarefa T-02 · Conciliar banco e caixa

Permitir vínculos parciais e desfazer com auditoria. Checar saldos dos dois lados e manter explicação de taxa ou diferença. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: BankLine, MatchLine, Movement, C45–C46.
- Fatos observáveis: Duas linhas de 40 e 60 conciliam movimento de 100. Terceiro vínculo excedente é rejeitado e desfazer mantém histórico.

### Tarefa T-03 · Entregar fila de revisão

Mostrar colunas, duplicatas, rejeições e saldo residual. Confirmar seleção explícita e explicar diferenças de conciliação. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: services/, Operation, BankLine, MatchLine.
- Fatos observáveis: Usuário chega da linha do extrato ao movimento e ao título de origem. Cancelamento de prévia e falha de leitura mantêm a lista anterior recuperável.

### Tarefa T-04 · Homologar cálculo externo e contingência

Fixar artefato, tabelas e contrato por regime, comparar por item em sombra. Encaminhar erros transitórios a fila idempotente e falhas de cobertura à revisão. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Provision, Operation, calculadora RTC, C34, C47.
- Fatos observáveis: Resultado incompleto mesmo com HTTP 200 fica pendente. Timeout ou versão vencida mantém histórico e permite cálculo manual aprovado.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/05-tributacao/receita-federal-github.md) e [regra complementar](../../../../../eventhub-financial-feature/12-relatorios/importacao-e-exportacao.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Começar por arquivo auditável e simulador tributário em sombra. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Sem cobertura, evidência ou versão válida, manter conferência manual.

## Rollout, observabilidade e rollback

Monitorar atraso, rejeições, cobertura, duplicidade e indisponibilidade. Desativar adaptador e retomar verificação manual com checkpoints intactos. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/integrations.md).
