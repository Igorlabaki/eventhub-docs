# Spec — Edição de datas de pernoite

## Problema e escopo

A edição usa a data de início e apenas o horário do fim. Ao salvar, a API reconstrói os dois instantes com aquela data. O escopo é a edição do painel, a prévia e a persistência. A criação, o link público, a agenda e o reparo de dados históricos ficam fora do pedido.

## Requisitos

- **R-01** — Exibir e preencher data e hora de check-in e checkout a partir de `startDate` e `endDate`.
- **R-02** — Editar outro campo, salvar e reabrir preserva os quatro valores de uma estadia de várias noites.
- **R-03** — Alterar o checkout, salvar e reabrir exibe o novo intervalo.
- **R-04** — Formulário e API rejeitam datas ou horários inválidos, intervalo incompleto e checkout igual ou anterior ao check-in. Rejeitar antes de gravar proposta ou serviços.
- **R-05** — Prévia, noites, valores e limites de horas de serviço usam o intervalo integral, inclusive checkout no dia seguinte em horário menor.
- **R-06** — Preservar horário local, regras de diária, serviços, cortesias, desconto e valor manual.
- **R-07** — Edição convencional aceita o contrato de data única. Autenticação e autorização continuam ligadas à proposta e ao espaço.
- **R-08** — Pernoite sem data final válida exige checkout explícito antes de salvar.
- **R-09** — Exibir as duas datas também para propostas da categoria `EVENT` em espaços com pernoite.

## Operacao

- tipo: `spec`
- proxima task: nenhuma
- execucao recomendada: `task a task`
- proxima acao: revisão de entrega
- entrada publica recomendada: `fw:review`
