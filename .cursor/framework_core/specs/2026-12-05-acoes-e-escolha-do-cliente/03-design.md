# Design

## Apresentação e navegação

Reusar `ProposalView`, `RecalculateProposalDialog`, `UpdateProposalServicesDialog` e `PublicShareButton`. Na alternativa, inicializar os diálogos pela composição aberta. Exibir o contato com o mesmo texto do orçamento comum. O compartilhamento aponta para a entrada da lista. Manter as ações nas suas seções e **Escolher esta opção** junto à confirmação.

## Ajuste e cotação

Usar o snapshot publicado como ponto de partida. Manter alterações por proposta, opção e revisão na sessão da página. Reusar as funções de cálculo, serviços e wall-clock no backend. A cotação lê a alternativa vigente e aplica os ajustes permitidos, considerando cortesias, itens negociados, condições publicadas e regras do espaço. Informar claramente quais condições mudaram no recálculo. A implementação deve definir como encaminhar os insumos da cotação e garantir que preços publicados ou negociados só mudem conforme as regras aplicáveis.

## Escolha e painel

Na confirmação, validar credencial, revisão, vínculo da alternativa e composição analisada. Se a cotação mudou desde a conferência, devolver a nova composição e pedir uma nova confirmação. Em transação, registrar a escolha e a composição efetiva, materializar os dados na proposta base e preservar as travas de fechamento e a idempotência. No painel, reusar `ProposalOptionsOverview` para destacar a alternativa e projetar o resumo da composição confirmada, sob a permissão de valores. Expor ao painel apenas os campos necessários à conferência.

## Homologação

Comparar orçamento comum e alternativa em desktop e celular. Publicar três alternativas sintéticas, ajustar uma, voltar à lista, abrir outra, confirmar a primeira e conferir a Visão Geral. Repetir com publicação atualizada durante a confirmação e com credencial inválida.
