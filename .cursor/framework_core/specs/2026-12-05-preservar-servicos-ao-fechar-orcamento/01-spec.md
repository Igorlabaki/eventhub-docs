# Spec — preservar os servicos ao fechar o orcamento

## Problema

O quadro "Aderencia dos servicos adicionais" de 2026 mostra Limpeza em 2 de 44 orcamentos aprovados, Recepcionista em 1 e Seguranca em 1, todas "sem valor registrado". Limpeza e obrigatoria a partir de 1 convidado e os eventos tiveram o servico. A linha some porque `proposalRepository.update`, chamado sem `serviceIds`, trata a lista como vazia e apaga `proposalService` ao marcar `approved` ou ao gravar `amountPaid`.

## Objetivos

- Fechar evento, estadia, producao ou permuta, excluir o agendamento e criar, editar ou excluir pagamento preservam as linhas de servico.
- Orcamento que perdeu a linha e ainda tem copia na opcao volta a ter essa linha, com preco, quantidade e cortesia da copia.
- A adesao passa a contar esses orcamentos sem mudar a formula do quadro.

## Fora de escopo

- Mudar a formula de adesao, o card ou qualquer tela.
- Schema, migration ou indice novo.
- Inventar Limpeza, Recepcionista ou Seguranca quando nao existe copia da opcao nem linha gravada.
- Alterar `approved`, `amountPaid`, `totalAmount` ou o catalogo de servicos ao repor.
- Regravar uma linha que ja tem `amount`.
- Escolher entre varias opcoes publicadas quando nenhuma foi selecionada.

## User stories ou cenarios principais

- Ao agendar o evento de um orcamento que tem Limpeza, a linha continua no orcamento e o quadro conta esse evento.
- Ao lancar um pagamento, o valor pago muda e os servicos ficam.
- Um orcamento ja aprovado, sem as linhas, recupera os servicos da opcao que o cliente escolheu.
- Um orcamento aprovado sem opcao publicada permanece sem servico e aparece na lista de pulados.

## Criterios de aceite

- `R-01`: `update` sem `serviceIds` e sem `serviceLines` nao cria, nao altera e nao apaga `proposalService`, e ainda grava os outros campos enviados (`approved`, `amountPaid`).
- `R-02`: `updateServices` sem `serviceIds` e sem `serviceLines` tambem nao mexe nas linhas.
- `R-03`: `serviceIds` enviado, inclusive `[]`, sincroniza a lista: o array vazio remove todas; cada id presente permanece ou entra; id ausente sai.
- `R-04`: `serviceLines` enviado substitui a lista inteira e grava `amount`, quantidade, cortesia e preco da linha.
- `R-05`: agendar evento, producao, permuta ou estadia, excluir o agendamento e criar, editar ou excluir pagamento continuam atualizando so o campo que ja atualizavam.
- `R-06`: a adesao segue `propostas distintas com o servico / aprovadas com startDate no ano`; linha sem `amount` conta e o card mostra "sem valor registrado".
- `R-07`: a reposicao insere so servico que esta na copia e nao esta no orcamento; nao remove servico que ja esta; nao muda `approved`, `amountPaid` nem `totalAmount`.
- `R-08`: a copia e a opcao selecionada (aceite da revisao atual, senao a publicada com esse id); sem selecao, a publicada unica; varias publicadas sem selecao, ou nenhuma opcao, nao geram linha.
- `R-09`: rodar a reposicao de novo nao cria segunda linha do mesmo `serviceId`.
- `R-10`: linha ja existente do mesmo `serviceId` com `amount` nulo, e copia com `amount` numerico, recebe `amount`, `unitPrice`, `quantity`, `pricingType` e `courtesyQuantity` da copia, sem segunda linha.
- `R-11`: `serviceId` que nao existe no catalogo do espaco nao e inserido e entra nos pulados.
- `R-12`: antes da aprovacao nomeada a saida da reposicao e um plano seco (orcamentos, linhas a inserir, linhas a completar, pulados); a `main` so recebe escrita depois dessa aprovacao.

## Requisitos implicitos esperados

