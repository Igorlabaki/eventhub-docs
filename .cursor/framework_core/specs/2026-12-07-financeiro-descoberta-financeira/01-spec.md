# Descoberta e decisões financeiras

## Problema

O planejamento depende de premissas sobre versão implantada, histórico e política do espaço.

## Objetivos

Estabelecer o recorte verificável do MVP e seus critérios de corte.

## Decisão de corte

Decidido em 07/12/2026. As despesas de 2025 e 2026 ficam encerradas. As 6 linhas de `expense` (R$ 6.617,92 nominais, inclusive Instagram R$ 3.500,00) não entram na agenda nova e não geram saldo de abertura. A primeira despesa válida é a cadastrada daqui para a frente.

Nenhum outro registro pode ser perdido. Permanecem linha a linha as 4.824 propostas e `amountPaid`, os 50 pagamentos (R$ 129.609,34) com as 50 URLs de comprovante e os documentos ligados, os 5 proprietários e 8 vínculos, as 2 casas, as organizações, as permissões, `proposalCost` e a junção. Recebimentos antigos ficam de fora deste corte.

Registro em [D-10](../../project/project-decisions.md).

## Fora de escopo

Alteração de runtime, banco e consulta à produção. Importar ou reinterpretar as 6 despesas históricas.

## User stories ou cenarios principais

- Inventariar origem e qualidade. Inventário identifica versões, consumidores, fontes e diferenças de centavos por campo.
- Validar fluxo e decisões. Gestor consegue percorrer cadastro, baixa e correção no protótipo.

## Criterios de aceite

- `R-01` Inventário identifica versões, consumidores, fontes e diferenças de centavos por campo
- `R-02` Uma despesa com data e sem prova permanece pendente de quitação
- `R-03` Inventário explicita o que foi confirmado no código e o que depende de acesso ou validação futura.
- `R-04` Um valor histórico cuja unidade ou calendário é incerto fica classificado para revisão.
- `R-05` Gestor consegue percorrer cadastro, baixa e correção no protótipo
- `R-06` Políticas de distribuição e fiscal sem aprovação permanecem pendentes nas fases pertinentes
- `R-07` Parecer final registra o corte: despesas de 2025 e 2026 não entram; os demais registros permanecem linha a linha; a fase 1 abre a agenda vazia.
- `R-08` Os responsáveis e a evidência necessária ficam registrados nas decisões ainda abertas.

## Requisitos implicitos esperados

Distinguir código inspecionado, hipótese e decisão aprovada. Não consultar dados sensíveis ou inferir valores reais das simulações. Auditoria documental e protótipo com gestor.

## Casos de erro e borda obrigatorios

- Uma despesa com data e sem prova permanece pendente de quitação. Prova em `T-01`.
- Políticas de distribuição e fiscal sem aprovação permanecem pendentes nas fases pertinentes. Prova em `T-02`.

## Impacto esperado

Permitir que o MVP seja revisado com corte seguro e perguntas atribuídas.

## Areas impactadas

Documentação e inspeção estática dos dois repositórios de aplicação.

## Restricoes e cuidados

Fase documental. Trabalhar com auditoria estática, protótipo e fixtures sintéticas.

## Dependencias

Acesso de leitura e identificação de responsáveis. Referência: nenhuma fase anterior.

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → Revisão de código e ensaio de reconciliação sintética.
- `R-02` → `T-01` → Revisão de código e ensaio de reconciliação sintética.
- `R-03` → `T-01` → Revisão de código e ensaio de reconciliação sintética.
- `R-04` → `T-01` → Revisão de código e ensaio de reconciliação sintética.
- `R-05` → `T-02` → Sessão guiada e registro de decisões, com CT8 e CT15 em papel.
- `R-06` → `T-02` → Sessão guiada e registro de decisões, com CT8 e CT15 em papel.
- `R-07` → `T-02` → Sessão guiada e registro de decisões, com CT8 e CT15 em papel.
- `R-08` → `T-02` → Sessão guiada e registro de decisões, com CT8 e CT15 em papel.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 0](../../../../../eventhub-financial-feature/16-implementacao/fase-00-descoberta.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/delivery-and-known-gaps.md).

## Operacao

- tipo: `spec`
- proxima task: nenhuma nesta fase
- execucao recomendada: `normal`
- repo-local: `nao se aplica`
- review pre-implementacao: `corte decidido`
- proxima acao: `executar a Fase 01 com agenda vazia`
- entrada publica recomendada: `fw:review`
