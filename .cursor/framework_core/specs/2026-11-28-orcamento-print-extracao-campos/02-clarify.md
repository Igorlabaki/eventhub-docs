# Clarify — Extração e validação das sugestões

## Perguntas criticas

Confirmar quais variações de texto e layout aparecem nos pedidos reais. Nome e e-mail foram deixados para preenchimento manual neste recorte.

## Respostas confirmadas

O pedido original é analisar e documentar o preenchimento do orçamento a partir de um print. O mecanismo em estudo é Tesseract.js com regras locais e revisão humana.

## Requisitos implicitos confirmados

O formulário do painel tem validação própria e duas modalidades. A fase precisa respeitar esses pontos de integração.

## Premissas assumidas

Candidatos inequívocos são suficientes para o MVP. Ausência e ambiguidade viram pendência.

## Perguntas de erro e borda ainda abertas

Mensagens misturadas, múltiplos pedidos e datas alternativas aumentam a chance de falso positivo.

## Itens bloqueantes

A execução depende da revisão da spec e das interfaces da fase anterior quando aplicável.

## O que pode seguir mesmo com lacunas

Extrair datas, horários e quantidade com dados sintéticos.
