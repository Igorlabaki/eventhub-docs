# Solicitacao da Tarefa

## Nome sugerido da tarefa

Editar as sugestoes do print no modal de revisao

## Resumo da solicitacao

No Novo Orcamento, o modal "Revisar sugestoes do print" deixa de ser so leitura. Quando ele abre, a pessoa altera data, horarios e os demais valores lidos antes de aplicar. O formulario so recebe o que ela confirmou.

## Context Pack

- frente principal: frontend
- superficie sensivel: nao — o WhatsApp lido no print ja aparece so neste navegador e so entra no formulario depois de "Aplicar sugestoes"; esta mudanca nao cria envio, upload nem payload novo
- risco principal: um valor corrigido no modal voltar a ser o texto cru do OCR, ou um campo ja digitado no formulario ser sobrescrito
- repos tocados: `frontend` (`eventhub-vista-dashboard/`)
- fora de escopo operacional: OCR, regras de extracao, formulario publico, edicao de orcamento ja salvo, backend, banco e o que o print envia ao servidor
- prova minima desta execucao: em Novo Orcamento, colar um print; no modal, trocar a data ou o horario sugerido e aplicar; o formulario mostra o valor trocado; cancelar nao muda o formulario; um campo ja digitado antes da leitura continua como estava
- criterio de escalada: permanece `normal`; vira `spec` se a edicao passar a mudar o que o formulario aceita, reprocessar a imagem ou criar campo novo
- nivel de autonomia: `L2`
- camadas transversais: `design`

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- libs obrigatorias: `design`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Regras de ouro`
  - `.cursor/framework_core/project/agent-entrypoint.md#Provas`
  - `.cursor/framework_global/framework-libs/design/index.md`
- caminhos candidatos: `PrintReview.tsx`, `PrintImport.tsx`, `review-print.ts`, `applyReviewPatch` em `PerPersonProposalForm.tsx` e `PerDayProposalForm.tsx`
- palavras-chave ou simbolos de busca: `PrintReviewView`, `reviewPrint`, `ReviewPlan`, `needsYear`, `toneLabel`, `applyReviewPatch`
- testes provaveis: `PrintReview.test.tsx` e `review-print.test.ts` — o modal expoe controle nos valores sugeridos; aplicar grava o valor alterado; cancelar e campo ja digitado nao gravam por cima
- nao ler por padrao: `security`, `database`, `observability`, backend, `topics/`, specs inteiras do print

## Contexto informado na entrada

Pedido em chat, com print do modal "Revisar sugestoes do print" em Novo Orcamento (espaco no painel, orcamentos). O texto: a feature de ler o print e preencher deveria deixar alterar quando o modal abre.

No codigo visto no chat, `PrintReview.tsx` mostra cada sugestao como texto, com status "Pronta para aplicar", "Pendente" ou "Mantida". O unico controle e o select "Ano da data", e so quando a data veio sem ano. "Aplicar sugestoes" copia `plan.patch` para o formulario pelos dois modos (por pessoa e por diaria). Nada entra antes da confirmacao. A imagem fica so no navegador. Campo pendente, como categoria com mais de uma leitura, pede para escolher no formulario. Campo ja digitado fica "Mantida" e nao entra no patch.

As fases do print ja estao concluidas no board. A revisao atual foi feita para corrigir no formulario depois de aplicar. Este pedido muda esse ponto: a correcao acontece no modal, antes de aplicar.

## Problema atual

Com o modal aberto, a pessoa ve a leitura e so consegue mudar o ano. Data, horario, WhatsApp e o resto sao texto. Para corrigir um valor lido errado, ela aplica e edita no formulario, ou cancela e preenche na mao.

## Objetivo da mudanca

Ao abrir "Revisar sugestoes do print", a pessoa altera os valores sugeridos no proprio modal e "Aplicar sugestoes" grava no formulario o que ficou no modal.

## Escopo inicial percebido

So o modal de revisao do print no Novo Orcamento do painel, nos dois formularios que ja usam essa revisao. Sem OCR novo e sem backend.

## Itens incluidos neste request

- cada sugestao visivel no modal pode ser alterada antes de aplicar, no lugar do texto somente leitura
- o ano continua escolhivel quando a data do print vier sem ano
- "Aplicar sugestoes" grava os valores que ficaram no modal
- "Cancelar" continua sem mexer no formulario
- a imagem continua so neste navegador

## Requisitos implicitos ja visiveis

- nada e aplicado antes da confirmacao
- os dois modos, por pessoa e por diaria, usam o mesmo modal
- "Aplicar sugestoes" segue desligado quando nao ha nada para gravar
- teclado, foco no modal e retorno do foco ao fechar continuam
- horario, data, capacidade, categoria e tipo de orcamento continuam nas regras que o formulario ja aceita

## Casos de erro e borda ja percebidos

- data sem ano: o ano ainda precisa ser escolhido antes da data entrar
- categoria nao encontrada ou com mais de uma leitura
- horario que nao cabe nas opcoes do formulario, inclusive depois das 22:00 na diaria
- campo que a pessoa ja tinha digitado no formulario antes da leitura
- print sem nenhuma sugestao: a mensagem atual de preencher na mao continua
- valor apagado ou invalido no modal nao deve entrar no formulario

## Dependencias

- o modal, a leitura local e a aplicacao no formulario ja existem
- `PrintReviewView` e compartilhado pelos formularios por pessoa e por diaria

## Restricoes e cuidados

- nao reabrir a extracao nem o OCR
- nao mandar imagem nem texto bruto ao servidor
- nao mudar o submit do orcamento
- nao levar esta edicao ao formulario publico nem a orcamento ja salvo
- nao ler nem versionar valores de `.env`

## Perguntas em aberto

- Linha "Mantida", de campo ja digitado no formulario, tambem fica editavel no modal? Premissa: nao. Continua protegida e nao entra no que sera aplicado.
- Linha "Pendente", como categoria ambigua, ganha escolha no modal? Premissa: sim. A pessoa resolve ali; se deixar invalido ou vazio, essa linha nao entra no formulario.
- Os dois modos entram juntos? Premissa: sim. E o mesmo modal.

## Prioridade sugerida

Media. A leitura e a aplicacao ja funcionam; o atrito e corrigir o valor lido so depois, no formulario.

## Faixa sugerida para task workflow

- `B` = executar com `tasking/task-workflow-prompt-normal.md`

## Candidato a spec

- `nao`
- motivo: um objetivo, so no frontend, no modal que ja existe. Nao ha dado novo, contrato nem jornada nova.

## Sugestao de slug da spec

- nao se aplica

## Sugestao de nome do arquivo

- `editar-sugestoes-do-print-no-modal-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- proximo passo: `revisar`
- promovida para: `nao se aplica`
- entrada publica recomendada: `fw:run`
- derivacao repo-local: `nao se aplica`
