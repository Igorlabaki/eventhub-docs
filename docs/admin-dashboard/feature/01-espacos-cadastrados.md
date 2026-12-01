# 01 — Espaços cadastrados

## Objetivo

Consultar quantos espaços estão cadastrados na plataforma e localizar um espaço pelo nome ou pela organização.

## Comportamento da tela e da busca

O card mostra o total global. A lista apresenta nome do espaço, nome da organização e data de cadastro. A busca aceita trecho do nome do espaço ou da organização, ignora diferenças entre maiúsculas e minúsculas e mantém o total do card. Limpar a busca restaura a listagem geral.

## Origem dos dados e regra de contagem

Conte um registro por `Venue.id` na base de cadastros. Use `Venue.name` e `Venue.createdAt` para a lista e resolva `Organization.name` por `Venue.organizationId`. Uma organização com três espaços contribui com três registros no total. [Modelo de domínio](../../referencias/DOMAIN_MODEL.md)

## Permissão de acesso

A consulta exige a autorização global no backend, conforme a [regra de acesso do dashboard](../README.md#acesso).

## Estados da tela

- **Carregamento.** Sinalizar as áreas em carregamento até receber os dados.
- **Base vazia.** Mostrar total zero e “Nenhum espaço cadastrado”.
- **Busca sem resultados.** Mostrar “Nenhum espaço encontrado” e manter o total global.
- **Erro.** Informar a falha e permitir nova tentativa. Reservar o valor zero para uma resposta bem-sucedida.

## Critérios de aceitação

- [ ] Dadas duas organizações, uma com dois espaços e outra com um, o card exibe três e a lista apresenta os três com organização e data de cadastro.
- [ ] Buscar por parte do nome de uma organização retorna seus espaços e mantém o total global. Limpar a busca restaura a lista.
- [ ] Uma base vazia, uma busca sem correspondência e uma falha de consulta produzem os estados descritos acima.
- [ ] Uma requisição sem autenticação recebe 401. Uma conta autenticada com acesso local e sem autorização global recebe 403, sem totais ou registros.

## Decisões em aberto

- Confirmar o fuso usado para exibir a data de cadastro. A origem da data é `Venue.createdAt`.
