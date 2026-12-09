# Design — Convidados isentos na locação

## Contrato e persistência

Adicionar `exemptGuestCount` à entrada autenticada de cotação, criação e edição e persistir a quantidade por opção. A resposta inclui o total de convidados e pagantes. Reusar `proposal-amounts.ts` e os schemas da prévia e gravação. A base de cálculo recebe pagantes e os serviços recebem convidados totais. Preservar os ramos legados de `PER_PERSON_HOUR` e testar o ramo com receita no mês. Exemplo sem piso, desconto e extras: 50 convidados, 5 isentos, tarifa de R$ 100, locação de R$ 4.500. Com piso de R$ 4.800, mostrar R$ 4.800 como locação.

Usar a mesma rotina de cálculo na cotação e na persistência. Gravar dados comerciais e composição na mesma operação. O servidor aplica somente ajustes compatíveis já gravados ao processar recalculações públicas legadas.

## Interfaces

Usar campo numérico em `PerPersonProposalForm` e `ProposalEdit`, com texto auxiliar “45 de 50 convidados pagantes”. Atualizar `ProposalQuoteSummary` e o detalhamento de `ProposalView`. Usar a cotação retornada para a referência por pagante e ocultá-la quando forem zero. Mostrar a mensagem do piso junto da composição.

Usar componentes atuais, foco visível e erros relacionados ao campo. Enquanto houver preço desatualizado, sinalizar recálculo e bloquear publicação de composição incompleta.

## Passada transversal

| Frente | Consequência |
|---|---|
| Arquitetura | Contrato aditivo entre API e painel na topologia existente. |
| Dados | Migração aditiva no PlanetScale. Preservar propostas antigas e testar os dois formatos. |
| Interface | Reusar o sistema visual do painel e a marca do espaço no link. |
| Operação | Acompanhar erros de cotação, validação, sem registrar contatos, links ou preços negociados. |
| Segurança | Autorizar alterações no backend pelo espaço da proposta. Revisar allowlist e incluir testes negativos em novas rotas públicas. |
| Consistência | Persistir composição e dados comerciais atomicamente. |

## Provas e rollout

Cobrir limites, ausência do campo no legado, ambos os modelos, ramo com receita mensal, piso, serviços obrigatórios, total manual e rejeição de permissão. No navegador, passar de 50 para 45 pagantes e verificar a mesma composição antes de salvar, após reabrir e no link.

Aplicar schema aditivo por deploy request conforme a operação da repo. Publicar API retrocompatível antes do painel. Reverter primeiro o painel dependente do novo contrato e preservar os dados gravados. Atualizar `project/api-endpoints.md` e o topic de preços na execução.
