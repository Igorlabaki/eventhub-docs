# Clarify — preservar os servicos ao fechar o orcamento

## Perguntas criticas

- Repor quando so existe opcao publicada, sem aceite do cliente?
- O que fazer com aprovado sem copia?
- A reposicao espera o conserto do `update` estar em producao?

## Respostas confirmadas

- Leitura na `main` em 2026-12-05, papel `reader`: os 44 orcamentos aprovados com `startDate` em 2026 sao do espaco AR756; 42 nao tem nenhuma linha de servico; 2 tem Limpeza; nenhum tem `proposal_option_set`. Nao ha copia para repor. Os 3 conjuntos de opcao que existem nao estao aprovados: 2 tem varias opcoes publicadas e nenhuma selecionada (pulados); 1 tem uma opcao e ja tem Limpeza e Recepcionista com valor, entao o plano nao insere nem completa.

- O registro do servico tem que permanecer. Fechamento, pagamento e exclusao do agendamento nao podem apagar a lista.
- A formula da adesao nao muda. O quadro erra porque a linha sumiu, nao porque o calculo esta trocado.
- Limpeza do espaco AR756 e obrigatoria a partir de 1 convidado. O print de 05/12 mostra 2 de 44, 1 de 44 e 1 de 44, todas sem valor.
- `update` sem `serviceIds` remove as linhas. Os chamadores de agenda e pagamento nao enviam a lista. A confirmacao da opcao grava os servicos e guarda copia em `proposal_option_set` e `proposal_option_acceptance`.

## Requisitos implicitos confirmados

- Valor recuperado e o da copia, nao o preco de hoje do catalogo.
- Recepcionista e Seguranca seguem a mesma regra da Limpeza.
- Nao ha tela nova.

## Premissas assumidas

- Sem selecao, usar a opcao publicada unica. Se a premissa estiver errada, um orcamento com uma opcao publicada e nunca aceita ganha servico que o cliente nao confirmou. O pedido foi ter o registro que o fechamento apagou; essa e a unica copia.
- Varias opcoes publicadas e nenhuma selecionada: nao escolher. Se a premissa estiver errada, esses orcamentos ficam sem servico ate alguem apontar qual opcao vale.
- Sem copia: nao inserir e listar o orcamento. Se a premissa estiver errada, o quadro continua baixo para quem nunca teve opcao. Inventar a linha seria historico falso.
- Linha do mesmo `serviceId` com `amount` nulo e copia com numero: completar os campos de preco. Se a premissa estiver errada, as duas linhas que restam no print continuam "sem valor registrado", mas passam a contar junto com as repostas.
- `serviceId` fora do catalogo: pular. Se a premissa estiver errada, o banco (`relationMode = "prisma"`, FK desligada) aceitaria orfao e a adesao citaria um servico que nao existe mais.
- Reposicao no mesmo ciclo da spec, depois de `T-01`, e escrita na `main` so com aprovacao nomeada. Se a premissa estiver errada, `T-03` espera e o conserto do `update` segue.

## Perguntas de erro e borda ainda abertas

- Nenhuma alem das premissas acima. A execucao segue por elas.

## Itens bloqueantes

- Nenhum para `T-01` e `T-02`.
- `T-03` nao escreve na `main` sem aprovacao nomeada. O plano seco nao esta bloqueado.

## O que pode seguir mesmo com lacunas

- `T-01` e `T-02` inteiras.
- `T-03` ate o plano seco, lendo a `main` com papel de leitura.
