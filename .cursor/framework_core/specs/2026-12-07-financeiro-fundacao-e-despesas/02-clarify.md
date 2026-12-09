# Clarificações · Fundação financeira e Despesas

## Perguntas criticas

Quem autoriza quitação e estorno e quais datas do legado têm evidência? Quem é responsável por registrar a decisão e aceitar a prova?

## Respostas confirmadas

A origem é [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md). Em 07/12/2026 o produto decidiu abrir a agenda vazia, sem importar `expense`, e preservar todos os outros registros. Ver [D-10](../../project/project-decisions.md).

## Requisitos implicitos confirmados

As provas e regras da fase precisam preservar as origens. Permissão, privacidade, corte e reconciliação fazem parte do aceite.

## Premissas assumidas

Liberar apenas espaços piloto. A agenda nasce sem saldo de abertura. Datas das 6 despesas antigas não são revisadas porque essas linhas não entram.

## Perguntas de erro e borda ainda abertas

A massa autorizada cobre o caso a seguir? Desligar a escrita no piloto mantém baixas existentes disponíveis em leitura segura. Conferir com quem opera a etapa.

## Itens bloqueantes

Bloquear a entrega se a contagem de proposta, pagamento, proprietário, vínculo ou permissão mudar, ou se o relatório de despesa ainda ler `expense`.

## O que pode seguir mesmo com lacunas

Preparação de massa sintética, revisão do contrato e desenho de testes independentes da decisão. Consultar [decisões pendentes](../../../../../eventhub-financial-feature/00-visao-geral/decisoes-pendentes.md).
