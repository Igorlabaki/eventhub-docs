# Design — Horas extras de cortesia na locação

## Contrato e persistência

Acrescentar `extraHourCourtesyQuantity` ao contrato autenticado e ao orçamento. O cálculo deve distinguir extras apuradas antes do piso, quantidade de cortesia, extras cobradas, duração cobrável e duração integral. Reusar o ramo de extras de `proposal-amounts.ts`; no ramo horário puro, reduzir apenas a duração faturável. Combinar convidados pagantes, preço efetivo e horas cobradas antes do piso e desconto. Evitar aplicar o mesmo abatimento à base horária e a uma linha extra.

Usar a mesma rotina de cálculo na cotação e na persistência. Gravar dados comerciais e composição na mesma operação. O servidor aplica somente ajustes compatíveis já gravados ao processar recalculações públicas legadas.

## Interfaces

Na prévia, expandir edição na linha **Horas extras**. A linha mostra, por exemplo, “2 h extras · 1 h de cortesia · 1 h cobrada”. Em `ProposalView`, apresentar o mesmo detalhamento junto a **Seu investimento** e a duração de 6 h no resumo do evento.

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

Cobrir sem duração padrão, zero extras, 4 h → 6 h, reduzir duração abaixo da cortesia, modelo por pessoa hora puro e ramo de extras, piso, preço negociado e link legado. Conferir no navegador composição de 1 h extra cobrada sem reduzir as 6 h de evento.

Aplicar schema aditivo por deploy request conforme a operação da repo. Publicar API retrocompatível antes do painel. Reverter primeiro o painel dependente do novo contrato e preservar os dados gravados. Atualizar `project/api-endpoints.md` e o topic de preços na execução.
