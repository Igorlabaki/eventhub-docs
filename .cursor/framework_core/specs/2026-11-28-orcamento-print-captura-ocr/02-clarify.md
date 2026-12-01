# Clarify — Captura do print e OCR local

## Perguntas criticas

Confirmar suporte de colagem nos navegadores usados pela equipe e ajustar os limites medidos no piloto.

## Respostas confirmadas

O pedido original é analisar e documentar o preenchimento do orçamento a partir de um print. O mecanismo em estudo é Tesseract.js com regras locais e revisão humana.

## Requisitos implicitos confirmados

O formulário do painel tem validação própria e duas modalidades. A fase precisa respeitar esses pontos de integração.

## Premissas assumidas

PNG e JPEG cobrem o primeiro recorte. Os limites são provisórios.

## Perguntas de erro e borda ainda abertas

Peso dos assets no primeiro uso e qualidade do OCR em imagens pequenas. Limites e desempenho serão medidos na fase 4.

## Itens bloqueantes

A execução depende da revisão da spec e das interfaces da fase anterior quando aplicável.

## O que pode seguir mesmo com lacunas

Preparar OCR local com dados sintéticos.
