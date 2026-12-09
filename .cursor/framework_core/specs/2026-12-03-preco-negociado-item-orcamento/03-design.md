# Design — Preço negociado por item do orçamento

## Contrato e persistência

Na cotação autenticada enviar ajustes por chave semântica da linha (locação/extra) ou ID do serviço, com unidade e valor em precisão de centavos na fronteira. Persistir intenção de override e `unitPrice` efetivo no snapshot, reutilizando `ProposalService` para valores calculados dos serviços. Não fazer migração monetária global. Validar chaves contra linhas realmente cotadas, recalcular `amount` no servidor e devolver referência e valor efetivo ao painel. Separar snapshot público de dados internos. Remover ajuste quando a linha for retirada. No legado, recotação pública reaproveita overrides salvos de linhas compatíveis; entradas públicas de override são recusadas.

Usar a mesma rotina de cálculo na cotação e na persistência. Gravar dados comerciais e composição na mesma operação. O servidor aplica somente ajustes compatíveis já gravados ao processar recalculações públicas legadas.

## Interfaces

Na linha **Hora extra**, mostrar a tarifa automática de referência e permitir informar o preço negociado. Aplicar a tarifa negociada à quantidade cobrada após a cortesia e exibir a unidade da tarifa. O resumo do evento mostra a duração integral.

Expandir editor na linha da composição e marcar **Preço ajustado** quando ativo. Reusar `ProposalQuoteSummary`, `DashboardServiceChoices` e a formatação existente. Preservar foco ao abrir e fechar; mostrar erro na linha e atualização de total sem deslocar o formulário.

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

Cobrir 2 h × R$ 250, cortesia na mesma linha, serviço fixo e por pessoa, mudar quantidade, restaurar referência, remover serviço, rejeitar unidade incompatível e acesso indevido. Conferir que link reaberto mostra somente o valor efetivo após uma alteração no catálogo.

Aplicar schema aditivo por deploy request conforme a operação da repo. Publicar API retrocompatível antes do painel. Reverter primeiro o painel dependente do novo contrato e preservar os dados gravados. Atualizar `project/api-endpoints.md` e o topic de preços na execução.
