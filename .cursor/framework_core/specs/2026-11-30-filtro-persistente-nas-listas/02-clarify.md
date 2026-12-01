# Clarify — Segurar o filtro ao voltar para a lista

## Perguntas criticas

- Onde guardar o filtro sem abrir uma terceira abordagem de estado?
- O filtro precisa sobreviver a um reload?
- Aba que troca a lista entra no filtro?

## Respostas confirmadas

- O filtro fica num store Zustand `create` puro, sem `persist`. A regra de React trata estado de navegacao ou de experiencia que nao pertence ao backend como caso de store (`framework-libs/react/rules/03_data_fetching_and_server_state.md#Quando uma store ainda faz sentido`). As duas abordagens do projeto continuam sendo Zustand e React Query (`project/frontend-map.md#Estado e dados`).
- `sessionStorage` fica de fora. Seria um terceiro canal e gravaria nome e WhatsApp no browser. A URL fica de fora porque o menu aponta para o caminho limpo e a query ja carrega `id`, `action` e `aba`.
- Reload zera o filtro. Os stores atuais nao persistem; esta feature segue o mesmo limite.
- A correcao e de todas as listas com filtro, nao so de orcamentos. Formulario, visao geral e cards de relatorio ficam de fora, como no request.

## Requisitos implicitos confirmados

- A chave leva o `pathname`, entao o filtro de um espaco ou de uma organizacao nao aparece em outro.
- Cada lista no mesmo caminho tem `listId` proprio.
- Texto de busca continua com o atraso que a tela ja usa antes de chamar a API.
- Trocar o mes em orcamentos zera a faixa de valor, como hoje.

## Premissas assumidas

- Aba que escolhe a lista filtrada entra no snapshot (contatos; contratos da organizacao). Se a premissa estiver errada, a pessoa volta na primeira aba com a busca da outra aba ainda guardada, mas invisivel. Risco baixo: o campo continua la ao reabrir a aba.
- Aba `?aba=` de configuracoes do espaco nao entra. Nao e filtro de lista.
- `EventFilterList`, `SearchFilterListByQueries` e `data-table` entram mesmo que algum nao tenha caller hoje. O comportamento fica no componente. Se a premissa estiver errada, o trabalho e um gancho sem tela, sem efeito no usuario.
- Defaults de mes e ano sao "agora" so na primeira visita da aba. Uma visita longa que cruza a meia-noite mantem o mes restaurado. Risco baixo.

## Perguntas de erro e borda ainda abertas

- Nenhuma. Os casos de duas listas, pagina zerada na reidratacao, troca de mes e reload estao fechados em `01-spec.md#Casos de erro e borda obrigatorios`.

## Itens bloqueantes

- Nenhum.

## O que pode seguir mesmo com lacunas

- `T-01` pode comecar. A decisao de estado esta fechada nesta spec, sem excecao em `project-decisions.md`.
