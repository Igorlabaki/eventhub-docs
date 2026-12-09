# Requisitos

## Problema

A tela Serviços mostra três filtros que não serão usados e dois indicadores de tipo de cobrança. O catálogo não diz qual serviço entra mais, nem menos, nos eventos fechados do espaço.

## Objetivos

Deixar a busca por nome e trocar os cards de preço fixo e por hora pelo serviço mais contratado e pelo menos contratado.

## Fora de escopo

Cadastro, edição, exclusão, preço, foto, descrição e o card do serviço. Cálculo do orçamento, cortesia e relatórios. Schema, índice e migration. Fechar a listagem pública ou criar permissão nova.

## Cenários principais

Quem abre Serviços vê a busca, o total cadastrado e os dois serviços extremos do espaço. Digitar na busca muda a grade e preserva os três cards. Quem olha a listagem sem permissão de ver os serviços do espaço continua recebendo o catálogo, sem a contagem.

## Critérios de aceite

- `R-01` — O container tem a busca e **Novo Serviço**. Não há Tipo de cobrança, Foto, Nome A a Z nem o divisor desses selects.
- `R-02` — A busca ignora caixa, acentos e espaços nas pontas. A grade fica em ordem A–Z. **Limpar filtros** só apaga o texto. Um snapshot antigo com cobrança, foto ou ordem Z–A não reativa esses controles.
- `R-03` — Os três cards são Serviços cadastrados, Mais contratado e Menos contratado. Eles usam o catálogo inteiro do espaço, não o texto da busca.
- `R-04` — Contratado é o número de propostas aprovadas distintas do espaço que incluem o serviço. Hora, pessoa, cortesia e valor não entram. Contagem zero concorre ao menos contratado. Empate desempata pelo nome A–Z. Se a maior contagem é zero, os dois cards mostram **Nenhum**. Se só um serviço tem contagem acima de zero, o nome aparece nos dois.
- `R-05` — `GET /service/list` sem `VIEW_VENUE_SERVICES` nesse espaço responde 200 e omite `contractedCount`. Com essa permissão, cada serviço do espaço traz o número, e zero quando não houve proposta aprovada. Outro espaço e token inválido também omitem o campo, sem transformar a listagem em 401 ou 403.
- `R-06` — Se algum serviço da resposta não traz `contractedCount`, os dois cards mostram **—**. Isso não é **Nenhum** nem zero.
- `R-07` — O card de total continua numérico. Os outros mostram o nome em até duas linhas e, quando há nome, o texto `1 contrato` ou `N contratos`. Catálogo vazio: total 0 e **Nenhum** nos dois.
- `R-08` — Card, menu, formulário, permissão da página e preço formatado da modernização permanecem. Quem não edita continua sem **Novo Serviço**.

## Requisitos implícitos esperados

- auth, autorização ou ownership: a contagem segue o espaço do serviço e o da proposta. A permissão de tela é `VIEW_VENUE_SERVICES`. `ServiceAuthorizer.assert` exige `EDIT_VENUE_SERVICES` e não serve para esta leitura.
- erros e mensagens esperadas: falha da listagem continua no alerta com **Tentar de novo**. Ausência do campo não é erro de catálogo.
- observabilidade mínima: nenhum sinal novo. O erro já exibido na tela é a prova operacional.
- concorrência, idempotência ou retry: leitura da listagem já existente. Troca de espaço continua descartando resposta atrasada.
- rollout, fallback ou degradacao: publicar a API antes do painel. Painel antigo ignora o campo. Painel novo sem o campo mostra **—**.

## Casos de erro e borda obrigatórios

- caso: proposta aprovada de outro espaço, ou não aprovada, inclui o serviço
  impacto: a contagem sobe sem ser evento fechado daquele espaço
  cobertura esperada: unitário do backend
- caso: a mesma proposta tem duas linhas do mesmo serviço
  impacto: uma proposta contaria duas vezes
  cobertura esperada: unitário do backend, propostas distintas
- caso: todo o catálogo está em zero, ou há um único contratado, ou vários empatam no topo e na base
  impacto: o card nomeia o serviço errado ou escolhe um nome arbitrário quando ninguém foi contratado
  cobertura esperada: unitário do frontend
- caso: nome longo no card
  impacto: o card estoura a grade
  cobertura esperada: unitário do markup e conferência visual
- caso: chamada anônima ou de quem não vê os serviços daquele espaço
  impacto: o volume comercial vaza na listagem pública
  cobertura esperada: unitário do backend, resposta sem o campo

## Impacto esperado

A tela deixa de filtrar por cobrança, foto e ordem. Os indicadores passam a depender das propostas aprovadas. A listagem pública permanece no formato atual.

## Áreas impactadas

`GET /service/list` em `art56_server_v3`. Catálogo em `eventhub-vista-dashboard` (`ServiceList`, `service-catalog`, tipo `Service`, store). `project/api-endpoints.md`. A spec `2026-12-05-modernizacao-servicos` deixa de valer em `R-01` a `R-03`.

## Restrições e cuidados

Sem coluna nova. Sem índice novo. Sem reutilizar `GET /venue/reports/service-adherence`: aquela leitura exige `VIEW_VENUE_ANALYSIS`, filtra o ano e responde outra pergunta. `approved` muda com o `DateEvent` de evento, produção ou permuta, conforme `topics/pricing-and-proposal-calculation.md`.

## Dependências

A tela da modernização já está no frontend. `Proposal.approved` e `ProposalService` já existem. O painel chama a listagem pelo axios, que envia o token quando há sessão.

## Mapeamento leve requisito -> task -> prova

- `R-04` e `R-05` → `T-01` → unitário
- `R-01`, `R-02`, `R-03`, `R-06`, `R-07` e `R-08` → `T-02` → unitário e navegador

## Perguntas em aberto

Nenhuma bloqueante. Premissas e o risco de cada uma estão em `02-clarify.md`.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
