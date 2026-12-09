# Refinamento do fluxo de orçamento e opções

## Problema

O formulário interno abre o editor de opções em outra aba depois da criação. No editor, o total negociado por diária pode ser recalculado, uma opção incompleta pode bloquear o salvamento de todas e a comparação depende de alternar em um seletor. Na página pública, os detalhes abrem um por vez e a confirmação exige um código enviado pela equipe.

## Objetivos

Reduzir as etapas entre criação e publicação. Proteger o preço negociado e o progresso da equipe. Tornar visíveis as diferenças que o cliente precisa avaliar.

## User stories ou cenarios principais

- A equipe cria uma proposta de opção única, revisa os valores e compartilha o link.
- A equipe duplica a primeira opção, começa a montar uma alternativa e retoma o rascunho depois.
- O cliente compara as alternativas no celular e confirma a escolha pelo link individual.

## Criterios de aceite

| ID | Requisito | Aceite |
|---|---|---|
| R-01 | Criar e montar opções no mesmo fluxo do painel | A equipe preenche os dados comuns uma vez, vê a Opção 1 e pode publicar uma única opção ou montar alternativas na mesma aba. Funciona por pessoa, por diária e em pernoite. |
| R-02 | Preservar o preço acordado da primeira opção | Com total manual de R$ 5.800,00 e serviços de R$ 800,00, abrir opções, revisar, publicar e escolher mantém R$ 5.800,00 no total e R$ 800,00 nos serviços. Testar também preço automático e ajustes negociados já suportados. |
| R-03 | Duplicar e editar alternativas com contexto | Lista visível mostra nome, período, convidados, total ou estado da cotação e pendências. Duplicar cria um ID distinto. Editar ou remover a cópia deixa a origem intacta. |
| R-04 | Salvar progresso incompleto | Depois de criado o orçamento base, uma opção sem horário ou com cotação indisponível pode ser salva e recuperada ao reabrir o editor. Ao sair com alterações pendentes, há ações para salvar, descartar ou continuar editando. |
| R-05 | Apontar pendências antes da publicação | Uma alternativa inválida fora da opção ativa aparece na revisão com nome, motivo e acesso ao campo. Uma falha de publicação preserva rascunho, versão pública e escolha existentes. |
| R-06 | Revisar como cliente e compartilhar conscientemente | O painel mostra a composição que será publicada, incluindo totais, inclusões e ações públicas simuladas. Publicar é uma ação explícita. Depois, o painel mostra a versão no ar e oferece cópia do link. |
| R-07 | Comparar alternativas na página pública | Com três opções, o cliente consegue comparar período, convidados, total e principais diferenças de serviços e cortesias sem abrir um detalhe para descobrir o básico. O conteúdo cabe no celular. |
| R-08 | Confirmar pelo contato cadastrado | Na etapa de evolução da confirmação, o cliente abre um link individual, escolhe e confirma explicitamente. Abrir o link ou visualizar uma prévia de mensagem deixa a escolha pendente. O link público de consulta concede somente leitura. |
| R-09 | Proteger versões e fechamento | Credencial de confirmação vinculada à publicação vigente. Republicação ou revogação invalida a anterior. Repetir a mesma escolha é idempotente e duas escolhas concorrentes só registram uma. Reabrir após escolha exige ação explícita. Fechamentos iniciados permanecem protegidos. |
| R-10 | Manter compatibilidade e integração | Links legados, publicações com código e orçamentos existentes continuam funcionando. A escolha usa o snapshot publicado para atualizar a mesma proposta que agenda, contratos, pagamentos e relatórios consomem. |

## Fora de escopo

O formulário público de captação, as regras tarifárias e o fluxo posterior de fechamento entram na regressão de compatibilidade. O envio do link continua sendo uma ação da equipe.

## Requisitos implicitos esperados

A interface mantém o contexto do espaço, a ordem das opções, o horário wall-clock e os controles de acesso do orçamento.

## Casos de erro e borda obrigatorios

Orçamento antigo, alternativa incompleta, falha de cotação, edição concorrente, preço alterado após revisão, credencial revogada, tentativas de escolha concorrentes e fechamento já iniciado.

## Impacto esperado

A equipe consegue montar e revisar o orçamento em uma aba. O cliente consegue diferenciar as alternativas antes de confirmar.

## Areas impactadas

Formulários internos, editor, cálculo de opções, apresentação pública e seleção que alimenta o fechamento.

## Restricoes e cuidados

Publicação e escolha mantêm o controle de revisão. O link de consulta não carrega a credencial individual. Testes com escrita usam dados sintéticos em banco de teste.

## Dependencias

[Spec de múltiplas opções](../2026-12-03-multiplas-opcoes-orcamento/00-overview.md) e [ADR de publicação e escolha](../../project/adrs/0003-versoes-e-escolha-no-orcamento.md).

## Mapeamento leve requisito -> task -> prova

[Tarefas e cenários de prova](04-tasks.md).

## Perguntas em aberto

[Premissas para execução e homologação](02-clarify.md).

## Operacao

- Tipo: spec multi-repo.
- Próxima task: `T-06` em [Tarefas](04-tasks.md).
- Execução recomendada: validar em ambiente de teste com os dois repositórios.
- Próxima ação: homologar antes do rollout.
- Entrada pública recomendada: [Visão geral](00-overview.md).
