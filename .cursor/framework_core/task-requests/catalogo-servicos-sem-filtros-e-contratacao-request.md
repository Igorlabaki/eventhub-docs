# Solicitacao da Tarefa

## Nome sugerido da tarefa

Tirar os filtros do catalogo e mostrar o servico mais e menos contratado

## Resumo da solicitacao

Na tela Servicos, a busca por nome fica e os tres filtros de baixo saem. Os cards de preco fixo e por hora passam a mostrar o servico mais contratado e o menos contratado do espaco.

## Context Pack

- frente principal: catalogo de servicos do painel, com a contagem vinda das propostas aprovadas
- superficie sensivel: nao
- risco principal: contar orcamento ainda aberto, ou de outro espaco, como contratacao
- repos tocados: `frontend` (`eventhub-vista-dashboard/`) e `backend` (`art56_server_v3/`)
- fora de escopo operacional: cadastro, edicao, exclusao, preco, foto e descricao do servico; calculo do orcamento; relatorios; schema e migration
- prova minima desta execucao: em Servicos, o container tem a busca e Novo Servico e nao tem Tipo de cobranca, Foto nem Nome A a Z; os cards mostram o total cadastrado e os nomes do mais e do menos contratado; um servico que so aparece em orcamento nao aprovado nao entra na contagem
- criterio de escalada: ja e `spec`; nao executar como task isolada
- nivel de autonomia: `L2`
- camadas transversais: `design`, `database`, `patterns`; `security` e `observability` nao entram

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/specs/2026-12-05-modernizacao-servicos/01-spec.md#Critérios de aceite`
- libs obrigatorias: `react`, `design`, `node`, `database`, `patterns`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/frontend-map.md#Venue`
  - `.cursor/framework_core/project/backend-map.md#Dominios de use case`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `VenueServices`, `ServiceList`, `summarizeCatalog`, listagem de `service`, `ProposalService`, `approved`
- palavras-chave ou simbolos de busca: `Tipo de cobrança`, `Preço fixo`, `Por hora`, `summarizeCatalog`, `approved`
- testes provaveis: busca sem os tres selects; contagem so de proposta aprovada; empate e catalogo sem contratacao
- nao ler por padrao: `security`, `topics/`, specs de preco, cortesia e relatorios

## Contexto informado na entrada

Pedido em chat, com print da tela Servicos. Abaixo de "Buscar serviço..." ha Tipo de cobranca, Foto e Nome A a Z. O usuario nao vai usar esses filtros. No lugar dos cards Preco fixo e Por hora, quer o servico mais contratado e o menos contratado.

A tela acabou de ser modernizada. A spec `specs/2026-12-05-modernizacao-servicos/` pede esses tres filtros e os cards de preco fixo e por hora (`R-01` a `R-03`). `T-01` e `T-02` ja estao no frontend e a spec esta em homologacao. Este pedido substitui so esses pontos.

No codigo visto no chat, o catalogo nao traz quantas vezes o servico foi contratado. A listagem devolve o cadastro. Contratacao aparece em `ProposalService`, e proposta fechada no restante do produto usa `Proposal.approved`.

## Problema atual

O container mostra tres filtros que nao serao usados. Os dois cards ao lado do total contam tipo de cobranca do cadastro, nao o uso do servico em evento fechado.

## Objetivo da mudanca

A tela Servicos fica so com a busca, e os indicadores do espaco passam a ser o total cadastrado, o servico mais contratado e o servico menos contratado.

## Escopo inicial percebido

Um ajuste de interface no catalogo e uma leitura nova: quantas propostas aprovadas do espaco incluem cada servico. A execucao toca frontend e backend e pode ser dividida depois com `tasking/task-request-repo-split-prompt.md`.

## Itens incluidos neste request

- remover Tipo de cobranca, Foto e ordenacao por nome
- manter a busca por nome e o botao Novo Servico
- trocar os cards Preco fixo e Por hora por mais contratado e menos contratado
- manter o card de servicos cadastrados

## Requisitos implicitos ja visiveis

- a busca continua no catalogo do espaco ativo
- quem nao pode cadastrar continua sem ver Novo Servico
- os cards novos mostram o nome do servico; a contagem pode aparecer junto
- a contagem e do espaco inteiro, nao do texto digitado na busca
- sem os selects, a lista permanece em ordem de nome A a Z

## Casos de erro e borda ja percebidos

- nenhum servico contratado
- um unico servico contratado
- empate na maior ou na menor contagem
- servico cadastrado com contagem zero
- o mesmo servico em mais de uma proposta
- proposta de outro espaco
- nome longo no card

## Dependencias

- tela e cards atuais da spec `specs/2026-12-05-modernizacao-servicos/`
- vinculo servico-proposta e o sinal de proposta aprovada ja existentes
- permissao atual de ver servicos do espaco; a contagem nao abre dado de outro espaco

## Restricoes e cuidados

- nao reabrir card, menu, permissao, formulario nem preco da spec de modernizacao
- nao criar coluna nem migration
- nao tratar orcamento em aberto como contratado
- publicar a API antes do painel, se a contagem passar a vir do backend
- a spec de modernizacao fica desatualizada em `R-01`, `R-02` e `R-03` ate este trabalho a substituir nesses pontos

## Perguntas em aberto

- O que conta como contratado? Premissa: propostas aprovadas distintas do espaco que incluem o servico. Orcamento nao aprovado nao conta. Horas, pessoas e valor nao entram na conta.
- Servico nunca contratado entra no "menos contratado"? Premissa: sim, contagem zero participa; empate no zero ou no topo desempata pelo nome A a Z.
- Catalogo sem nenhuma contratacao? Premissa: os dois cards mostram "Nenhum".
- So um servico contratado? Premissa: esse nome aparece nos dois cards.

## Prioridade sugerida

Media. A tela nova ja esta em homologacao e estes dois pontos contradizem o que foi pedido agora.

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: a mudanca revisa requisitos ja aceitos de uma spec em homologacao, cruza painel e API e precisa fechar o contrato do que e "contratado" antes de implementar

## Sugestao de slug da spec

- `framework_core/specs/2026-12-05-kpis-servico-contratado/`

## Sugestao de nome do arquivo

- `catalogo-servicos-sem-filtros-e-contratacao-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-06-kpis-servico-contratado/`
- entrada publica recomendada: `fw:spec`
- derivacao repo-local: `necessaria`
