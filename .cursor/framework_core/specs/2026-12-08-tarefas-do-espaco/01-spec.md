# Requisitos e critérios de aceite

## Problema

Pendências do espaço precisam de acompanhamento mesmo quando resolvidas sem gasto.

## Objetivos

Anotar rapidamente, acompanhar a execução e consultar custos no cadastro atual.

## Fora de escopo

Reformular Despesas, dividir lançamentos ou automatizar recorrências.

## User stories ou cenarios principais

Como gestor, quero anotar o conserto do portão agora e informar o custo quando resolver. Como responsável, quero localizar minhas pendências e registrar o que fiz.

## 1. Capturar e organizar

No menu do espaço, **Tarefas** abre a lista de abertas. O contador do menu soma pendentes e em andamento. No painel inicial, mostrar atrasadas e prazos dos próximos sete dias, com acesso à lista filtrada.

**Nova tarefa** abre com foco no título. Digitar e salvar já cria uma pendência. Rejeitar texto vazio após remover espaços. “Adicionar detalhes” expande os demais campos, também editáveis depois.

| Campo | Comportamento |
|---|---|
| Título e descrição | Título obrigatório, até 160 caracteres. Descrição livre opcional |
| Categoria | Manutenção, limpeza e organização, compras, melhorias, documentação, administrativo ou outros. Aceitar sem categoria |
| Prioridade | Baixa, média ou alta. Padrão média |
| Responsável | Um membro com acesso ao espaço ou sem atribuição |
| Prazo | Data local opcional, sem hora |
| Estimativa total | BRL, zero ou positivo. Vazio significa desconhecido |
| Evento relacionado | Opcional, do mesmo espaço. Mostrar também na área interna do evento a quem tiver acesso |
| Anexos | Fotos e arquivos privados da execução. Comprovantes exigem acesso a Despesas |

Exibir título, prazo, prioridade por texto, responsável, estado e valores autorizados. No celular usar cartões com as mesmas ações. Ordenar por prazo crescente, sem prazo por último, depois por prioridade decrescente e criação mais recente. Buscar por título e descrição. Combinar filtros de estado, atraso, prazo, responsável (inclusive “Minhas”), prioridade, categoria, evento e situação do gasto. Preservar filtros ao voltar do detalhe.

Exibir contadores de pendentes, em andamento, atrasadas e concluídas no mês. Aplicar os filtros de contexto antes do recorte de cada contador. Clicar substitui o recorte de estado. Atraso é uma condição das abertas com prazo anterior a hoje no espaço. Uma tarefa que vence hoje ainda está no prazo.

Prever lista vazia com “Criar primeira tarefa”, busca vazia com “Limpar filtros”, carregamento e erro com nova tentativa. Permitir operação por teclado, foco visível e retorno do foco após fechar o diálogo.

## 2. Concluir em poucos passos

A caixa ao lado do título abre **Concluir tarefa**. Mostrar o título e perguntar **“Essa tarefa gerou despesa?”**. A tarefa só sai das abertas após confirmação bem-sucedida.

| Resposta | Próxima ação |
|---|---|
| Não | **Concluir sem despesa**. Registrar a resposta, autor e data. Nenhuma escrita em Despesas |
| Sim, quero cadastrar | Abrir os campos abaixo no próprio diálogo. **Salvar despesa e concluir** |
| Sim, já cadastrei | Buscar por nome nas despesas do espaço, conferir data, categoria e valor e selecionar. **Vincular e concluir** |

Se já houver gastos, mostrar o resumo autorizado e perguntar **“Houve mais alguma despesa?”**. “Não” mantém os vínculos e conclui com gasto. Permitir adicionar outra ou selecionar uma existente. Impedir a declaração “sem despesa” enquanto houver vínculo. Cancelar ou voltar preserva a tarefa. Em erro manter o formulário e explicar como corrigir.

### Cadastro dentro da tarefa

| Campo | Comportamento |
|---|---|
| Nome | Preencher com o título, editável |
| Quanto custou? | Valor obrigatório, positivo em reais. Mostrar estimativa como referência, sem assumir que foi o gasto real |
| Data do pagamento | Obrigatória. Sugerir hoje, permitir alterar e respeitar a convenção de datas de Despesas |
| Categoria | Usar as opções atuais de Expense. Sugerir manutenção quando aplicável. Permitir corrigir |
| Canal de tráfego | Seguir o formulário atual para publicidade |
| Descrição | Opcional. Pode identificar o fornecedor |
| Tipo e recorrência | Para este atalho enviar SPORADIC e recurring=false |

Depois de salvar, exibir “Tarefa concluída” e, quando aplicável, **Ver em Despesas**. O registro aparece na listagem e na análise existentes pelas regras atuais. A seleção de despesa existente preserva todos os seus campos.

### Detalhe e correções

