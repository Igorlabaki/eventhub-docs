# Spec — Coluna de criacao e faixa de valor na lista de orcamentos

## Problema

Na lista de orcamentos, mes, ano e dia filtram a data do evento. Um evento de novembro aparece mesmo que o orcamento tenha sido criado ha meses. O valor e um arraste que so define o piso, a partir do preco minimo do espaco, e nao deixa fixar um teto.

## Objetivos

- mostrar quando o orcamento foi criado e ordenar por essa data
- dentro do mes do evento, ficar so com os criados ha no maximo 7, 15, 30 ou 60 dias
- definir um minimo de valor, um maximo, ou os dois, sem o arraste

## Fora de escopo

- lista de eventos: ela continua com o arraste de um piso e sem a coluna
- seletor livre de "criado nesta data"
- campo novo, indice novo ou migration
- recolocar o arraste de um ponto como forma do filtro de valor
- mudar o significado de Valor no mes (segue so o que virou evento)

## User stories ou cenarios principais

- Com novembro de 2026 e "ultimos 7 dias", a tabela mostra orcamento cujo evento e em novembro e que foi criado na ultima semana. Um de novembro criado ha tres meses sai.
- A pessoa ordena por "Criado em" e le a data em `dd/mm/aaaa`.
- Ela informa so um maximo, so um minimo, ou os dois. Vazio naquele lado nao corta.
- Os cards de total, valor e conversao acompanham a idade. Total e conversao acompanham a faixa de valor. Valor no mes nao acompanha a faixa.

## Criterios de aceite

- `R-01`: cada item de `GET /proposal/list` traz `createdAt`
- `R-02`: so a tabela de orcamentos ganha a coluna "Criado em", ao lado de "Data do Evento", em `dd/mm/aaaa` pela data local (`toLocaleDateString("pt-BR")`); data ausente ou invalida mostra `-`; a coluna nao usa wall-clock
- `R-03`: clicar em "Criado em" ordena com `sortBy=createdAt`; a primeira vez usa `asc` e o clique seguinte alterna; a ordenacao padrao da tela continua `startDate` `asc`
- `R-04`: o filtro "Criado ha" oferece Todos, Ultimos 7 dias, Ultimos 15 dias, Ultimos 30 dias e Ultimos 60 dias; Todos omite o parametro; os outros enviam `createdWithinDays` e exigem `createdAt` maior ou igual a agora menos N dias de 24 horas, na lista inteira e nos KPIs; outro valor responde 400
- `R-05`: a idade se soma a mes, ano e dia do evento e nao substitui o filtro de `startDate`
- `R-06`: `total`, `conversionRate`, `monthAmount`, `daily` e a contagem "N orcamentos" usam o mesmo corte de idade da tabela; a comparacao anual usa a mesma janela de N dias recuada um ano
- `R-07`: o arraste sai da lista de orcamentos; entram os campos Minimo e Maximo, opcionais; vazio omite o parametro; `minAmount` exige `totalAmount` maior ou igual e `maxAmount` exige menor ou igual, na lista inteira
- `R-08`: nenhum dos dois campos fica preso ao preco minimo do espaco nem ao maior valor do mes
- `R-09`: com os dois preenchidos e minimo maior que maximo, a tela nao dispara a busca e avisa; se a API receber os dois assim, devolve pagina vazia, no mesmo caminho de dia invalido
- `R-10`: trocar mes ou ano zera minimo e maximo e volta para a pagina 1; o filtro de idade permanece
- `R-11`: `total`, `conversionRate`, `daily.count`, `daily.conversionRate`, `pagination.total` e a tabela seguem minimo e maximo; `monthAmount`, `daily.amount`, `amountMax` e `change.monthAmount` nao seguem
- `R-12`: a lista de eventos nao envia `maxAmount` nem `createdWithinDays`, nao ganha a coluna, e o `GET` sem JWT continua 401

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: a rota segue autenticada; sem permissao nova
- erros e mensagens esperadas: `createdWithinDays` fora de 7, 15, 30 e 60, ou `maxAmount` negativo ou nao numerico, responde 400; vazio e ignorado, como `minAmount`
- observabilidade minima: sem sinal novo; a prova e o teste da listagem e a propria tela
- concorrencia, idempotencia ou retry: leitura paginada; sem mutacao
- rollout, fallback ou degradacao: publicar a API antes da tela; a tela antiga ignora `createdAt` e nao envia os parametros novos

