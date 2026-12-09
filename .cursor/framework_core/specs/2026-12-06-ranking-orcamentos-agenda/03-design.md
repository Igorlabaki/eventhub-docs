# Design técnico

## Agenda e navegação

Reusar `VenueSchedule`, `VenueScheduleView` e o `Sheet` do redesign. O dia acionável é um controle acessível da grade mensal, com Enter e Espaço e sem capturar cliques em chips, “Mais” ou mudança de mês. Usar os dados completos da Agenda para habilitar o dia, e a verificação da API como decisão final. A lista do mês pode ficar vazia e a grade continua disponível.

No painel, título com data, lista atual, paginação e link por card. Exibir a data como `DD/MM` e valores em BRL. A lista de datas próximas é aberta explicitamente por **Consultar datas próximas**, com volta para os pedidos exatos. O painel usa a mesma abertura à direita em telas grandes e o padrão responsivo existente em telas estreitas. Guardar o estado de volta no histórico interno da Agenda, incluindo cursor da página atual e chaves anteriores, sem dados pessoais na URL.

## Contrato e autorização

`GET /venue/:venueId/schedule/opportunities?date=YYYY-MM-DD&mode=exact|nearby&cursor=...`. `mode` padrão `exact`. Usar Zod para UUID, data civil válida, modo e cursor com tamanho máximo. O servidor fixa o tamanho em cinco. Resposta no envelope de sucesso do projeto, com `data: { date, mode, items, nextCursor, availability }`. `nextCursor` é `null` no fim. `availability` é `free` ou `unavailable`. Cada item tem `proposalId`, `requestedStart`, `requestedEnd`, `eventCategory`, `type`, `guestNumber`, `amountCents`, `reasonCodes` e `reviewCodes`. Horários são wall-clock. Valor ausente sai como `null` e é exibido como “Valor a revisar”. Sem dados individuais de contato no payload.

Autenticar com o middleware comum e autorizar simultaneamente `VIEW_VENUE_CALENDAR`, `VIEW_VENUE_PROPOSALS` e acesso a `VIEW_PROPOSAL_INFO` com o escopo de permissão aplicável à proposta e ao espaço. Reusar a resolução de permissões existente e os atalhos de papel já previstos nela. Se detalhes variam por proposta, aplicar o respectivo escopo na seleção antes de paginar. Retornos `401` sem sessão, `403` sem permissões, `404` para espaço inexistente ou invisível, `400` para data inválida, passada ou cursor incompatível. `200` vazio para ausência de candidatos e `200` com `availability: unavailable` quando houver compromisso que invalide a seleção. Cursor expirado dá `409` com código para voltar à primeira página. Resposta privada, `Cache-Control: private, no-store`.

## Seleção e ordem

1. Interpretar a data clicada em wall-clock e usar os limites civis `[início, próximo dia)`. O relógio do servidor em São Paulo determina hoje e o horário corrente. Validar compromisso com a mesma semântica de sobreposição da Agenda, `start < fim` e `end > início`. Incluir bloqueios, visitas e reservas provisórias que o agendamento considera impeditivos. Usar a mesma verificação para todos os dias, inclusive quando a grade foi filtrada.
2. Selecionar propostas do espaço em `[início, próximo dia)` pelo `startDate` da data principal. Em `nearby` usar somente ±7 dias e excluir o dia selecionado, as datas passadas e propostas cujo horário inicial do evento já passou. Excluir fechadas, pagas ou com pagamento/contrato confirmado e fechamento vinculado. Checar canal utilizável pela mesma validação que o detalhe consegue usar, devolvendo só o resultado dessa checagem internamente. Usar sinais de relações indexadas, como registros de pagamento e compromissos de fechamento. Excluir registros com intervalo inválido ou convidados acima de capacidade conhecida.
3. Conferir se o intervalo pedido cabe na data alvo. Em `nearby`, transpor o horário e a quantidade de dias para a nova data, mantendo a duração em dias civis e a hora local. Em ambos os modos, verificar o período completo, inclusive se cruza a meia-noite. Aplicar `openingHour`/`closingHour` como revisão quando o horário foge da operação configurada. Preço abaixo do piso, valor ausente ou caso de composição pendente recebem revisão explícita e ficam depois dos candidatos prontos. Uma proposta próxima sempre exige confirmação do cliente e cotação para a nova data.
4. Pontuar pelos critérios abaixo, sem chamar Relatórios nem recalcular o orçamento individual. O mínimo usa a mesma configuração vigente da precificação para data e categoria quando aplicável. Na ausência de piso e referência, o critério de preço rende zero. Em `nearby` o valor registrado é da data original. O critério de preço rende zero até a indicação de recálculo no orçamento.

| Critério | Pontos |
|---|---|
| Intenção | 45 por visita passada registrada há até 60 dias, 20 por visita anterior a isso, 10 se apenas conhece o espaço, 0 nos demais. Usar a data da visita mais recente que já terminou. |
| Recência do orçamento | 30 até 21 dias desde a criação, 20 de 22 a 45, 10 de 46 a 60, 0 acima de 60. |
| Preço | Referência = maior entre piso e referência calibrada do espaço, quando disponíveis. Para AR756, usar R$ 4.400 como parâmetro inicial do piloto. Acima ou igual ao piso, somar 20 até 1,5× a referência, 14 até 2× e 8 acima de 2×. Preço ausente, abaixo do piso ou referência ausente rende zero. Comparar em centavos. |
| Perfil | 5 no piloto AR756 para corporativo de até 60 pessoas. Demais perfis e espaços começam em 0. |

