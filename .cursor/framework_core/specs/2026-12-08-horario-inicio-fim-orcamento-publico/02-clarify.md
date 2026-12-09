# Clarify

## Perguntas criticas

Nenhuma em aberto. As respostas abaixo vieram do pedido e do comportamento ja gravado.

## Respostas confirmadas

- O cliente muda inicio e fim, nao a quantidade de horas. A duracao e a diferenca entre os dois relogios.
- A faixa e a abertura e o fechamento cadastrados na casa, a mesma do formulario publico de orcamento novo.
- O servidor recusa horario novo fora da faixa. A lista da tela nao e a unica trava.
- Pernoite, check-in, check-out, noites minimas e o modal de opcao publicada ficam fora.

## Requisitos implicitos confirmados

- Dia e convidados continuam no modal.
- Orcamento aprovado ou pago nao e reescrito.
- O valor continua na conta do servidor, com previa e chave de revisao quando a locacao e por categoria.
- Horas extras usam `calcEventDuration`, que arredonda para baixo. Meia hora restante nao vira hora extra.
- Locacao `PER_HOUR` cobra os minutos do intervalo escolhido, como `quoteRental` ja faz.
- Servico por hora guarda a quantidade da linha. Mudar o horario do evento nao a substitui (`product/02-business-rules.md`).
- Datas seguem wall-clock (`project/project-decisions.md#D-06`).

## Premissas assumidas

- O corpo troca `hours` por `startHour` e `endHour`. Nao ha contrato duplo. Risco: uma pagina em cache que ainda manda `hours` falha ate recarregar. A publicacao sobe API e frontend juntos.
- Reenviar o par gravado ignora a faixa. Risco: um orcamento do painel continua fora do horario da casa enquanto o cliente nao mexer no relogio. E o comportamento pedido para nao travar a troca de dia.
- Se o cliente mudar o inicio ou o fim, os dois horarios enviados precisam estar na faixa. Risco: nao da para corrigir so uma ponta quando a outra ficou fora.
- Evento que termina 00:00 no dia seguinte deixa de ser editavel neste modal e recebe a mensagem de mais de um dia. Risco: locacao por hora ate a meia-noite perde o autoatendimento neste link.
- Sem abertura e sem fechamento, vale 00:00 a 23:30 de 30 em 30 minutos. Risco: casa sem cadastro continua aceitando qualquer meia hora, como o formulario novo.
- Fechamento anterior a abertura nao vira janela noturna. Risco: casa que fecha depois da meia-noite nao oferece horario novo neste modal.
- Mudar o relogio, mesmo com a mesma duracao, zera o desconto. Risco: deslocar 18:00-22:00 para 19:00-23:00 tira o desconto publicado.

## Perguntas de erro e borda ainda abertas

Nenhuma. A execucao segue as premissas acima.

## Itens bloqueantes

Nenhum.

## O que pode seguir mesmo com lacunas

`T-01` e `T-02` podem ser executadas com esta spec. `T-02` espera `T-01` para a prova no browser contra a API.
