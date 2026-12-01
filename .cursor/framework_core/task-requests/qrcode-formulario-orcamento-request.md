# Solicitacao da Tarefa

## Nome sugerido da tarefa

QR code do formulario de orcamento ao lado de copiar o link

## Resumo da solicitacao

Na lista de orcamentos, o espaco do botao "Copiar link do formulario de orcamento" passa a caber tambem um botao de QR code. O clique abre um modal no mesmo padrao do QR code da pagina do link tree, com o link do formulario de orcamento.

## Context Pack

- frente principal: frontend
- superficie sensivel: nao — o link publico do formulario ja existe; a mudanca so expoe o mesmo endereco num modal
- risco principal: o QR apontar para outro endereco que nao o link copiado, ou os dois botoes empurrarem "Novo Orcamento" para fora da faixa
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: mudar a URL publica do formulario; criar rota; alterar o modal do link tree; baixar ou imprimir o QR; backend, schema e metricas
- prova minima desta execucao: na lista de orcamentos, o botao de copiar o link e o de QR code ficam lado a lado no espaco atual; o QR abre um modal no visual do link tree e o codigo leva ao mesmo link que o botao copia
- criterio de escalada: promover para `normal` se o modal precisar de comportamento que o do link tree nao tem; `spec` nao se aplica
- nivel de autonomia: `L2`
- camadas transversais: `design`

## Minimal Read Set

- ler primeiro: `eventhub-vista-dashboard/src/pages/VenueBudgets.tsx` no botao "Copiar link do formulario de orcamento"
- libs obrigatorias: `react`, `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `VenueBudgets.tsx`; modal de QR em `eventhub-vista-dashboard/src/components/venue/LinkTreeShareActions.tsx`; `publicVenueBudgetFormShareUrl` em `public-venue-presentation.ts`
- palavras-chave ou simbolos de busca: `Copiar link do formulario de orcamento`, `LinkTreeQr`, `publicVenueBudgetFormShareUrl`, `QR code`
- testes provaveis: a faixa da lista renderiza os dois botoes; o modal recebe a mesma URL que o copiar grava na area de transferencia
- nao ler por padrao: `security`, `database`, `topics/`, backend e schema

## Contexto informado na entrada

Pedido em chat, com print da lista de orcamentos (ano 2026, mes Nov). Na faixa entre a busca por WhatsApp e "Novo Orcamento" ha o botao "Copiar link do formulario de orcamento". O pedido e dividir esse espaco para caber tambem o botao de QR code. O modal deve ser igual ao da pagina do link tree.

O botao de copiar ja grava o link montado por `publicVenueBudgetFormShareUrl`. O link tree ja abre um dialog com o QR da URL publica do espaco.

## Problema atual

Quem esta na lista de orcamentos so consegue levar o formulario adiante copiando o link. Nao ha QR code nessa tela, embora o link tree ja tenha esse modal para a URL publica do espaco.

## Objetivo da mudanca

Na lista de orcamentos, copiar o link e abrir o QR code do formulario cabem no espaco do botao atual, e o QR mostra o mesmo link que o botao copia.

## Escopo inicial percebido

Um ajuste de interface na lista de orcamentos do painel. Reaproveita o modal de QR que a pagina do link tree ja usa. Nao cria pagina, rota nem contrato.

## Itens incluidos neste request

- dividir o espaco do botao de copiar o link para caber o botao de QR code
- abrir, nesse botao, um modal no mesmo padrao visual do QR code do link tree
- o codigo do QR usa o mesmo link do formulario que o botao de copiar ja usa

## Requisitos implicitos ja visiveis

- o botao de copiar continua copiando o link e mostrando o aviso de sucesso
- "Novo Orcamento" permanece na mesma faixa
- o modal explica que o codigo abre o formulario de orcamento daquele espaco, nao o link tree
- quem ja ve o botao de copiar tambem ve o de QR code

## Casos de erro e borda ja percebidos

- sem espaco selecionado, nao ha link para copiar nem para gerar o QR
- em tela estreita, os dois botoes nao podem sumir nem cobrir a busca e o "Novo Orcamento"
- o texto longo do botao de copiar pode nao caber junto do QR; o rotulo visivel encurta o suficiente para os dois ficarem na faixa

## Dependencias

- o link publico do formulario e o modal de QR do link tree ja existem no frontend
- nenhuma dependencia de backend ou de outra tarefa

## Restricoes e cuidados

- nao alterar o endereco publico do formulario
- nao mudar o modal do link tree para atender esta tela
- nao incluir download, impressao ou compartilhamento alem de exibir o QR

## Perguntas em aberto

- O rotulo "Copiar link do formulario de orcamento" cabe ao lado do QR? Premissa: encurtar so o texto visivel o bastante para os dois botoes ocuparem o espaco atual; o que e copiado e o toast nao mudam.
- O QR precisa de botao para baixar a imagem? Premissa: nao; o modal so exibe o codigo, como no link tree.

## Prioridade sugerida

- media; melhoria de compartilhamento na lista que o time ja usa

## Faixa sugerida para task workflow

- `A` = executar com `tasking/task-workflow-prompt-smart.md`

## Candidato a spec

- `nao`
- motivo: um botao e um modal numa tela, reusando o QR do link tree, sem contrato, dados nem rollout

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `qrcode-formulario-orcamento-request.md`

## Operacao

- tipo: `task-request`
- faixa: `A`
- candidato a spec: `nao`
- execucao recomendada: `smart`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `nao se aplica`
