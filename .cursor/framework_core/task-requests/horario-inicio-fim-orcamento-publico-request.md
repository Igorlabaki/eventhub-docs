# Solicitacao da Tarefa

## Nome sugerido da tarefa

Horario de inicio e fim no orcamento publico

## Resumo da solicitacao

No link do orcamento enviado, o cliente escolhe o horario de inicio e o de fim, sempre dentro da abertura e do fechamento cadastrados pela casa. A quantidade de horas deixa de ser o campo editavel e passa a ser a diferenca entre esses dois horarios. O valor e recalculado e gravado como hoje.

## Context Pack

- frente principal: produto (frontend e backend)
- superficie sensivel: sim — a pagina publica do orcamento grava data, horario e valor sem login
- risco principal: o cliente gravar um horario fora da faixa da casa, ou a tela aceitar e o servidor nao recusar
- repos tocados: `frontend` (`eventhub-vista-dashboard/`), `backend` (`art56_server_v3/`)
- fora de escopo operacional: pernoite, check-in, check-out e noites minimas; modal de opcao publicada; agenda e data ocupada; servicos; cadastro de abertura e fechamento; formulario do painel
- prova minima desta execucao: em `/proposal/:id/view`, abrir "Alterar orcamento" e ver inicio e fim no lugar de "Horas de locacao"; as opcoes cabem na abertura e no fechamento da casa; um par valido atualiza horario e total na pagina; horario fora da faixa nao grava e o modal diz o motivo; orcamento aprovado ou pago continua explicando por que nao altera
- criterio de escalada: a spec e o caminho; voltar para `normal` somente se o pedido for reduzido a um modal que nao grava e nao valida no servidor
- nivel de autonomia: `L2`

Flags transversais: `security` (rota publica que reescreve o orcamento), `design` (modal). `database` nao: nao ha schema novo. `observability` nao. `patterns` sim, porque a gravacao continua no fluxo publico que ja existe.

## Minimal Read Set

- ler primeiro: `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
- libs obrigatorias: `react`, `design`, `node`, `patterns`, `security`
- documentos obrigatorios:
  - `.cursor/framework_core/project/agent-entrypoint.md#Leitura por frente`
  - `.cursor/framework_core/project/active-libs.md#Leituras por frente`
  - `.cursor/framework_global/framework-libs/react/index.md`
  - `.cursor/framework_global/framework-libs/design/index.md`
  - `.cursor/framework_global/framework-libs/security/index.md`
- caminhos candidatos: card "Seu investimento" na pagina publica do orcamento; modal "Alterar orcamento"; abertura e fechamento no cadastro da casa; formulario publico de orcamento novo, que ja limita os horarios a essa faixa
- palavras-chave ou simbolos de busca: `Alterar orçamento`, `Horas de locação`, `openingHour`, `closingHour`, `RecalculateProposalDialog`, recálculo publico da proposta
- testes provaveis: `npm test` no frontend e `npm test -- --run` no backend no recálculo publico; no browser, par valido, horario fora da faixa e orcamento aprovado ou pago
- nao ler por padrao: `topics/`, `database` alem do que o horario ja gravado exigir, formulario completo do painel, spec antiga do recálculo salvo para a premissa que este pedido inverte (inicio fixo, so as horas mudam)

## Contexto informado na entrada

Pedido em chat. Quem recebe o orcamento consegue alterar as informacoes, mas nao o horario: so muda o numero de horas. O inicio gravado pela casa permanece e as horas empurram o fim.

Fechado na conversa: o cliente precisa poder mudar o horario de inicio e o de fim, sempre respeitando o horario definido pela casa.

## Problema atual

O modal "Alterar orcamento" do link enviado tem dia, convidados e quantidade de horas. Nao ha campo de inicio nem de fim. O inicio ja gravado fica fixo.

## Objetivo da mudanca

No link enviado, o cliente abre "Alterar orcamento", escolhe inicio e fim dentro da abertura e do fechamento da casa, confirma, e a pagina mostra o horario e o valor novos, ou o modal explica por que nao gravou.

## Escopo inicial percebido

Troca do campo de quantidade de horas por inicio e fim no modal publico do orcamento enviado, com a mesma gravacao de recálculo. Toca `frontend` e `backend`. O request pode ser derivado depois com `tasking/task-request-repo-split-prompt.md`.

## Itens incluidos neste request

