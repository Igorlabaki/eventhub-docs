# Desenho técnico proposto

## Contrato implementado

O [catálogo de rotas](../../project/api-endpoints.md#tarefas-do-espaço) descreve o contrato efetivo. A implementação agrupou as mutações em actions. A página filtra e pagina os dados do espaço no navegador. O resumo e o seletor de despesas têm consultas próprias. Os anexos ficam em task_file, com download autenticado e limite de 3 MB. O vínculo com evento usa DateEvent. O histórico TaskChange também registra a chave de operação. As rotas sugeridas abaixo ficam como referência do desenho inicial.

## Pontos de integração verificados

| Repositório | Referências relativas à raiz |
|---|---|
| backend | prisma/schema.prisma (Expense, tabela expense), src/router/expense.ts, src/zod/expense/create-expense-params-schema.ts, src/use-cases/expense/, src/functions/expense-recurrence.ts |
| frontend | src/pages/VenueExpenses.tsx, src/components/expense/expense-form.tsx, src/services/expenseService.ts, src/store/expenseStore.ts, src/types/expense.ts |

Preservar os contratos atuais de Despesas. Extrair os campos comuns e a lógica de criação para reutilização. Evitar uma chamada de criação seguida de outra para concluir no navegador. A confirmação deve ser atômica no backend.

## Persistência aditiva

- VenueTask com id, venueId, título, descrição, categoria operacional, prioridade, responsável, prazo civil, estimativa opcional em centavos, evento opcional, estado, situação do gasto, autor, datas de criação, edição, conclusão e arquivo, concluído por e versão. Indexar espaço com estado/prazo, responsável e evento.
- Estados PENDING, IN_PROGRESS e DONE. Arquivo é independente. Situação do gasto UNKNOWN, NONE, LINKED ou REVIEW. DONE exige resposta diferente de UNKNOWN. REVIEW pode coexistir com vínculos parciais. Ao reabrir, manter REVIEW se pendente, senão derivar LINKED ou UNKNOWN. Guardar a conclusão anterior no histórico.
- TaskExpense com venueId, taskId, expenseId único, autor e data. Índice por espaço e tarefa. Valor e data vêm de Expense. Nenhuma importação, alteração de valores ou associação automática por nome.
- Histórico de alterações, chave de operação única por espaço e metadados de anexos privados com escopo operacional ou restrito. Validar tipo, tamanho e acesso antes do upload e da leitura. Limpar arquivos temporários abandonados.
- Com relationMode Prisma, validar referências explicitamente. Tratar exclusão de Expense na mesma transação do vínculo. Bloquear conversão de despesa vinculada para recorrente ou sem data até desvincular, com mensagem acionável.

## Contrato sugerido

Rotas autenticadas sob /venues/:venueId/tasks. Adequar a grafia ao roteador durante a implementação.

| Operação | Entrada e resultado |
|---|---|
| GET / e /summary | Filtros, paginação e ordenação estável. Lista e totais do recorte autorizado |
| POST / | Título e opcionais. Retorna detalhe criado |
| GET e PATCH /:id | Detalhe, histórico e edição com versão. Transições de conclusão usam comando específico |
| POST /:id/complete | Versão, chave de operação, resposta NONE, LINKED ou REVIEW, IDs existentes e novos gastos opcionais. Retorna detalhe e IDs autorizados |
| POST /:id/expenses | Mesma operação de associação sem concluir. Permite resolver revisão em concluída |
| DELETE /:id/expenses/:expenseId | Remove apenas o vínculo e recalcula situação |
| POST /:id/review, /reopen, /archive, /restore | Confirmar resposta posterior ou aplicar transição com versão |
| GET /eligible-expenses | Buscar despesas do espaço por nome com paginação e elegibilidade |
| /:id/attachments | Enviar, consultar e remover conforme escopo do arquivo |

Validar escopo, versão, resposta e permissões. NONE exige zero vínculos ao final. LINKED exige pelo menos um. Em uma transação, criar cada Expense pelas regras atuais, associar IDs, aplicar transição e registrar histórico e resultado da operação. Repetição idêntica devolve o mesmo resultado autorizado. Chave reutilizada com outro conteúdo, versão antiga ou vínculo disputado gera conflito. Revalidar vínculos também ao editar ou excluir em Despesas. Após sucesso sincronizar lista, detalhe, painel, store de Despesas e análise do espaço.

## Acesso

Propor VIEW_VENUE_TASKS e EDIT_VENUE_TASKS no catálogo, enum, rotas, menu e gestão de acessos. Prever concessão ao criador e backfill revisado. Edição inclui leitura. Atribuição por si só não concede direitos.

- Validar sessão, organização, espaço e IDs relacionados no servidor, inclusive em buscas, históricos, anexos e rotas atuais de Expense envolvidas.
- Leitura de valores, estimativas, comprovantes e detalhes de gastos exige também VIEW_VENUE_EXPENSES ou edição equivalente. Criar, vincular e desvincular exige edição de tarefas e EDIT_VENUE_EXPENSES. Alterar a despesa original segue a autorização atual de Despesas.
- Quem só edita tarefas pode declarar ausência de custo se não houver vínculo, manter os vínculos ou encaminhar para revisão. Mostrar somente a indicação operacional necessária. Omitir campos restritos na resposta.
- Restringir evento à visibilidade existente. Separar cache por espaço e acesso. Nenhuma rota pública.