- Permitir adicionar ou vincular gastos antes e depois da conclusão. Uma tarefa aceita vários gastos. Cada lançamento pertence a no máximo uma tarefa nesta versão.
- Abrir a despesa original para editar. Mostrar na tela Despesas um link discreto para a tarefa quando autorizado. Manter intacto o cadastro independente de tarefas.
- Desvincular exige confirmação e mantém a despesa. Excluir pelo fluxo atual de Despesas avisa sobre a tarefa e remove a associação. Se uma concluída perder o último vínculo, sinalizar “Revisar gasto” até declarar sem custo ou vincular outro.
- Permitir “Registrar depois” como saída secundária quando faltar informação ou permissão. Concluir com “Revisar gasto”, visível em filtro próprio inclusive nas concluídas. Resolver no detalhe. Essa situação nunca conta como sem custo.
- Fotos da execução ficam na tarefa. Guardar comprovantes como anexos restritos da tarefa associados ao vínculo, sem mudar o formulário geral de Despesas. Ao desfazer o vínculo, preservar a restrição.
- Pendentes podem iniciar ou concluir diretamente. Em andamento pode voltar a pendente. Reabrir volta a pendente e preserva os vínculos. Arquivar oculta da lista padrão, permite restaurar e preserva gastos. Histórico registra autor e data das mudanças e conclusões. Respeitar visibilidade dos campos.

## 3. Indicadores

- **Custo da tarefa** soma amount das despesas vinculadas. Calcular em centavos. Exibir diferença em relação à estimativa quando informada. Identificar valores parciais enquanto houver revisão. Sem resposta nem vínculo, mostrar “Não informado”.
- **Estimativa das abertas** soma estimativas preenchidas de tarefas abertas não arquivadas e indica quantas faltam. Estimar nunca cria despesa.
- **Gastos com tarefas no mês** soma cada despesa vinculada uma vez pelo paymentDate, inclusive de tarefas abertas ou arquivadas. Editar valor ou data atualiza a composição. Desvincular retira do indicador de tarefas e preserva a análise geral de Despesas.
- **Resolvidas sem custo no mês** conta tarefas atualmente concluídas com resposta explícita sem custo e última conclusão no mês local. Identificar o período dos indicadores e permitir consultar os registros que os compõem.

## Criterios de aceite

| ID | Prova esperada |
|---|---|
| `R-01` (A1) | Criar só com título, recarregar e encontrar a pendência. Estimar R$ 300 mantém Despesas inalterada |
| `R-02` (A2) | Cancelar conclusão mantém aberta. Confirmar sem custo registra a conclusão sem criar Expense |
| `R-03` (A3) | Reproduzir o portão do resumo. Dois registros, R$ 350 no detalhe e diferença +R$ 50. A análise atual contabiliza cada registro uma vez |
| `R-04` (A4) | Duplo clique ou reenvio após perda da resposta produz uma conclusão. Falha no vínculo desfaz toda a operação, preservando dados anteriores |
| `R-05` (A5) | Reabrir e concluir sem novos gastos preserva o total. Editar uma despesa atualiza a tarefa. Remover a última associação pede revisão |
| `R-06` (A6) | Usuário operacional consegue concluir para revisão sem acessar valores. Usuário autorizado resolve o gasto depois |
| `R-07` (A7) | Trocar espaço, adulterar IDs ou acessar arquivo diretamente não revela dados de outro espaço. Testar também acesso ao evento e comprovante |
| `R-08` (A8) | Validar ontem, hoje, amanhã, sem prazo e virada do mês. Conferir busca, filtros, paginação, painel e contadores no celular e desktop |
| `R-09` (A9) | Vínculos concorrentes da mesma despesa em tarefas diferentes produzem um sucesso e um conflito |
| `R-10` (A10) | Testar data ausente, centavos, publicidade e recorrência. Criação, edição, exclusão e análise de despesas avulsas e recorrentes sem tarefa continuam funcionando |

## Requisitos implicitos esperados

Preservar filtros, acessibilidade, histórico e isolamento por espaço.

## Casos de erro e borda obrigatorios

Cobrir reenvio, conflito, remoção do último vínculo e virada do mês conforme a tabela acima.

## Impacto esperado

Evitar pendências esquecidas e lançamentos duplicados.

## Areas impactadas

Painel, menu, evento interno, permissões, API, persistência e Despesas.

## Restricoes e cuidados

Preservar cálculos de recorrência e lançamentos independentes.

## Dependencias

Cadastro Expense existente, membros do espaço e armazenamento privado.

## Mapeamento leve requisito -> task -> prova

- `R-01` -> `T-02` e `T-03` e `T-05` -> cenário A1 e revisão T-07
- `R-02` -> `T-03` e `T-06` -> cenário A2 e revisão T-07
- `R-03` -> `T-04` e `T-06` -> cenário A3 e revisão T-07
- `R-04` -> `T-04` e `T-06` -> cenário A4 e revisão T-07
- `R-05` -> `T-04` e `T-06` -> cenário A5 e revisão T-07
- `R-06` -> `T-03` e `T-06` -> cenário A6 e revisão T-07
- `R-07` -> `T-02` e `T-03` e `T-05` -> cenário A7 e revisão T-07
- `R-08` -> `T-03` e `T-05` -> cenário A8 e revisão T-07
- `R-09` -> `T-04` -> cenário A9 e revisão T-07
- `R-10` -> `T-01` e `T-04` e `T-06` -> cenário A10 e revisão T-07

## Perguntas em aberto

Validar as escolhas propostas em [decisões](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: `T-07`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `implementação solicitada pelo gestor`
- proxima acao: `validar entrega local`
- entrada publica recomendada: `fw:review`
