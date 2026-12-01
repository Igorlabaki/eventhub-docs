# Clarificações

## Premissas adotadas para implementação

| Questão | Premissa de MVP | Verificação pendente |
|---|---|---|
| Quem pode ver o card? | Exigir `VIEW_VENUE_INFO` e `VIEW_VENUE_PRICES` efetivas para a casa. Aplicar no servidor e na exibição do card, seguindo as exceções de papel já vigentes. | Confirmar com produto e testar a matriz de perfis. `VIEW_VENUE_ANALYSIS` é o guard da tela separada de relatórios. |
| Que calendário controla as janelas? | Usar configuração explícita IANA, inicialmente `America/Sao_Paulo` para espaços brasileiros cuja operação adota esse relógio. Usar o dia civil seguinte ao cadastro se `Venue.createdAt` cair depois de meia-noite civil, para contar apenas datas completas. | Conferir o fuso operacional e início comparável nas amostras de homologação. |
| O que fazer com dia sem evento? | Implementar a tabela do briefing e manter zero na média. | Avaliar descontos em dias com pouca ou nenhuma oferta na homologação. Se a amostra mostrar viés material, confirmar com produto uma regra para suprimir a sugestão. |
| Como tratar propostas com múltiplos eventos? | Contar IDs distintos de agenda e converter a proposta uma vez. | Verificar duplicatas e vínculos ausentes. Se houver duplicatas materiais, identificar a origem e propor uma regra verificável. |
| Como medir os 30 dias? | Comparar `Proposal.createdAt` com o instante de cálculo menos 30 × 24 horas, incluindo o limite exato. | Avaliar se 30 dias representam a maturação dos fluxos público e administrativo. |
| Qual o ano aceito? | Ano de quatro dígitos de 1000 a 9998 e mês estritamente `1` a `12` ou `all`. | Confirmar compatibilidade com os valores realmente emitidos pelo painel. |

## O que pode seguir mesmo com lacunas

Cálculo puro, contrato e UI com fixtures podem avançar. Por decisão do solicitante, o card fica disponível para todas as casas com acesso autorizado. A validação agregada e a confirmação das premissas continuam como verificações de homologação.
