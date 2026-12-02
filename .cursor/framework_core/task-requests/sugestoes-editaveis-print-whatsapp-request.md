# Solicitacao da Tarefa

## Nome sugerido da tarefa

Aceitar respostas variadas e revisar sugestões do print do WhatsApp

## Resumo da solicitacao

No Novo Orçamento, aproveitar respostas livres e roteiros preenchidos, inclusive com quebras de linha. Mostrar valores plausíveis como sugestões editáveis e manter as opções encontradas quando houver conflito.

## Context Pack

- Frente principal e repositório — `frontend` (`eventhub-vista-dashboard/`).
- Superfície sensível — sim, nome e telefone de cliente. A leitura permanece no navegador.
- Risco principal — atribuir ao cliente texto do questionário, da interface ou de outro balão.
- Fora de escopo operacional — motor de OCR, formulário público, API e banco.
- Prova mínima — testes de extração e revisão para os dois cenários abaixo e conferência no Novo Orçamento por dia e por pessoa com imagens de teste anonimizadas.
- Critério de escalada — promover para spec porque a mudança inclui nome e altera o que o modal pode apresentar e aplicar.
- Nível de autonomia — `L2`. Camadas transversais — `design` e `security`.

## Minimal Read Set

- Leitura inicial — `project/agent-entrypoint.md#Leitura por frente`.
- Libs obrigatórias — índices de `react`, `design` e `security`.
- Documentos — [fluxo de importação](../flows/orcamento-por-print-whatsapp.md#fluxo-do-operador), [extração](../specs/2026-11-28-orcamento-print-extracao-campos/00-overview.md) e [revisão](../specs/2026-11-28-orcamento-print-integracao-modal/00-overview.md). Ler os objetivos dessas duas specs.
- Caminhos candidatos — `src/lib/print-ocr/suggest-print-fields.ts`, `src/lib/print-ocr/review-print.ts`, `src/components/proposal/PrintReview.tsx`, `PrintImport.tsx` e os formulários por dia e por pessoa.
- Símbolos — `suggestPrintFields`, `editedReviewPatch`, `applyReviewPatch`, `completeClientName`.
- Testes prováveis — `suggest-print-fields.test.ts`, `review-print.test.ts` e `PrintReview.test.tsx`. Dispensar leitura de backend e banco nesta etapa.

## Contexto informado na entrada

Dois prints mostram a pergunta padrão do espaço e a resposta do cliente. Um contém uma lista curta sem rótulos. O outro repete os rótulos e quebra a categoria e a origem em linhas seguintes. A equipe pode corrigir os campos no modal e quer aproveitar mais da leitura.

## Problema atual

Nome ainda não integra as sugestões. Conflitos de data descartam as opções reconhecidas. A associação de respostas quebradas em linhas é limitada. O termo `empresa` ainda não classifica a categoria como corporativa.

## Objetivo da mudanca

Revisar e aplicar os campos aproveitáveis dos dois formatos, com sugestões editáveis e opções explícitas para valores conflitantes.

## Escopo inicial percebido

Extração, revisão e aplicação de sugestões no fluxo compartilhado de Novo Orçamento do painel.

## Itens incluidos neste request

- Resposta livre com nome, `28/02 ou 7/03`, `15h as 19h`, `Aniversário` e `80 pessoas`. Sugerir nome, horários, categoria e quantidade. Exibir as duas datas para escolha e confirmação de ano.
- Roteiro preenchido com `Nome: Isadora`, `15/12`, início `10` ou `10h`, fim `18h`, `40` convidados e `pool party de final de ano da` seguido por `empresa` na próxima linha. Sugerir nome, `10:00–18:00`, 40 e categoria Corporativo. Reconhecer `google` na linha após o rótulo de origem e pedir o ano da data.
- Mostrar valores plausíveis como editáveis com indicação de revisão. Preservar alternativas reconhecidas e permitir aplicar os demais campos enquanto uma alternativa aguarda escolha.

## Requisitos implicitos ja visiveis

- Aplicar nome em `completeClientName` após revisão. Usar o contexto da resposta ao sugerir nome sem rótulo.
- Preservar campos já editados e validar horário, capacidade e categoria ao aplicar. Categoria corporativa segue o campo Categoria do evento.
- Usar o WhatsApp do cabeçalho individual quando legível. Campo ausente pode ficar vazio.

## Casos de erro e borda ja percebidos

- Questionário vazio, opções entre parênteses, saudações, cabeçalho e mensagens paralelas não geram candidatos indevidos.
- Ano ausente e datas alternativas não recebem escolha automática. Um horário fora das opções pode ser exibido para correção antes de aplicar.
- O teste com imagem deve distinguir perda no OCR de perda na interpretação dos blocos.

## Dependencias

Extrator local e modal editável existentes. Histórico relacionado em [roteiro preenchido no print](roteiro-preenchido-no-print-request.md).

## Restricoes e cuidados

Manter imagem e texto bruto no navegador e usar dados fictícios nos testes versionados.

## Perguntas em aberto

Como destacar sugestões que precisam de conferência? Premissa — reutilizar a linha editável do modal com indicação de revisão e oferecer escolha quando houver alternativas.

## Prioridade sugerida

Média. Reduz redigitação no atendimento.

## Faixa sugerida para task workflow

`C` — promover para spec antes da execução.

## Candidato a spec

Sim. A melhoria combina mudanças no extrator, na revisão e na aplicação do nome. O request anterior do roteiro já previa escalada ao tocar nome ou mudar a aceitação do modal.

## Sugestao de slug da spec

`orcamento-print-sugestoes-editaveis`, vinculada às fases 2 e 3 do fluxo existente.

## Sugestao de nome do arquivo

`sugestoes-editaveis-print-whatsapp-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `spec-driven`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-02-orcamento-print-sugestoes-editaveis/`
- entrada publica recomendada: `fw:review`
- derivacao repo-local: `nao se aplica`
