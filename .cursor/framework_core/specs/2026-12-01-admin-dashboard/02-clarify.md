# Clarificações

## Confirmado

O MVP tem somente consulta global de espaços e usuários. A busca mantém o total de cada card. O admin de organização ou espaço continua limitado ao respectivo escopo.

## Decisões e premissas

| ID | Pergunta | Proposta para revisão | Consequência |
|---|---|---|---|
| C-01 | Onde registrar autorização global e como conceder e revogar o acesso? | Vínculo explícito por `User.id`, consultado no servidor a cada acesso. Concessão inicial e revogação por procedimento interno aprovado. | Implementado localmente conforme o [ADR 0002](../../project/adrs/0002-acesso-global-admin-dashboard.md). A primeira concessão no ambiente depende do operador autorizado. |
| C-02 | Como registrar datas novas e recuperar as antigas? | Adotar data persistida para novos cadastros. Até existir fonte comprovada, retornar `null` e exibir “Indisponível”. | O MVP pode seguir com datas indisponíveis. Qualquer migração ou preenchimento retroativo exige desenho separado e fonte verificada. |
| C-03 | Qual fuso usar na apresentação? | `America/Sao_Paulo` como premissa de exibição. Transportar instantes em UTC. | Aplicado localmente, sujeito à revisão. Um cadastro próximo à meia-noite pode aparecer no dia anterior ou seguinte conforme o fuso. |
