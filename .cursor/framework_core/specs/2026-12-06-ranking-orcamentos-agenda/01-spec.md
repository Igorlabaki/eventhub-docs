# Requisitos do ranking na Agenda

## Problema

Ao encontrar um dia livre, a equipe precisa pesquisar os pedidos manualmente. A Agenda pode trazer os candidatos mais promissores e reduzir o caminho até o orçamento usado para retomar a negociação.

## Objetivos

Painel lateral na visualização Mês, voltado a dias livres do espaço. A consulta traz pedidos para o dia escolhido. Uma ação opcional consulta pedidos de datas próximas para a equipe avaliar flexibilidade. O card mostra data e horário pedidos, categoria ou tipo, convidados, valor registrado quando disponível e até dois motivos da posição. A ação principal é **Ir para o orçamento**.

## Fora de escopo

Envio automático, alteração da proposta, registro de novos estados comerciais, reprecificação automática e busca dentro de opções salvas em JSON ficam fora desta entrega.

## User stories ou cenarios principais

A pessoa responsável pela Agenda abre um sábado livre, compara cinco pedidos e abre um orçamento para continuar a negociação. Se o dia não tiver pedidos, ela pode consultar datas próximas antes de decidir se vale oferecer uma alternativa.

## Criterios de aceite

| ID | Comportamento verificável | Task e prova |
|---|---|---|
| R-01 | Clicar em um dia livre e futuro, ou em hoje com horário disponível, abre o painel direito da Agenda com a data selecionada. Clicar em compromisso ou em “Mais” abre os detalhes correspondentes. O calendário com mês vazio também permite selecionar o dia. | T-02 · integração da Agenda e navegador |
| R-02 | A lista mostra cinco orçamentos por página. A última pode ter de um a quatro. **Anterior** e **Próxima** substituem a página no mesmo painel e só ficam disponíveis quando houver a respectiva página. Uma nova data inicia na página 1. | T-01/T-02 · API com 12 candidatos, navegação 5/5/2 e volta |
| R-03 | Cada card tem o botão **Ir para o orçamento**, que abre a tela interna `/proposal/:id`. Ao voltar pela navegação da aplicação, restaurar o mês, o dia selecionado e a página enquanto o contexto ainda for válido. | T-02 · navegação real e controle de acesso |
| R-04 | O ranking principal inclui orçamentos ainda negociáveis do próprio espaço e da data pedida, um card por orçamento. Pagamento ou fechamento registrado retira a proposta da prospecção. Horário que conflita, excede a capacidade ou é inválido para o dia não recebe sugestão de oferta. | T-01 · testes de elegibilidade e disponibilidade |
| R-05 | Visita recente e recência ordenam a prospecção. Preço acima do piso e perto da referência ajuda na ordem. Preço, horário operacional ou composição que mereçam revisão ficam sinalizados. Empates seguem uma ordem estável entre páginas. | T-01 · tabela de regras, empates e casos legados |
| R-06 | **Consultar datas próximas** carrega uma lista separada com cinco por página, data pedida e indicação **Confirme se o cliente aceita outra data**. Pedido com data original já passada não aparece e a simulação respeita o intervalo de horário na data escolhida. | T-01/T-02 · teste de consulta sob demanda |
| R-07 | Espera, lista vazia, erro com nova tentativa, data que ficou indisponível e falta de acesso têm estados próprios. Uma resposta atrasada de outro dia nunca substitui a data aberta. ESC fecha o painel e devolve o foco ao dia acionado. | T-02 · testes de estado, corrida e teclado |
| R-08 | A API valida autenticação e permissões no espaço antes de buscar candidatos. A saída exclui telefone, e-mail, documentos e mensagens. A página de detalhes continua validando o acesso ao abrir o orçamento. | T-01/T-02 · 401, 403, 404 e acesso cruzado |
| R-09 | A Agenda faz **zero** consultas de ranking ao abrir, trocar o mês ou alternar filtros. A consulta roda para a data acionada, devolve até cinco cards e atende os limites de latência definidos no design. | T-01/T-02/T-03 · rastreamento de rede e benchmark |
| R-10 | Uma reserva criada entre a abertura do painel e o próximo pedido é considerada na próxima resposta da API. A Agenda invalida resultados após uma alteração local de disponibilidade. O fechamento real continua sujeito à confirmação de disponibilidade do fluxo de agendamento. | T-01/T-02 · teste de concorrência e atualização |

## Requisitos implicitos esperados

Usar a data civil do espaço em todos os estados e respeitar a autorização da Agenda e do orçamento, inclusive ao voltar pelo histórico.

## Casos de erro e borda obrigatorios

Cobrir mês sem eventos, data passada, hoje após o último horário, evento atravessando meia-noite, empate na sexta posição, cursor vencido, aniversário sem valor calculado, mínimo sazonal e proposta de outro espaço. Os resultados devem distinguir lista vazia, revisão de cotação e indisponibilidade.

## Impacto esperado

Reduzir o tempo entre encontrar um dia livre e abrir um orçamento que pode preenchê-lo.

## Areas impactadas

Agenda e navegação de detalhes no `frontend`, consultas de disponibilidade e propostas no `backend` e contrato em `docs`.

## Restricoes e cuidados

Provar o desempenho em homologação e conservar a checagem transacional de conflitos quando uma reserva for gravada.

## Dependencias

Painel lateral do redesign, permissão de detalhes do orçamento e convenções de wall-clock.

## Mapeamento leve requisito -> task -> prova

Cada linha dos critérios tem a task e a respectiva prova. A [tarefa de homologação](04-tasks.md) junta a API e o painel.

## Perguntas em aberto

[Decisões e premissas](02-clarify.md) registra os pesos e sinais comerciais a calibrar.

## Operacao

- Tipo: spec
- Próxima task: `T-01`
- Execução recomendada: API antes do painel, com prova integrada ao final.
- Próxima ação: revisar o contrato e iniciar `T-01`.
- Entrada pública recomendada: `fw:run T-01` a partir desta spec.
