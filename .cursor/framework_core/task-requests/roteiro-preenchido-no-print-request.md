# Solicitacao da Tarefa

## Nome sugerido da tarefa

Ler o roteiro preenchido no print do orcamento

## Resumo da solicitacao

No Novo Orcamento, a leitura do print passa a entender tambem a resposta linha a linha, no formato `rotulo: valor`. A frase solta que ja funciona continua valendo. Os dois caminhos convivem no mesmo extrator da fase 2.

## Context Pack

- frente principal: frontend
- superficie sensivel: nao — a imagem e o texto do print continuam so neste navegador; o WhatsApp segue saindo do cabecalho e so entra no formulario depois de "Aplicar sugestoes"
- risco principal: a linha rotulada passar a tratar o enunciado da pergunta (parenteses com exemplos, lista de origens, "Exemplo:") como se fosse a resposta da cliente
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: nome do cliente, texto da mensagem pronta do WhatsApp, OCR, modal de revisao, seletor de ano, regras de conflito ja existentes, backend, banco e formulario publico
- prova minima desta execucao: `npm test` em `suggest-print-fields.test.ts` com o roteiro da Gloria (data parcial 19/12, inicio 15:00, fim 21:00, quantidade 70, categoria corporativo, origem ausente) e com a frase solta que os testes atuais ja exigem (`16/12`, `das 18h às 23h`, `30 pessoas`); a lista de opcoes da pergunta e a linha "Exemplo:" continuam sem virar sugestao
- criterio de escalada: permanece `normal`; vira `spec` se a leitura passar a preencher o nome, mudar o que o modal aceita ou reabrir o contrato do formulario
- nivel de autonomia: `L2`
- camadas transversais: nenhuma (`security`, `database`, `design`, `observability` e `patterns` ficam de fora)

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- libs obrigatorias: nenhuma
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro`
  - `.cursor/framework_core/project/agent-entrypoint.md#Provas`
  - `.cursor/framework_core/specs/2026-11-28-orcamento-print-extracao-campos/00-overview.md#Objetivo rapido`
- caminhos candidatos: `eventhub-vista-dashboard/src/lib/print-ocr/suggest-print-fields.ts`, `suggest-print-fields.test.ts`
- palavras-chave ou simbolos de busca: `suggestPrintFields`, `isQuestionBlock`, `isIgnoredLine`, `parseAnswer`, `collectTimes`, `collectQuantity`, `collectCategory`, `collectOrigin`, `QUESTION_MARKERS`, `TIME_RANGE`, `QTY_ONE`
- testes provaveis: `suggest-print-fields.test.ts` — roteiro preenchido da Gloria e frase solta no mesmo arquivo; `review-print.test.ts` so se algum status novo passar a exibir linha
- nao ler por padrao: `security`, `database`, `observability`, `design`, backend, `topics/`, specs inteiras das fases 1, 3 e 4, `task-requests/editar-sugestoes-do-print-no-modal-request.md`

## Contexto informado na entrada

Pedido em chat, com print do WhatsApp e do modal "Revisar sugestoes do print". A cliente Glória respondeu o roteiro: nome Glória, data 19/12, inicio 15h, fim 21h, tipo corporativo (com casamentos e aniversario no parentese do enunciado), 70 convidados, e a linha de origem sem canal escolhido depois da lista. O modal deixou prontos so a data 19/12/2026 (ano no seletor) e o WhatsApp (11) 93351-2029 do cabecalho. A categoria ficou "Não encontrada", com "Há mais de uma categoria". Inicio, fim, convidados e origem nao apareceram.

A fase 2, [Extração e validação das sugestões](../specs/2026-11-28-orcamento-print-extracao-campos/00-overview.md), ja esta concluida no board e cobre a frase solta. O request [Editar as sugestoes do print no modal de revisao](editar-sugestoes-do-print-no-modal-request.md) mexe no modal e deixa a extracao de fora. Este pedido fica na mesma frente, como task-request, sem spec nova.

## Problema atual

O extrator junta o texto e so reconhece frase solta. O roteiro preenchido repete o enunciado na mesma linha do valor. Por isso 15h e 21h em linhas separadas, "70" depois de "convidados" e "corporativo" depois de uma lista entre parenteses nao viram sugestao util. Um balao que contem "como voce conheceu" pode ser descartado inteiro como pergunta.

## Objetivo da mudanca

Um print com o roteiro preenchido da Gloria sugere data 19/12 parcial, inicio 15:00, fim 21:00, quantidade 70 e categoria corporativo, e a frase solta que ja passa nos testes continua sugerindo os mesmos campos.

