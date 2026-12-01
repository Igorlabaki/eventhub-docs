# 02 — Usuários cadastrados

## Objetivo

Consultar quantas contas estão cadastradas na plataforma e localizar uma conta pelo nome de usuário ou pelo e-mail.

## Comportamento da tela e da busca

O card mostra o total global de contas únicas. A lista apresenta nome de usuário, e-mail e data de cadastro quando disponível. A busca aceita trecho do nome de usuário ou do e-mail, ignora diferenças entre maiúsculas e minúsculas e mantém o total do card. Limpar a busca restaura a listagem geral.

## Origem dos dados e regra de contagem

Conte um registro por `User.id`, incluindo contas sem vínculo com organização ou espaço. Use `User.username` como nome de usuário e `User.email` como e-mail. `UserOrganization` e `UserVenuePermission` representam vínculos e permissões. Vários vínculos da mesma conta resultam em uma única linha e uma única unidade no total. [Modelo de domínio](../../referencias/DOMAIN_MODEL.md)

O modelo `User` no schema Prisma atual não tem `createdAt`. Exiba “Indisponível” para registros sem data comprovada. A data de um vínculo ou de uma sessão representa outro acontecimento e não deve preencher essa coluna.

## Permissão de acesso

A consulta exige a autorização global no backend, conforme a [regra de acesso do dashboard](../README.md#acesso). A resposta deve selecionar apenas os campos da lista e, se necessário para identificar a linha, o ID da conta.

## Estados da tela

- **Carregamento.** Sinalizar as áreas em carregamento até receber os dados.
- **Base vazia.** Mostrar total zero e “Nenhum usuário cadastrado”.
- **Busca sem resultados.** Mostrar “Nenhum usuário encontrado” e manter o total global.
- **Erro.** Informar a falha e permitir nova tentativa. Reservar o valor zero para uma resposta bem-sucedida.

## Critérios de aceitação

- [ ] Dadas uma conta com acesso a vários espaços e outra sem vínculos, o card exibe duas contas e a lista inclui uma linha para cada conta.
- [ ] Buscar por trecho do nome de usuário ou do e-mail filtra a lista e mantém o total global.
- [ ] A data aparece quando houver uma fonte comprovada. Sem essa fonte, a linha apresenta “Indisponível”.
- [ ] Uma base vazia, uma busca sem correspondência e uma falha de consulta produzem os estados descritos acima.
- [ ] Uma requisição sem autenticação recebe 401. Uma conta autenticada sem autorização global recebe 403, sem totais ou registros.

## Decisões em aberto

- Definir como registrar a data dos novos cadastros e verificar se existe fonte confiável para recuperar datas das contas anteriores.
- Confirmar o fuso usado para exibir as datas disponíveis.
