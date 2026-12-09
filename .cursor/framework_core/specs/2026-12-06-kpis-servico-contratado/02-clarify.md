# Decisões e lacunas

## Perguntas críticas

- O que é contratado?
- Serviço com zero entra no menos contratado?
- A contagem pode ir na listagem pública?

## Respostas confirmadas

- O pedido tira Tipo de cobrança, Foto e Nome A a Z e troca os cards de preço fixo e por hora.
- A busca, o total cadastrado, o botão **Novo Serviço** e o restante da tela modernizada ficam.
- No produto, proposta fechada é `Proposal.approved`. Isso ocorre ao criar `DateEvent` `EVENT`, `PRODUCTION` ou `BARTER`, e volta a falso quando esse evento é apagado.

## Requisitos implícitos confirmados

- Os cards olham o espaço inteiro, não o resultado da busca.
- A grade sem o select de ordem permanece A–Z.
- Quem não tem `EDIT_VENUE_SERVICES` continua sem criar, editar ou excluir.

## Premissas assumidas

- Contratado = propostas aprovadas distintas do mesmo espaço que incluem o serviço. Hora, pessoa, cortesia e valor não mudam a conta. Risco: se "contratado" quiser dizer só evento com pagamento, ou a soma de horas, os cards contam a pergunta errada.
- Zero concorre ao menos contratado. Empate desempata pelo nome A–Z. Se ninguém foi contratado, os dois cards mostram **Nenhum**, sem eleger um nome. Risco: o menos contratado pode ser um serviço nunca usado, e um empate no zero escolhe o primeiro nome.
- Um único serviço com contagem acima de zero aparece nos dois cards. Risco: os cards parecem repetidos de propósito.
- Só `VIEW_VENUE_SERVICES` daquele espaço recebe `contractedCount`. `EDIT_VENUE_SERVICES` sozinho não revela a contagem. Risco: um editor sem a permissão de ver vê **—** nos dois cards.
- A listagem anônima continua 200 e sem o campo. Risco: o painel sem sessão mostra **—** em vez de **Nenhum**, mesmo com o catálogo visível.

## Perguntas de erro e borda ainda abertas

Nenhuma. As bordas de outro espaço, linha duplicada, empate, catálogo zerado e chamada sem permissão já têm cobertura em `R-04`, `R-05` e `R-06`.

## Itens bloqueantes

Nenhum.

## O que pode seguir mesmo com lacunas

`T-01` e `T-02` seguem pelas premissas acima. Uma correção de "contratado" muda a função de contagem e os exemplos do teste, sem reabrir o desenho da tela.
