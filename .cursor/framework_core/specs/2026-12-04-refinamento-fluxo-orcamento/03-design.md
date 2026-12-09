# Design

## Editor e revisão

Reusar os pontos de entrada autenticados e os campos dos formulários por pessoa e diária, `ProposalEdit`, `ProposalOptionEditor` e os componentes de serviços e cotação. A criação segue na aba atual e usa o ID retornado pela API para continuar no editor. Preservar a entrada por edição para propostas existentes. A lista de alternativas permanece visível durante a edição, com cartões empilhados em telas estreitas. Campos de negociação aparecem agrupados. O resumo mostra locação, serviços, descontos e total, com estado de preço atualizado, calculando, pendente ou inválido.

Fluxo interno: **Dados do orçamento → Opções → Revisar → Publicar e compartilhar**. Salvar rascunho fica disponível em Opções. Na revisão, usar o mesmo componente de apresentação do cliente em modo de prévia e levar erros para a opção e o campo correspondente. Após publicar, mostrar o link público de consulta e a ação de envio da credencial vigente conforme a etapa de rollout.

## Preço, dados e contrato

`Proposal` permanece como registro comercial e `ProposalOptionSet` guarda rascunho, revisões e publicação. Representar o preço manual explicitamente na composição interna e inicializar a Opção 1 com os dados comerciais persistidos. Em propostas legadas sem origem de preço inequívoca, carregar o total existente para revisão explícita antes de recalcular. O servidor aplica o cálculo vigente e as regras de negociação, com composição reconciliada até o centavo entre revisão, publicação e fechamento. Usar a semântica wall-clock existente.

No contrato autenticado de opções, permitir persistir campos incompletos no rascunho, com validação estrutural e controle de revisão. Cotação ou validação comercial retorna situação por opção, com ID, campo e motivo quando aplicável. Na revisão e na publicação, validar todas as alternativas para o mesmo rascunho. Se a composição calculada mudar após a revisão, exigir nova conferência. O servidor publica o snapshot de forma atômica. Em conflito de revisão, conservar alterações locais, oferecer recarga e impedir sobrescrita silenciosa. Atualizar o catálogo da API e o tópico de cálculo durante a execução.

## Página pública e confirmação

Reusar `PublishedProposalOptions` para renderizar a mesma composição na prévia e no link. Mostrar período, convidados, total e diferenças comerciais nos cartões, com detalhes expansíveis de forma independente. Exibir estado inequívoco após confirmar.

Na evolução proposta para o ADR 0003, a equipe autorizada pode emitir ou regenerar um link individual pelo painel e enviá-lo no contato cadastrado. A credencial é opaca e o servidor guarda apenas o hash, condicionado à proposta e à revisão. Colocar a credencial no fragmento da URL e transferi-la ao corpo do POST somente na confirmação explícita. Remover o fragmento após capturá-lo e evitar persistência em armazenamento local, telemetria ou logs. A emissão, regeneração e revogação exigem autorização por espaço. Manter o código vigente para propostas legadas até nova emissão ou publicação, conforme o contrato de compatibilidade. Revogação e escolha usam escrita condicional e as proteções existentes de fechamento.

## Rollout e provas

Publicar API retrocompatível antes do painel dependente. Caso haja mudança de schema, usar migração aditiva. Homologar com dados sintéticos em ambiente de teste. Em reversão, retornar primeiro a interface sem apagar publicações ou rascunhos. Antes de ativar a gravação de rascunhos parciais, verificar que versões disponíveis da API conseguem abrir o formato ou ficam protegidas por versionamento do contrato. Validar as duas gerações de links e o impacto do formato novo no editor anterior.
