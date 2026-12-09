# Decisões e premissas

| Tema | Decisão para a primeira versão | Motivo ou condição de revisão |
|---|---|---|
| Paginação | Cinco por vez, com anterior e próxima. | Confirmado no pedido. O total global de páginas é dispensável para percorrer a lista. |
| Navegação | **Ir para o orçamento** abre os detalhes internos na mesma aba. | Confirmado no pedido. A mesma aba conserva o caminho de volta para a Agenda. |
| Dia livre | A visualização Mês aciona o painel quando a data civil não tem compromisso válido no calendário completo. A verificação usa os eventos antes do filtro visual. | Um filtro pode esconder uma reserva. Dias parcialmente ocupados continuam com o fluxo de compromissos. |
| Datas próximas | Consulta opcional de ±7 dias, considerando data original a partir de hoje. | É uma janela inicial para manter a busca útil e barata. O modelo atual não comprova flexibilidade do cliente. |
| Sinais disponíveis | Usar visita passada registrada, `knowsVenue` e criação. | Interações, respostas e horário comercial efetivo precisam de fonte própria para melhorar a ordem. `updatedAt` pode indicar alteração técnica. |
| Preço e pesos | Pesos iniciais definidos no design. Usar piso configurado para a data e, quando existir, a referência do piloto. | A análise observou 18/53 aprovados com visita e 25/2.421 sem visita em 2026, mas comparou grupos de perfis diferentes. Os pesos precisam de avaliação com o uso real. |
| Legado e versões | Consultar a data principal do orçamento. Em proposta com opções, representar o orçamento uma vez e sinalizar a necessidade de conferir a composição vigente. | Alternativas guardadas só em JSON exigem uma fonte indexável por data ou outra decisão de modelagem. A proposta precisa continuar acessível pelo botão. |
| Contrato e pagamento | Excluir aprovação, pagamento registrado, contrato confirmado quando houver marcador confiável e compromisso de fechamento. | PDF genérico e aceite de termos são evidências ambíguas. A checagem usa estados confiáveis existentes, sem supor que toda minuta é assinatura. |
| Limites de desempenho | Metas iniciais de homologação em `03-design.md`. | Reavaliar com medição no ambiente de teste. Densidade por dia importa mais do que volume total. |

Em 12/12/2026, a extração tinha 74 pedidos em aberto para a mesma data. Em 24/12 não havia pedido exato. Esses dois cenários orientam a prova de paginação e de estado vazio. Os dados vêm de uma extração, então os testes devem reproduzir a distribuição com registros sintéticos.
