# Dashboard de Administrador Geral do EventHub

O dashboard dá à equipe interna uma visão da base cadastrada no EventHub. O MVP é uma tela de consulta com dois cards de total e duas listas pesquisáveis.

| Card | Dados da lista |
|---|---|
| Espaços cadastrados | Nome do espaço, organização e data de cadastro |
| Usuários cadastrados | Nome de usuário, e-mail e data de cadastro |

Os cards mostram os totais da plataforma. A busca filtra a lista correspondente e mantém o total do card. Cada conta de usuário é contada uma vez, mesmo quando vinculada a vários espaços.

O MVP cobre apenas a consulta de cadastros. Estatísticas de uso dos espaços ficam fora do escopo. Clientes, planos e assinaturas são possibilidades para quando a plataforma começar a ser comercializada.

## Acesso

O acesso é exclusivo do admin geral da plataforma. O backend deve verificar a autorização global antes de retornar qualquer total ou lista. As permissões atuais de organização e espaço têm escopo local e não concedem acesso ao dashboard. A interface também deve restringir a navegação. [Modelo de autorização](../referencias/AUTHORIZATION_MODEL.md)

## Decisão em aberto

Definir onde será registrada a autorização global, como será concedida à primeira conta administrativa e como será revogada. As regras de acesso desta proposta dependem dessa definição.

## Features

Consulte o [índice e o modelo para novas features](feature/README.md).
