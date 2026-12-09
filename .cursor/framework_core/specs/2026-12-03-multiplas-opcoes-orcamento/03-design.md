# Design — Várias opções no mesmo orçamento

## Contrato e persistência

Manter `Proposal` como referência comercial, com opções filhas e versões publicadas imutáveis com snapshots de período wall-clock, convidados, serviços e valores. Propor persistência aditiva com identidade de opção estável, posição, vínculo ao orçamento, revisão publicada e referência à escolha (versão + opção). Atualizações de rascunho verificam revisão para evitar sobrescrever sessões concorrentes. Publicação e escolha usam transação e escrita condicional. Conservar referências legadas e tratar propostas sem opções como fluxo legado. Antes de fechar, materializar os dados escolhidos na proposta usada por agenda, contratos e cobrança, atomicamente com a transição aplicável. Bloquear fechamento com opção desatualizada. Atualizar `project/api-endpoints.md` na execução e registrar decisão estrutural em ADR antes de persistir. Aprovar mecanismo da confirmação pública e modelar escopo por espaço, proposta e versão. O identificador público compartilhável permite leitura da versão publicada. Separar autorização da confirmação e testar links encaminhados, referência cruzada, enumeração e repetição.

Manter revisão de rascunho e versão publicada distintas. Especificar erros de versão obsoleta, acesso negado e proposta encerrada. O fechamento valida a versão escolhida no backend.

## Interfaces

Reusar `VenueBudgets`, formulários por evento e pernoite, `ProposalEdit` e `ProposalView`. Rascunho do editor conserva a opção aberta e a lista de opções com nome, data e valor. Cada cartão público mostra somente as diferenças relevantes, com detalhes sob demanda e ação de confirmação. Preservar identidade visual do espaço, contraste, rótulos e foco visível. Depois de confirmar, retornar à opção escolhida e anunciar o estado. WhatsApp permanece como contato secundário. Trocar **Alterar orçamento** por **Pedir ajuste** nos links com várias opções, sem permitir recálculo direto que altere um snapshot publicado.

Usar componentes atuais, foco visível e erros relacionados ao campo. Enquanto houver preço desatualizado, sinalizar recálculo e bloquear publicação de composição incompleta.

## Passada transversal

| Frente | Consequência |
|---|---|
| Arquitetura | Nova fronteira entre rascunho, publicação e escolha. Registrar ADR no T-01. |
| Dados | Migração aditiva no PlanetScale. Preservar propostas antigas e testar os dois formatos. |
| Interface | Reusar o sistema visual do painel e a marca do espaço no link. |
| Operação | Acompanhar erros de cotação, validação, publicação e conflitos, sem registrar contatos, links ou preços negociados. |
| Segurança | Autorizar alterações no backend pelo espaço da proposta. Revisar allowlist e incluir testes negativos em novas rotas públicas. |
| Consistência | Persistir composição e dados comerciais atomicamente, com controle de revisão e confirmação idempotente. |

## Provas e rollout

Validar opção única e três ou mais opções, cópia e isolamento, rascunho oculto, falha de publicação, diffs após republicação, escolha repetida, concorrência, versão desatualizada, link compartilhado, fechamento com snapshot, agenda, contratos, pagamentos e relatórios. Provar em desktop e celular que editar ou comparar muitas opções mantém o caminho de escolha acessível.

Aplicar schema aditivo por deploy request conforme a operação da repo. Publicar API retrocompatível antes do painel. Reverter primeiro o painel dependente do novo contrato e preservar os dados gravados. Atualizar `project/api-endpoints.md` e o topic de preços na execução.