Ordem lexicográfica em `exact` por prioridade de revisão ascendente, pontuação descendente, criação descendente e ID ascendente. Em `nearby`, usar a distância de dias ascendente depois da pontuação e antes da criação. Para a prioridade de revisão próxima, contar as pendências adicionais comuns aos dois modos. Exibir os motivos por enum, com mensagens da interface como **Pediu este dia** e **Visitou recentemente**, sem apresentar o score como chance de aprovação.

## Paginação e custo

- Consultar por demanda via TanStack Query, com chave composta por usuário ou sessão, espaço, data, modo e cursor. Uma consulta em voo por chave. Cancelar a requisição anterior quando a seleção mudar e renderizar somente a chave corrente. Reaproveitar páginas recentes por até 30 segundos na sessão, limitar a retenção do cache de páginas a 2 minutos e invalidar após mutações locais de Agenda, proposta ou visita que atinjam o espaço. Limpar cache ao sair ou trocar o contexto autenticado.
- No repositório, restringir a faixa de candidatos com predicados indexáveis por espaço e início, reusando `Proposal(venueId, startDate)`. Avaliar disponibilidade por intervalo e checagens por proposta com os índices atuais de `DataEvent` em `venueId` e `proposalId`. A consulta pode exigir um índice composto em `DataEvent` se o plano mostrar que a leitura cresce com todo o histórico da Agenda. Usar agregação de visita e checagens de fechamento em lote, cálculo de inteiros e projeção estreita. Configuração uma vez por requisição. Testar o plano no banco de homologação antes de escolher um índice aditivo. Usar SQL parametrizado quando a composição não tiver bom plano pelo Prisma. A ordenação e a seleção ocorrem sobre o recorte, antes de `LIMIT 6`. A sexta linha define a existência de próxima página.
- Usar cursor assinado e versionado, escopado ao usuário, espaço, data e modo, com os valores de ordenação, instante de referência para faixas de recência e validade de 10 minutos. Aplicar busca pela última chave para avançar. **Anterior** reutiliza os cursores já visitados. Empates e conjunto estável não repetem nem pulam itens. Mudanças externas são lidas a cada requisição, então a sequência representa dados atualizados e pode mudar. A interface evita IDs duplicados durante um percurso para a frente e oferece voltar ao início se a página ficou obsoleta. Na atualização local, reiniciar da primeira página. A disponibilidade é validada a cada pedido que chega ao servidor e no agendamento efetivo.
- A consulta de disponibilidade deve carregar os campos do intervalo, sem hidratar eventos, serviços ou propostas inteiras. Nenhum `COUNT(*)` de totais para paginação, `OFFSET`, fan-out por candidato, chamada de terceiros ou consulta ao histórico anual. O backend pode reavaliar o recorte indexado por página. Cache de página evita reprocessar voltas recentes e a Agenda não faz precálculo mensal. Se o plano ou a latência falharem no cenário denso, ajustar consultas e índices antes de liberar. Uma projeção indexada é uma evolução condicionada a medição, sem introduzir dependência de cache distribuído na primeira versão.

### Orçamento de desempenho

| Métrica | Meta inicial de homologação |
|---|---|
| Rede sem clique | Zero chamadas de ranking ao abrir a Agenda, navegar mês ou mudar filtro |
| Custo por página | Até quatro consultas de dados além da resolução de auth, quantidade constante com o número de candidatos. Até seis linhas de ranking lidas da saída do SQL e cinco enviadas ao navegador |
| Latência API aquecida | p95 de até 300 ms no modo exato e 500 ms no modo próximo, cronometrada no servidor incluindo auth |
| Latência fria | Registrar p95 separadamente para identificar custo de inicialização, sem misturar com a série aquecida |
| Base de prova | Cenário similar aos 4.720 registros do AR756 e cenário com 50 mil propostas no mesmo espaço, 1.000 candidatas para o dia e propostas adicionais de outro espaço |

Coletar pelo menos 100 requisições por modo e cenário após aquecimento, incluindo mistura de primeira página e cursor, com 10 requisições concorrentes em homologação. Guardar plano `EXPLAIN` e latências. Provar que multiplicar as propostas fora da janela não amplia proporcionalmente as linhas lidas. Medir duração da API, duração da consulta, quantidade retornada, cache e erro por modo, sem nomes, contatos, IDs de propostas ou conteúdo de cursor nos logs.

## Integração, disponibilização e domínios afetados

- Arquitetura: leitura nova dentro do monólito, mantendo router, controller, use case e repositório. Contrato documentado em `project/api-endpoints.md` na entrega.
- Dados: leitura de tabelas existentes. Qualquer índice novo depende do plano de execução e segue a migração aditiva do projeto.
- Interface: reuso do painel, estados acessíveis e prova desktop e mobile. Preservar a navegação de compromissos.
- Observabilidade: validar latência aquecida e fria, erros, volume e cliques no botão por modo. Conversão comercial depende de uma fonte de contato e fechamento atribuível.
- Segurança: autorizar cada página no backend, devolver campos mínimos e validar escopo do cursor. Nenhuma ação de contato ou reserva parte da API de ranking.
- Consistência: leitura sob demanda, cancelamento de requisições fora de contexto, corrida de disponibilidade coberta pelo agendamento atual.
- Disponibilizar a API antes do painel. Na primeira homologação, usar o AR756 ou um espaço de teste com a mesma densidade. Rollback do painel remove o acionamento e deixa o endpoint compatível com clientes existentes.
