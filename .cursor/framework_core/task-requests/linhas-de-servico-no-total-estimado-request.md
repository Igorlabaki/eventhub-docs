# Solicitacao da Tarefa

## Nome sugerido da tarefa

Mostrar cada serviço no Total estimado do orçamento

## Resumo da solicitacao

No bloco **Total estimado** do painel, a linha **Serviços** deixa de ser só a soma e passa a listar cada serviço escolhido com o valor já calculado.

## Context Pack

- frente principal: orçamento no painel (criação por pessoa e edição)
- superficie sensivel: nao
- risco principal: o valor de cada linha divergir de `totalAmountService` e o Total deixar de fechar
- repos tocados: `eventhub-vista-dashboard`, `art56_server_v3`
- fora de escopo operacional: link público, opções publicadas, PDF, contrato, desconto, preço negociado e schema
- prova minima desta execucao: no Total estimado, com espaço e mais de um serviço, cada serviço aparece com nome e valor; a soma dessas linhas continua igual ao total de serviços que o Total já usa
- criterio de escalada: se a mesma quebra tiver de entrar no link do cliente, nas opções ou no documento impresso, promover para spec
- nivel de autonomia: `L2`
- camadas: `design`; sem `security`, `database`, `observability` ou `patterns`

## Minimal Read Set

- ler primeiro: `topics/pricing-and-proposal-calculation.md#Servicos (quote-service-lines.ts)`
- libs obrigatorias: `framework-libs/design/index.md`
- documentos obrigatorios: `project/api-endpoints.md#Proposta e operacao do evento`, `project/frontend-map.md#Proposta no painel`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/proposal/ProposalQuoteSummary.tsx`, `art56_server_v3/src/use-cases/proposal/quote-proposal/`
- palavras-chave ou simbolos de busca: `Total estimado`, `totalAmountService`, `serviceLines`, `ProposalQuoteSummary`
- testes provaveis: teste do bloco Total estimado no frontend; teste da cotação no backend
- nao ler por padrao: `security`; spec inteira de desconto ou de cortesia

## Contexto informado na entrada

No formulário do painel, o Total estimado mostra Espaço, uma linha única de Serviços e o Total. No exemplo visto, Espaço R$ 5.000,00, Serviços R$ 1.300,00 e Total R$ 6.300,00. O pedido é dividir Serviços e mostrar cada linha.

## Problema atual

Quem preenche o orçamento vê a soma dos serviços e não o valor de cada um dentro do Total estimado. A cotação já calcula as linhas, mas a tela só recebe o total.

## Objetivo da mudanca

Com dois ou mais serviços selecionados, o Total estimado lista o nome e o valor calculado de cada um, e o Total do bloco permanece a soma do espaço com esses serviços.

## Escopo inicial percebido

Bloco Total estimado da criação por pessoa e da edição no painel, mais o retorno da cotação necessário para essas linhas.

## Itens incluidos neste request

- uma linha por serviço selecionado no Total estimado, no lugar da soma única de Serviços
- nome do serviço e valor já calculado (hora, pessoa, cortesia e preço negociado)
- Total do bloco inalterado na regra atual

## Requisitos implicitos ja visiveis

- o valor exibido é o da cotação, não um recálculo solto no formulário
- sem serviços selecionados, não inventar linhas
- horas extras, desconto e aviso de preço mínimo do espaço continuam como estão
- permuta continua com total zerado, sem lista de serviços

## Casos de erro e borda ja percebidos

- um serviço só: uma linha, sem soma repetida ao lado
- serviço com cortesia ou preço negociado: o valor da linha é o líquido já usado no total
- cotação ainda carregando ou com erro: não listar valores velhos como se fossem o cálculo novo
- serviço sem nome no retorno: não quebrar o bloco

## Dependencias

Nenhuma entrega anterior em aberto. A conta dos serviços já existe na cotação.

## Restricoes e cuidados

- não criar outra forma de calcular o serviço no frontend
- não mudar o contrato público do link do cliente nesta tarefa
- execução futura pode ser derivada com `tasking/task-request-repo-split-prompt.md` se for preciso separar API e painel

## Perguntas em aberto

- O editor de várias opções, que também mostra "Serviços" somado, entra nesta entrega? Premissa: não. Só o bloco Total estimado da criação por pessoa e da edição.
- A linha soma "Serviços" permanece acima das linhas? Premissa: não. Cada serviço substitui essa soma; o Total geral continua.
- Mostrar quantidade, cortesia ou só nome e valor? Premissa: só nome e valor, na mesma densidade de Espaço.

## Prioridade sugerida

Média. Ajuste de leitura de um bloco que já existe.

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: um objetivo verificável, sem schema e sem jornada nova. Toca API e painel, mas a conta já existe.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `linhas-de-servico-no-total-estimado-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `opcional`
