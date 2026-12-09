# ADR 0003 — Versões e escolha no orçamento

Data da decisão: 2026-12-04. Implementação local, homologação pendente.

`Proposal` é a referência comercial já usada por agenda, cobrança e relatórios. `ProposalOptionSet` guarda o rascunho com revisão e a última publicação com composição calculada no servidor. Um orçamento continua ocupando uma linha na lista.

A leitura do link retorna dados da publicação. O painel vê o código de confirmação ao publicar e o dono envia esse código pelo contato cadastrado do cliente. O backend guarda o hash. Uma publicação nova invalida o código anterior.

No refinamento, novas publicações usam link individual com credencial no fragmento. O painel oferece um link separado para consulta. A confirmação continua por POST explícito com a credencial no corpo. A troca ou revogação é autenticada e a escrita da escolha compara o hash vigente. Publicações anteriores podem receber o novo link por emissão no painel ou continuar com o código existente.

Confirmar uma opção registra um snapshot da escolha, valida a versão e copia a composição escolhida para `Proposal` em transação. O fechamento segue o fluxo da agenda. Republicar após uma escolha exige reabertura explícita.

As tabelas são aditivas. A compatibilidade com links antigos depende da ausência de publicação. Validar as escritas concorrentes e os fluxos de fechamento no banco de teste antes do rollout.
