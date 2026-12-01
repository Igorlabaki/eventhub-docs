# Clarify — Coluna de criacao e faixa de valor na lista de orcamentos

## Perguntas criticas

Nenhuma pergunta ficou sem premissa. As cinco abaixo vieram abertas do request e a execucao segue a premissa.

## Respostas confirmadas

- a coluna se chama "Criado em", fica ao lado de "Data do Evento" e ordena
- a idade tem so Todos, 7, 15, 30 e 60 dias e se soma ao mes do evento
- total, Valor no mes, conversao e a contagem usam o mesmo corte de idade
- o arraste da lista de orcamentos sai; minimo e maximo sao opcionais e independentes do preco minimo do espaco e do maior valor do mes
- sem campo novo no banco

## Requisitos implicitos confirmados

- `createdAt` ja existe e o detalhe formata com `toLocaleDateString("pt-BR")`
- `minAmount` ja corta `list` e `summarize`; `summarizeWindow` nao recebe `minAmount` e alimenta Valor no mes e `amountMax`
- a comparacao anual de total e conversao ja repete `minAmount`; a de Valor no mes nao
- `GET /proposal/list` exige JWT

## Premissas assumidas

- A lista de eventos nao muda. Risco se estiver errada: a tela de eventos fica com o arraste enquanto a API ja aceita teto. Correcao fica numa task so de `VenueEvents.tsx`.
- Minimo e Maximo sao dois campos digitaveis, nao um slider de dois pontos. O valor e enviado no blur e no Enter, nao a cada tecla. Risco se estiver errada: trocar os campos por um slider de dois pontos na `T-02`, sem mudar a API.
- Minimo maior que maximo: a tela nao busca e avisa; a lista fica na ultima resposta valida. A API, se receber a faixa invertida, devolve pagina vazia. Risco se estiver errada: a tela passaria a buscar e mostrar zero.
- Trocar mes ou ano zera minimo e maximo. A idade nao zera, porque ela nao depende da escala do mes. Risco se estiver errada: limpar tambem o select de idade no mesmo ponto em que o mes ja zera o valor.
- Valor no mes nao acompanha minimo nem maximo. Acompanha mes, ano, dia e a idade. Total, conversao, contagem e tabela acompanham a faixa. Risco se estiver errada: passar `maxAmount` para `summarizeWindow`, no mesmo lugar em que `minAmount` hoje fica de fora.

## Perguntas de erro e borda ainda abertas

- Nenhuma. A janela de N dias e rolante, de `N * 24 horas` a partir do instante do servidor, porque `D-06` reserva wall-clock para a data do evento. A comparacao anual recua essa mesma janela um ano. Alternativa descartada: dia de calendario em `America/Sao_Paulo`, que misturaria fuso num campo que o detalhe trata como instante.

## Itens bloqueantes

- nenhum

## O que pode seguir mesmo com lacunas

- `T-01` e `T-02` seguem com as premissas acima
- a divisao repo-local pode esperar o review; as tasks ja separam backend e frontend
