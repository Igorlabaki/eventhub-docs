# Design · Séries, parcelas e fornecedores

## Visao geral da solucao

Criar próximos vencimentos, dividir dívidas finitas e preservar comprovantes. Começar pelo menor recorte que tenha fonte, efeito e prova verificáveis.

## Componentes e modulos impactados

### Tarefa T-01 · Gerar ocorrências por janela

Implementar série com âncora civil e exceções na janela móvel. Materializar por chave nominal e preservar baixas ao alterar, pausar ou encerrar. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Series, recurringAmounts, C14–C16.
- Fatos observáveis: Série de dia 31 usa dia válido e retorna ao dia 31 no mês seguinte. Dois workers geram uma ocorrência por data nominal e respeitam exceção anterior.
- Entrega: `fin_series` e `fin_occurrence` com chave série + data nominal. A geração começa no maior entre a âncora e hoje, com teto de 90 dias.

### Tarefa T-02 · Parcelar, pagar parcialmente e cadastrar fornecedor

Dividir principal com soma exata e manter centralização de fornecedores na organização. Migrar a baixa integral para integral ou parcial com limite no servidor. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Due, Settlement, Supplier, C06, C17–C18.
- Fatos observáveis: Em 100 reais divididos em três, o cronograma fecha 33,34 + 33,33 + 33,33. Fornecedor compartilhado expõe histórico somente dos espaços permitidos.
- Entrega: parcelas no mesmo título, baixa até o saldo e fornecedor da organização com histórico por espaço.

### Tarefa T-03 · Controlar comprovantes privados

Reservar objeto, verificar tipo e digest, inspecionar e autorizar download. Registrar quarentena, expiração de link e auditoria. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: Evidence, S3, C19–C21.
- Fatos observáveis: Arquivo rejeitado fica indisponível para consulta. Revogação do acesso impede novo link mesmo após uma prévia válida.
- Entrega: reserva, confirmação de hash, inspeção da assinatura e download só com estado limpo. A URL é `example.invalid`.

### Tarefa T-04 · Apresentar série, parcelas e comprovantes

Ampliar formulário com opções condicionais, alcance da mudança e prévia. Exibir saldo por parcela, fornecedor e estado de inspeção. Aplicar os contratos e modelos relacionados à tarefa, mantendo as fronteiras de acesso explícitas.

- Pistas no código: expense-form.tsx, Series, Due, Evidence.
- Fatos observáveis: Gestor consegue editar uma ocorrência sem mudar as demais. Erro de comprovante mantém parcela e baixa existentes e oferece retry.
- Entrega: o painel de despesas mostra recorrência, prévia, parcela, fornecedor, alcance e novo envio do comprovante rejeitado.

## Reuso previsto

Preservar router, controller, caso de uso e repositório Prisma. Para painel, usar componentes do espaço e TanStack Query para consultas novas, com escopo do usuário.

## Contratos e dados

[regra principal](../../../../../eventhub-financial-feature/04-regras-de-negocio/recorrencias.md) e [regra complementar](../../../../../eventhub-financial-feature/04-regras-de-negocio/parcelamentos.md). Usar [catálogo de API](../../../../../eventhub-financial-feature/10-api/endpoints.md), os mesmos DTOs no painel e na API e centavos no transporte financeiro. Datas civis seguem a convenção da fase sem reinterpretar a agenda legada.

## Falhas, casos de borda e invariantes

Resolver autorização antes de replay, verificar saldo e versão antes do commit e preservar correções por trilha ou compensação. Ver [invariantes](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md).

## Decisoes arquiteturais importantes

Usar calendário explícito em novas séries e revisar a equivalência histórica. O monólito mantém consistência transacional. Integrações usam interfaces versionadas e só separam processo quando houver justificativa operacional. As recomendações aguardam aprovação. Ver [decisões locais](../../project/project-decisions.md) e [bibliotecas ativas](../../project/active-libs.md) e [ADRs financeiros](../../../../../eventhub-financial-feature/18-decisoes-arquiteturais/README.md).

## Riscos e mitigacoes

Impedir geração retroativa automática e manter documentos em quarentena até inspeção.

## Rollout, observabilidade e rollback

Monitorar atraso de jobs, conflitos de geração e arquivos pendentes. Pausar agendamento e uploads com leitura de parcelas preservada. Consultar [rollout e rollback](../../../../../eventhub-financial-feature/16-implementacao/rollout-e-rollback.md).

## Estrategia de validacao

Aplicar os oráculos de cada requisito, registrar corte e evidência e rodar regressão cumulativa. Referências: [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/integrations.md).
