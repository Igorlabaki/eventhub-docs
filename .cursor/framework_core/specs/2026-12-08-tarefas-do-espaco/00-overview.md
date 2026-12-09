# Tarefas do espaço

Implementada localmente, aguardando validação · 08/12/2026 · backend e frontend · responsável a definir

## Objetivo

Anotar uma pendência em segundos e, quando o trabalho terminar, responder quanto custou e onde está o lançamento. O gestor deve conseguir consultar depois quem resolveu, quando e quais despesas compõem o valor.

**Exemplo.** Igor anota “Arrumar o portão”. Depois estima R$ 300. Compra peças por R$ 150 e registra a despesa pela tarefa. Ao concluir, vincula os R$ 200 de mão de obra já cadastrados em Despesas. O histórico mostra R$ 350, ou R$ 50 acima da estimativa. Existem exatamente dois registros em Despesas. Se resolver sozinho sem gastar, basta escolher “Sem despesa”.

## Entrega

A primeira versão inclui lista por espaço, cadastro rápido, acompanhamento, fotos, histórico, conclusão, reabertura e integração com Despesas. A integração usa diretamente o cadastro atual `Expense` (tabela `expense`), a tela Despesas e suas regras. Não há dependência de outra iniciativa financeira.

| Documento | Uso |
|---|---|
| [Requisitos e aceite](01-spec.md) | Telas, regras e cenários de teste |
| [Decisões propostas](02-clarify.md) | Escopo e pontos para revisão |
| [Desenho técnico](03-design.md) | Dados, API, acesso e consistência |
| [Plano de implementação](04-tasks.md) | Ordem de entrega e provas |
| [Estado](05-state.md) | Dependências e próxima ação |
