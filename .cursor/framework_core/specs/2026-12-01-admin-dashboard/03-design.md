# Design

## Autorização global

Reusar a autenticação JWT existente e verificar autorização global antes da consulta, pelo ID autenticado. Usar a mesma verificação para disponibilizar a capacidade de navegação à interface. A API é a autoridade e deve negar acesso também após revogação, independentemente do estado da interface. A fonte persistida e os procedimentos de concessão e revogação estão no [ADR 0002](../../project/adrs/0002-acesso-global-admin-dashboard.md).

## Contrato de consulta

Contrato local em Express, com o router validando a entrada e delegando as consultas ao repositório Prisma. A capacidade de navegação é consultada em `GET /admin/access`.

| Operação | Resposta 200 |
|---|---|
| `GET /admin/venues` | `{ total, items: [{ id, name, organizationName, createdAt }], page, pageSize, hasNextPage }` |
| `POST /admin/users/search` | `{ total, items: [{ id, username, email, createdAt }], page, pageSize, hasNextPage }` |

As consultas aceitam `q`, `page` de 1 a 1.000.000 e `pageSize` de 1 a 100, com padrão 25. Os parâmetros de espaços vão na query string e os de usuários no corpo JSON para manter e-mails fora da URL. Validar parâmetros com Zod e retornar 400 em caso inválido após autorizar. Aplicar busca parcial sem distinção de caixa no banco, verificando a collation efetiva. Busca vazia equivale à listagem geral. Ordenar por nome e desempatar por ID. Calcular `hasNextPage` pelo resultado filtrado, por exemplo consultando um item adicional. `total` é sempre a contagem global da entidade. Erros inesperados retornam mensagem genérica. As respostas devem usar `Cache-Control: no-store`.

A lista de espaços usa `Venue.createdAt` e a relação `Venue.organizationId` → `Organization`. A lista de usuários parte de `User`, sem joins de permissões, e retorna `createdAt: null` enquanto não houver fonte comprovada. Selecionar só as projeções da tabela. Serializar datas disponíveis como ISO 8601 em UTC.

## Interface

Proposta de rota interna `/admin`, com dois cards, duas buscas e listas paginadas independentes. Reusar componentes do painel, cliente HTTP autenticado e TanStack React Query. Incluir busca e página na chave de consulta, voltar à primeira página ao alterar a busca e descartar respostas antigas da visão ativa. Exibir estados conforme R-06, com rótulos acessíveis e navegação por teclado. Evitar persistir as respostas no navegador e invalidar as consultas administrativas ao trocar de conta ou perder acesso.

## Validação e entrega

- Arquitetura: sim. Nova fronteira de acesso global dentro da API atual. A decisão de representação entra no core antes da implementação.
- Dados: sim. Consultas sobre registros existentes. Qualquer schema aditivo segue o fluxo PlanetScale documentado.
- Interface: sim. Usar hierarquia e componentes existentes, com verificação móvel e por teclado.
- Produção: sim. Acompanhar latência, taxa de erro e recusas por rota. Excluir e-mails, termos de busca e payloads de logs, inclusive em camadas que registrem URLs.
- Superfície sensível: sim. Provar autorização no backend, projeção mínima e revogação.
- Conceitos transversais: sim para isolamento de cache e respostas concorrentes. Leituras podem ser repetidas sem efeito colateral.

Antes da liberação, verificar com uma conta global e outra com acesso apenas local. Em caso de rollback, desabilitar a navegação e as rotas administrativas, preservando os cadastros. Validar contrato e autorização por HTTP, e os estados da tela no frontend.
