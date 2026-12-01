# Clarify — Revisão e aplicação no modal

## Perguntas criticas

Confirmar no piloto se o orçamento por diária deve oferecer importação para pedidos com uma única data e como o operador deseja visualizar a pendência de check-out.

## Respostas confirmadas

O pedido original é analisar e documentar o preenchimento do orçamento a partir de um print. O mecanismo em estudo é Tesseract.js com regras locais e revisão humana.

## Requisitos implicitos confirmados

O formulário do painel tem validação própria e duas modalidades. A fase precisa respeitar esses pontos de integração.

## Premissas assumidas

Aplicação após confirmação, preservando a edição manual. O ano será escolhido pelo operador.

## Perguntas de erro e borda ainda abertas

Sobrescrever preenchimento manual, aplicar horário inválido ou confundir categoria do evento com modalidade/tipo.

## Itens bloqueantes

A execução depende da revisão da spec e das interfaces da fase anterior quando aplicável.

## O que pode seguir mesmo com lacunas

Construir revisão e encaixar no modal com dados sintéticos.