## Escopo inicial percebido

So a leitura em `suggest-print-fields.ts` e os testes desse arquivo. O modal, o ano e o WhatsApp do cabecalho permanecem como estao.

## Itens incluidos neste request

- linha `rotulo: valor`: tirar o marcador (`•`, `-`), separar no `:`, ignorar o parentese do enunciado e ler so o valor
- mapa do enunciado, com `de`/`do` e acento ja normalizado: data do evento → data; horario do inicio → inicio; horario do fim ou termino → fim; horario sozinho com intervalo → o par; tipo de evento ou categoria → categoria; numero estimado de convidados, quantidade ou convidados → quantidade; como voce/nos conheceu, por onde conheceu ou origem → origem
- relogio avulso na linha: `15h`, `15:00` e `15h30` viram `15:00` ou `15:30`; `clock` ja existe
- quantidade na linha: o numero depois do rotulo basta; faixa continua ambigua
- categoria e origem so no valor; um match fica pronto; varios matches no valor continuam conflito
- linha so com enunciado, sem valor, continua ignorada
- balao com "como voce conheceu" e valor depois dos dois pontos e resposta
- frase sem rotulo segue o caminho atual
- mesmo valor nos dois caminhos entra uma vez; valores divergentes mantem o conflito que o modal ja mostra (`datas-conflitantes`, `horarios-conflitantes`, `quantidade-em-faixa`, `quantidades-conflitantes`, `categorias-conflitantes`, `origens-conflitantes`)

## Requisitos implicitos ja visiveis

- separar primeiro as linhas `rotulo: valor`; o restante segue em `parseAnswer`, `collectCategory` e `collectOrigin`
- data sem ano continua parcial; o seletor "Ano da data" completa o dia
- WhatsApp continua vindo do cabecalho individual
- campo ausente sem motivo continua oculto no modal
- `review-print.ts` so muda se algum status novo passar a exibir linha

## Casos de erro e borda ja percebidos

- enunciado com exemplos entre parenteses (`casamentos, aniversario, corporativo` ou Instagram, Facebook, TikTok, Google) nao conta como resposta
- ultima linha da Gloria, sem canal depois da lista: origem ausente
- lista solta de opcoes da pergunta e a linha "Exemplo:" continuam fora da sugestao
- faixa de quantidade e horarios ou datas que discordam entre a linha e a frase livre continuam conflito, sem escolha silenciosa
- print da pergunta enviada pelo espaco, sem valor depois dos dois pontos, nao preenche o formulario

## Dependencias

- o extrator da fase 2 e o modal da fase 3 ja existem
- a imagem do print continua so no navegador; nao ha schema, endpoint nem migration

## Restricoes e cuidados

- nao preencher o nome do cliente (Gloria) nesta entrega
- nao mudar o texto da mensagem pronta do WhatsApp
- nao reabrir o modal de revisao nem o request de editar sugestoes
- nao mandar imagem nem texto bruto ao servidor
- nao ler nem versionar valores de `.env`

## Insumo tecnico ja verificado

Registrar para a execucao, sem virar plano:

- ponto de mudanca: `eventhub-vista-dashboard/src/lib/print-ocr/suggest-print-fields.ts`
- `isQuestionBlock` descarta o bloco inteiro quando o texto contem item de `QUESTION_MARKERS`
- `TIME_RANGE` so le intervalo ligado por `as`, `ate` ou `a`
- `QTY_ONE` espera o numero antes de pessoas/convidados, ou `quantidade` / `qtd` / `somos` / `seremos`
- `collectCategory` e `collectOrigin` varrem o texto inteiro; o parentese da Gloria gera `categorias-conflitantes`
- `PrintSuggestions` e `ApplyField` nao tem nome

## Perguntas em aberto

- Incluir o nome do cliente (`Nome: Glória`) no que o print aplica ao formulario? Premissa: nao. `PrintSuggestions` e `ApplyField` seguem sem nome nesta entrega.

## Prioridade sugerida

Media. A frase solta ja entra; o roteiro que o espaco pede no WhatsApp e o caso que o print real da Gloria nao preencheu.

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: um objetivo, no extrator que a fase 2 ja entregou, so no frontend. As decisoes de leitura estao fechadas. Nao ha jornada, contrato nem dado novo. Abrir `leitura-roteiro-print-orcamento` duplicaria a fase 2.

## Sugestao de slug da spec

- nao se aplica
- se escalar: estender `framework_core/specs/2026-11-28-orcamento-print-extracao-campos/`, sem spec paralela

## Sugestao de nome do arquivo

- `roteiro-preenchido-no-print-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `nao se aplica`