## Casos de erro e borda obrigatorios

- caso: novembro e "ultimos 7 dias", com orcamento de novembro criado ha tres meses
  impacto: a linha sai da tabela, da contagem e dos tres cards
  cobertura esperada: `T-01` e `T-02`
- caso: `createdWithinDays` ausente
  impacto: nenhuma clausula em `createdAt`
  cobertura esperada: `T-01`
- caso: so minimo, so maximo, ou os dois vazios
  impacto: so o lado preenchido corta; os dois vazios devolvem o periodo
  cobertura esperada: `T-01` e `T-02`
- caso: minimo maior que maximo
  impacto: a tela nao busca; a API, se chamada, devolve lista vazia
  cobertura esperada: `T-01` e `T-02`
- caso: troca de mes com idade em 7 dias e um maximo preenchido
  impacto: o maximo some e a idade fica
  cobertura esperada: `T-02`
- caso: lista de eventos no mesmo endpoint
  impacto: o arraste de piso continua; `amountMax` continua na resposta para esse arraste
  cobertura esperada: `T-01` e `T-02`

## Impacto esperado

O contrato de `GET /proposal/list` ganha `createdAt` na linha, `createdWithinDays` e `maxAmount`. A pagina de orcamentos troca o arraste por dois campos e mostra a idade do orcamento. Valor no mes continua a soma do que virou evento.

## Areas impactadas

- `art56_server_v3`: schema da query, use case e repositorio da listagem
- `eventhub-vista-dashboard`: `VenueBudgets.tsx`, `ProposalTable.tsx` e o cliente `listProposals`
- docs: `docs/referencias/API_CONTRACTS.md#GET /proposal/list` e `.cursor/framework_core/project/api-endpoints.md#Proposta e operacao do evento`

## Restricoes e cuidados

- `startDate` continua wall-clock (`D-06`); `createdAt` e instante real
- `totalAmount` continua Float (`D-07`); a faixa compara o numero como o `minAmount` de hoje
- sem DDL (`D-09`); o indice `(venueId, startDate)` ja limita o mes
- a lista de eventos nao entra no recorte fechado

## Dependencias

- `specs/2026-11-05-lista-painel-orcamentos/`
- `specs/2026-11-05-filtros-status-valor-orcamentos/` para o piso atual, o Valor no mes so de aprovado e o `amountMax`
- `T-02` depende de `T-01`

## Mapeamento leve requisito -> task -> prova

- `R-01` -> `T-01` -> `unitario`
- `R-02` -> `T-02` -> `unitario`
- `R-03` -> `T-02` -> `unitario`
- `R-04` -> `T-01` -> `unitario`
- `R-05` -> `T-01` -> `unitario`
- `R-06` -> `T-01` -> `unitario`
- `R-07` -> `T-01` -> `unitario`
- `R-08` -> `T-02` -> `e2e`
- `R-09` -> `T-01` -> `unitario`
- `R-10` -> `T-02` -> `e2e`
- `R-11` -> `T-01` -> `unitario`
- `R-12` -> `T-01` -> `unitario`

## Base documental

- `task-requests/coluna-criacao-e-faixa-valor-orcamentos-request.md`
- `project/project-decisions.md#D-06`, `#D-07`, `#D-09`
- `project/api-endpoints.md#Proposta e operacao do evento`
- `docs/referencias/API_CONTRACTS.md#GET /proposal/list`
- `art56_server_v3/prisma/schema.prisma` modelo `Proposal`, indice `@@index([venueId, startDate])`
- `framework-libs/database/index.md#Query lenta, indice ou performance` — lido o indice; sem indice novo
- `framework-libs/design/index.md#Formularios e fluxos de entrada` e `#Tabelas, listas e dashboards`
- `framework-libs/patterns/rules/06_senior_engineering_concepts.md` — paginacao ja existe; sem gatilho novo

## Perguntas em aberto

Nenhuma bloqueia. As premissas e o risco de cada uma estao em `02-clarify.md#Premissas assumidas`. A execucao segue essas premissas.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
