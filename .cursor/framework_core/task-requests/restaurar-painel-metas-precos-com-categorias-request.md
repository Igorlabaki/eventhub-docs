# Solicitacao da Tarefa

## Nome sugerido da tarefa

Restaurar o painel de Metas e Precos e manter as categorias

## Resumo da solicitacao

Metas e Precos volta a abrir no painel violeta da `main`. Uma faixa em cima escolhe ou cria a categoria de locacao. Preco, adicionais, descontos e minimos valem para a categoria escolhida. As metas do espaco continuam uma vez so.

## Context Pack

- frente principal: frontend
- superficie sensivel: nao
- risco principal: a tela de categorias substituir de novo o painel, ou preco, adicional, desconto e minimo gravarem no espaco em vez da categoria escolhida
- repos tocados: `frontend` (`eventhub-vista-dashboard/`). Backend so se o editor do painel ainda gravar no preco do espaco e precisar usar a API de categoria que ja existe
- fora de escopo operacional: fases financeiras; commit e push para a `main`; schema novo; mudanca do calculo do orcamento; redesenho das metas do espaco
- prova minima desta execucao: em `/venue/:id/goals`, a tela abre no painel (resumo, modelo de preco, metas ao lado de adicionais, minimos e descontos). A faixa troca a categoria e os blocos de preco, adicional, desconto e minimo acompanham a escolhida. As metas nao mudam ao trocar a categoria
- criterio de escalada: promover para a spec ja existente se a faixa exigir contrato novo, migration ou mais de uma tela
- nivel de autonomia: `L2`
- camadas transversais: `design`. Sem `security`, `database`, `observability` e `patterns`

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
  - `.cursor/framework_core/specs/2026-12-06-categorias-de-locacao-em-metas-e-precos/00-overview.md`
  - `.cursor/framework_core/specs/2026-11-05-painel-metas-precos/00-overview.md`
- caminhos candidatos: `VenueGoals`; `GoalsPanelSummary`; `GoalsPanelSections`; `RentalCategoriesPanel`; `goal-header`
- palavras-chave ou simbolos de busca: `viewMode`, `PREÇOS POR CATEGORIA`, `usesCurrentPricing`, `rentalCatalogKey`, `GoalsPanelSections`
- testes provaveis: o painel abre primeiro; a faixa lista e cria categoria; trocar a categoria troca preco, adicional, desconto e minimo; a meta do espaco permanece
- nao ler por padrao: `security`, financeiro, `topics/` inteiros, `03-design.md` da spec de categorias

## Contexto informado na entrada

Pedido no chat de 2026-12-07. O desenho novo de Metas e Precos nao agradou. O pedido e o painel anterior, com a ferramenta de varias categorias de preco. A capacidade de categorias ja esta na spec `2026-12-06-categorias-de-locacao-em-metas-e-precos`, com schema na `main` pelo deploy request #62.

## Problema atual

A pagina abre em **Precos por categoria**, com lista lateral e regras em texto. O painel violeta (resumo, modelo de precificacao, metas, adicionais, minimos e descontos) ficou atras de **Abrir preco atual**.

## Objetivo da mudanca

Em `/venue/:id/goals`, a pessoa ve o painel anterior e escolhe a categoria na faixa de cima; preco, adicionais, descontos e minimos dessa categoria aparecem nos mesmos blocos.

## Escopo inicial percebido

Uma frente de interface no frontend. A API e o schema de categoria ja existem. A composicao da pagina muda; o modelo de categoria nao.

## Itens incluidos neste request

- abrir Metas e Precos no painel violeta
- faixa para escolher a categoria e criar outra
- preco, adicionais, descontos e minimos da categoria escolhida nesses blocos
- metas do espaco unicas, fora da categoria
- manter criar categoria a partir do preco atual quando ainda nao houver vinculo
- manter o controle de mostrar categorias no formulario publico

## Requisitos implicitos ja visiveis

- quem nao tem `EDIT_VENUE_PRICES` continua so vendo
- lista vazia de categoria mostra o vazio do painel e o caminho para criar a primeira
- carregar nao pode parecer dado vazio
- o painel de categorias atual deixa de ser a entrada da pagina

## Casos de erro e borda ja percebidos

- nenhuma categoria cadastrada
- categoria que usa o preco atual do espaco
- falha ao carregar o catalogo
- troca de categoria no meio de uma edicao aberta
- espaco sem meta, adicional, desconto ou piso

## Dependencias

- spec [Categorias de locacao em Metas e Precos](../specs/2026-12-06-categorias-de-locacao-em-metas-e-precos/00-overview.md), schema ja na `main` (deploy request #62)
- painel visual ja entregue em [Painel de metas e precos igual a referencia](../specs/2026-11-05-painel-metas-precos/00-overview.md)

## Restricoes e cuidados

- nao abrir migration nem deploy request
- nao misturar com as fases financeiras
- nao commitar nem enviar para a `main` neste request
- dinheiro e preco continuam nas regras de precificacao; esta entrega nao recalcula orcamento

## Perguntas em aberto

- O bloco de preco por dia da semana fica onde estava no painel, sem virar regra da categoria. Premissa: sim, permanece no lugar de antes e fora da categoria.
- Sem categoria, o painel mostra o preco atual do espaco e o botao de criar a primeira categoria com esse preco. Premissa: sim.

## Prioridade sugerida

Alta. E o ajuste pedido antes de separar o restante e enviar para a `main`.

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: a capacidade de categorias ja tem spec. Este request so troca a entrada visual da mesma tela. Se a execucao pedir contrato ou schema novo, entra na spec `2026-12-06-categorias-de-locacao-em-metas-e-precos`, sem spec nova.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `restaurar-painel-metas-precos-com-categorias-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:run`
- derivacao repo-local: `opcional`