- auth, autorizacao ou ownership: nao ha rota nova; a reposicao nao e endpoint HTTP.
- erros e mensagens esperadas: orcamento sem copia e pulado, nao aborta o lote.
- observabilidade minima: o plano seco informa contagens; nao ha metrica nem alerta novo. O quadro de aderencia e o sinal depois da escrita.
- concorrencia, idempotencia ou retry: `R-09` e `R-10`. Nao ha fila nem retry. Cada orcamento e uma escrita atomica.
- rollout, fallback ou degradacao: primeiro o `update` para de apagar; a reposicao vem depois e pode ser adiada sem reverter o conserto.

## Casos de erro e borda obrigatorios

- `serviceIds` ausente contra `serviceIds: []`: ausencia preserva; array vazio limpa.
- Linha antiga sem `amount` e sem copia: continua na adesao como "sem valor registrado".
- Cliente confirma a opcao (regrava os servicos) e o evento e agendado em seguida: a segunda gravacao nao apaga o que a confirmacao acabou de criar.
- Orcamento com alguns servicos e copia com outros: entram so os ausentes; os que ja estao ficam.
- Copia com duas linhas do mesmo `serviceId` e orcamento sem nenhuma: as duas entram; se ja existe uma, esse `serviceId` nao ganha outra.
- `serviceId` apagado do catalogo: pulado (`R-11`).
- Pagamento em orcamento ainda nao aprovado: `amountPaid` muda e os servicos ficam.

## Impacto esperado

Os proximos fechamentos e pagamentos deixam de zerar a adesao. Os aprovados que ainda tem copia da opcao voltam a contar no quadro. Quem nao tem copia continua de fora, listado e nao inventado.

## Areas impactadas

- `art56_server_v3`: `proposalRepository.update` e `updateServices`; funcoes puras do plano de sync e da reposicao; leitura de `proposal_option_set` e `proposal_option_acceptance`.
- Agenda e pagamento so como chamadores que ja existem; o contrato deles nao ganha `serviceIds`.
- Topic `reports-and-kpis.md`: uma frase de que update parcial nao apaga servico.
- Frontend: nenhum.

## Restricoes e cuidados

- `relationMode = "prisma"` e FKs desligadas no banco: nao inserir `serviceId` fora do catalogo.
- Nao ha `@@unique(proposalId, serviceId)`; a idempotencia e da funcao, nao de constraint.
- Dinheiro da linha recuperada vem da copia, nao do preco atual do catalogo.
- Extrato de 28/11 e o print de 05/12 nao sao o mesmo instante.

## Dependencias

- `T-02` depende de `T-01` estar no codigo, para a reposicao nao ser apagada no proximo pagamento.
- `T-03` depende de `T-02` e de aprovacao nomeada para escrever na `main`.

## Mapeamento leve requisito -> task -> prova

- `R-01`, `R-02`, `R-03`, `R-04`, `R-05` -> `T-01` -> unitario
- `R-06` -> `T-01` -> o spec de adesao que ja existe continua verde, sem mudanca de formula
- `R-07`, `R-08`, `R-09`, `R-10`, `R-11` -> `T-02` -> unitario
- `R-12` -> `T-03` -> plano seco; escrita na `main` so com aprovacao nomeada

## Perguntas em aberto

Registradas com premissa em `02-clarify.md`. Nenhuma bloqueia `T-01` nem `T-02`.

## Base documental

- `task-requests/preservar-servicos-ao-fechar-orcamento-request.md`
- `topics/reports-and-kpis.md` (adesao)
- `topics/data-and-migrations.md` (escrita na `main`)
- `framework-libs/patterns/rules/06_senior_engineering_concepts.md` (idempotencia)
- codigo lido: `proposal-in-prisma-repository.ts#update`, `create-data-event`, pagamentos, `confirmPublicProposalOption`, `report-service-adherence.ts`

## Operacao

- tipo: `spec`
- proxima task: nenhuma
- execucao recomendada: `normal`
- repo-local: `nao se aplica`
- review pre-implementacao: `nao feita; o lote rodou a pedido`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
