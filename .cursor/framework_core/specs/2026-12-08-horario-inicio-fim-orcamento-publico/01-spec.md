# Horario de inicio e fim no orcamento publico

## Problema

No link do orcamento enviado, "Alterar orcamento" pede o dia, os convidados e a quantidade de horas. O horario de inicio gravado pela casa permanece, e as horas so empurram o fim. O cliente nao escolhe o inicio nem o fim.

## Objetivos

- o cliente escolhe inicio e fim no mesmo modal
- os dois horarios cabem na abertura e no fechamento cadastrados pela casa
- o servidor grava esses relogios e recalcula o valor com a conta que ja existe
- um horario fora da faixa nao grava, mesmo que a tela seja contornada

## Fora de escopo

- pernoite, check-in, check-out e noites minimas
- orcamento com mais de um dia, inclusive locacao por hora que termina 00:00 no dia seguinte
- modal de opcao publicada, que ja tem inicio e fim livres
- agenda, data ocupada, servicos, cortesia e cadastro da abertura e do fechamento
- formulario do painel e formulario publico de orcamento novo, alem de passar a usar a mesma lista de horarios
- virada de meia-noite quando o fechamento e anterior a abertura

## User stories ou cenarios principais

- o cliente abre o orcamento de um dia, troca 18:00-22:00 por 19:00-23:00 dentro da faixa da casa, e ve o horario e o total novos
- a casa abre as 10:00 e fecha as 22:00; 09:30 e 22:30 nao entram na lista e o servidor recusa se forem enviados
- o cliente so muda o dia ou os convidados e mantem o horario que a equipe gravou, mesmo fora da faixa

## Criterios de aceite

- `R-01`: o modal mostra inicio e fim preenchidos com o horario atual e nao mostra mais "Horas de locacao"
- `R-02`: as opcoes sao horas cheias e meias horas na mesma faixa do formulario publico de orcamento novo; com abertura e fechamento, o modal mostra "Horario disponivel: {abertura} - {fechamento}"
- `R-03`: um par valido grava inicio e fim em wall-clock e a pagina mostra esse horario e o total novo
- `R-04`: se o inicio ou o fim enviado diferir do gravado e cair fora da faixa, o servidor recusa, o modal mostra o motivo e o total da pagina nao muda
- `R-05`: reenviar o mesmo inicio e o mesmo fim, mudando so dia ou convidados, grava mesmo se esse par estiver fora da faixa
- `R-06`: fim anterior ou igual ao inicio, campo vazio ou minuto que nao seja 00 ou 30 nao grava
- `R-07`: sem abertura e sem fechamento, a lista e o dia inteiro de 00:00 a 23:30; se o fechamento for anterior a abertura, nao ha horario novo e o modal manda falar com a equipe
- `R-08`: orcamento aprovado, pago ou com mais de um dia continua bloqueado com as mensagens que o modal ja usa
- `R-09`: o desconto permanece so quando dia, convidados, inicio e fim gravados nao mudam; qualquer mudanca de relogio zera o desconto
- `R-10`: as horas ja gravadas de um servico por hora nao sao substituidas pela duracao nova; se passarem dessa duracao, a gravacao falha com a mensagem que o calculo de servico ja devolve
- `R-11`: a rota continua publica de proposito, ignora desconto vindo no corpo e nao devolve a tabela de preco da casa

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: quem tem o link altera enquanto o orcamento nao estiver aprovado ou pago; nao ha login novo
- erros e mensagens esperadas: cada campo invalido aponta o motivo; falha de rede ou do servidor aparece no modal e o total anterior permanece
- observabilidade minima: o historico da proposta registra a atualizacao do cliente; nao ha metrica nova
- concorrencia, idempotencia ou retry: a previa e a chave de revisao da locacao por categoria permanecem; enviar o mesmo par nao cria outro contrato
- rollout, fallback ou degradacao: a API deixa de aceitar `hours`; pagina e API sobem juntas

## Casos de erro e borda obrigatorios

- caso: inicio ou fim fora da faixa, diferente do gravado
  impacto: o orcamento oficial ficaria fora do horario da casa
  cobertura esperada: teste do use case recusa; o modal exibe a mensagem e nao troca o total
- caso: par gravado fora da faixa, reenviado igual
  impacto: mudar so o dia ficaria impossivel para orcamento feito no painel
  cobertura esperada: teste do use case grava dia ou convidados novos e mantem os relogios
- caso: fechamento anterior a abertura
  impacto: a lista vazia pareceria defeito
  cobertura esperada: teste da lista vazia e mensagem de falar com a equipe; o servidor recusa horario novo
- caso: servico por hora com mais horas do que a duracao nova
  impacto: a linha ficaria acima do evento
  cobertura esperada: teste do use case nao grava e devolve a mensagem ja usada no calculo de servico
- caso: locacao por hora que termina 00:00 no dia seguinte
  impacto: o modal de um dia nao representa esse fim
  cobertura esperada: teste do use case responde a mensagem de mais de um dia
- caso: corpo antigo so com `hours`, ou desconto no corpo
  impacto: cliente em cache ou chamada manual mudaria o valor por outro contrato
  cobertura esperada: o schema recusa `hours` ausente de inicio e fim; desconto no corpo nao entra na conta

## Impacto esperado

O card "Seu investimento" passa a alterar o intervalo do evento, nao so a duracao a partir do inicio antigo. Horas extras continuam saindo da duracao ja calculada entre as duas datas, com o arredondamento para baixo que `calcEventDuration` ja faz. Locacao por hora continua cobrando os minutos desse intervalo.

## Areas impactadas

- `art56_server_v3`: schema, use case e testes de `recalculate-public-proposal`; uma linha em `project/api-endpoints.md` e a regra em `product/02-business-rules.md` e `topics/pricing-and-proposal-calculation.md`
- `eventhub-vista-dashboard`: `RecalculateProposalDialog`, o tipo enviado por `proposal.service`, e a lista de horarios hoje privada em `ClientPerPersonProposalForm`

## Restricoes e cuidados

- wall-clock, decisao D-06; nao converter o horario para instante UTC
- nao recalcular o total no navegador
- nao publicar preco de catalogo, minimo ou tabela
- nao criar schema nem migration
- a faixa da tela e a do servidor sao a mesma regra, com os mesmos exemplos nos testes

## Dependencias

- `PUT /proposal/presentation/:proposalId/recalculate` ja grava dia, duracao, convidados e valor
- a apresentacao publica do orcamento ja traz `openingHour` e `closingHour`
- o formulario publico de orcamento novo ja filtra a lista em `generateTimeOptions`

## Mapeamento leve requisito -> task -> prova

- `R-01` -> `T-02` -> componente
- `R-02` -> `T-02` -> unitario da lista
- `R-03` -> `T-01` e `T-02` -> use case e browser
- `R-04` -> `T-01` e `T-02` -> use case e componente
- `R-05` -> `T-01` -> use case
- `R-06` -> `T-01` -> schema e use case
- `R-07` -> `T-01` e `T-02` -> unitario
- `R-08` -> `T-01` -> use case
- `R-09` -> `T-01` -> use case
- `R-10` -> `T-01` -> use case
- `R-11` -> `T-01` -> schema e controller

## Perguntas em aberto

Nenhuma bloqueante. As premissas fechadas estao em `02-clarify.md`.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `nao feita; o codigo das duas tasks ja foi escrito`
- proxima acao: `provar no browser e, se quiser, revisar a entrega`
- entrada publica recomendada: `fw:review`
