# Design

## Dados e autorização

Modelar uma enquete separada da escolha comercial, vinculada à proposta e à revisão publicada, com pergunta, opções, prazo, estado e configuração de visibilidade do preço. Guardar os dados das alternativas na revisão da enquete e incluir o total publicado na resposta pública somente quando autorizado pela configuração. A gerência usa autorização do responsável pelo orçamento, com capacidade limitada à proposta. O link do grupo usa um identificador opaco e permite consultar a enquete e votar. Separar essa autorização da credencial que confirma o orçamento. Garantir uma enquete ativa por proposta com controle transacional. Evoluir o schema por migração aditiva conforme a operação do projeto.

## Votação e resultado

Associar uma identidade aleatória por navegador e enquete. A implementação guarda essa identidade no armazenamento local da origem da página e a envia no corpo da requisição, porque painel e API usam origens distintas e a API atual usa CORS sem credenciais. No servidor, persistir só o hash. A chave de voto serve exclusivamente para registrar ou trocar o voto. Usar restrição única por enquete e identidade e uma operação de atualização atômica. Prazo e estado são avaliados pelo servidor. Atualizar a contagem a partir dos votos persistidos e aplicar limites de requisições para voto público. Republicar ou confirmar comercialmente torna a enquete encerrada e preserva o histórico. Contabilizar empate e zero votos.

## Interfaces

Na lista de opções, mostrar **Criar enquete** ou **Ver enquete** para o responsável autorizado. Na criação, oferecer **Com preços** e **Sem preços**. Reusar a composição e a marca dos cards, acrescentando o total de cada alternativa quando configurado. O grupo recebe a pergunta e as alternativas. Cada card registra o voto ao ser acionado e a tela destaca a escolha vigente. O responsável acessa contagens e ações de cópia e encerramento. A equipe continua acompanhando a decisão final na Visão Geral pelo destaque já existente.

## Homologação

Usar três opções sintéticas, duas sessões independentes e um orçamento de controle. Conferir voto, troca, contagem, empate, prazo, revogação do acesso de gerência após mudança de versão e ausência de efeitos no fechamento. Em seguida, confirmar uma opção pela ação comercial e conferir a Visão Geral.