- inicio e fim no modal "Alterar orcamento" do orcamento enviado, ja preenchidos com o horario atual
- opcoes limitadas a abertura e fechamento cadastrados pela casa
- a quantidade de horas deixa de ser editavel e passa a ser a diferenca entre inicio e fim
- o servidor recusa horario fora da faixa da casa
- recálculo grava e a pagina mostra o horario e o total novos
- orcamento aprovado ou pago nao e reescrito e o modal diz o motivo

## Requisitos implicitos ja visiveis

- a pagina continua publica, no mesmo link
- o horario permanece em wall-clock
- dia e convidados continuam editaveis
- a faixa de horarios segue o mesmo criterio do formulario publico de orcamento novo
- horas extras continuam saindo da duracao contra a duracao padrao da casa
- a conta do valor continua no servidor
- a resposta publica nao inclui a tabela de preco do cadastro
- mudanca multi-repo: o request pode ser derivado depois com `tasking/task-request-repo-split-prompt.md`

## Casos de erro e borda ja percebidos

- inicio ou fim vazio, fim anterior ou igual ao inicio: o campo aponta o erro e nao grava
- horario fora da abertura ou do fechamento: a mensagem cita a faixa da casa e nao grava
- casa sem abertura e fechamento cadastrados: o modal oferece os horarios do dia, como o formulario publico de orcamento novo
- fechamento anterior a abertura: nao inventar virada de dia; manter a comparacao do formulario publico de orcamento novo
- orcamento aprovado ou pago: o modal explica que nao da para alterar
- orcamento com mais de um dia: continua pedindo para falar com a equipe
- falha de rede ou do servidor: o modal mostra o que falhou e o total da pagina continua o anterior

## Dependencias

- o link publico ja tem o modal "Alterar orcamento" com dia, convidados e horas
- a casa ja cadastra horario de abertura e horario de fechamento
- o formulario publico de orcamento novo ja limita inicio e fim a essa faixa
- o recálculo publico ja grava data, duracao, convidados e valor

## Restricoes e cuidados

- nao confiar so na lista da tela; o servidor recusa horario fora da faixa
- nao recalcular o valor so no navegador
- nao publicar preco por pessoa, preco por dia nem preco minimo do cadastro
- nao alterar servicos nem criar regra nova de desconto; se o desconto some quando a duracao muda, isso continua
- nao consultar agenda nem bloquear data ocupada nesta entrega
- nao mudar pernoite, check-in, check-out nem noites minimas
- nao ler nem versionar valores de `.env`
- a rota publica que grava precisa ser intencional e nao devolver dado interno
- quem tem o link pode alterar enquanto o orcamento nao estiver aprovado ou pago

## Perguntas em aberto

- O campo "Horas de locacao" some? Premissa: sim; a duracao e a diferenca entre inicio e fim.
- Casa sem abertura e fechamento bloqueia a edicao? Premissa: nao; oferece os horarios do dia, como o formulario publico de orcamento novo.
- Evento que cruza a meia-noite entra nesta entrega? Premissa: nao; inicio e fim no mesmo dia, dentro da faixa da casa.
- Pernoite passa a deixar escolher inicio e fim? Premissa: nao; check-in, check-out, noites minimas e o bloqueio de mais de um dia permanecem.
- O modal de opcao publicada, que ja tem inicio e fim livres, tambem fica limitado a faixa da casa? Premissa: nao nesta entrega.
- Mudar so o horario tira o desconto, como mudar as horas ja faz? Premissa: sim, se a duracao ou o horario gravado mudar.

## Prioridade sugerida

Media. O cliente passa a ajustar o horario do orcamento que recebeu, dentro da faixa da casa.

## Faixa sugerida para task workflow

- `C` = promover para `spec-driven/spec-feature-bootstrap-prompt.md`

## Candidato a spec

- `sim`
- motivo: o pedido muda o contrato publico que grava horario e valor, exige a mesma regra na tela e no servidor e toca `frontend` e `backend`. Nao e seguro executar como uma task isolada. Inverte a premissa da spec `specs/2026-11-04-recalcular-orcamento-proposta-publica/`, em que o inicio ficava fixo.

## Sugestao de slug da spec

- `framework_core/specs/horario-inicio-fim-orcamento-publico/`

## Sugestao de nome do arquivo

- `horario-inicio-fim-orcamento-publico-request.md`

## Operacao

- tipo: `task-request`
- faixa: `C`
- candidato a spec: `sim`
- execucao recomendada: `normal`
- proximo passo: `ver spec`
- promovida para: `specs/2026-12-08-horario-inicio-fim-orcamento-publico/`
- entrada publica recomendada: `fw:spec`
- derivacao repo-local: `opcional`
