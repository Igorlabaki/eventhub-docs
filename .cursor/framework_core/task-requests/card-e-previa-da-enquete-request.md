# Card e prévia da enquete no orçamento

## Objetivo

Integrar a enquete à lista pública de opções do orçamento e permitir que o responsável veja como a votação aparecerá para os convidados antes de criar a enquete.

## Contexto

- Frente `frontend` no repositório `eventhub-vista-dashboard`.
- A tela de referência é **Opções para seu evento**. O botão solto acima das opções tem baixo contraste no tema escuro do espaço.
- Reusar os componentes e estilos de `ProposalView`, `ProposalOptionPollManager`, `ProposalOptionPoll` e `ProposalEventCard`. Consultar a [spec da enquete](../specs/2026-12-05-enquete-de-opcoes-do-evento/01-spec.md).

## Critérios de aceite

- Substituir o botão solto por um card acima da lista de opções. Usar o título **Enquete do evento** e o subtítulo **Envie uma votação ao grupo para ajudar a escolher a opção do evento.**
- Integrar o card à identidade visual do orçamento. Conferir contraste de texto, botão e foco em espaços com temas claros e escuros, no celular e no desktop.
- Usar **Criar enquete** quando a criação estiver disponível e **Ver enquete** quando já houver uma enquete para consultar, preservando as regras atuais de exibição.
- Oferecer **Prévia da votação** no fluxo de criação. Mostrar a pergunta, as alternativas selecionadas, o prazo quando informado e os preços conforme a configuração **Com preços** ou **Sem preços**.
- Reusar a apresentação da página de votação na prévia. Ao voltar para o formulário, preservar a configuração feita. Abrir a prévia não cria enquete, não gera link e não registra voto.

## Validação

Conferir o card e a prévia em celular e desktop com pelo menos duas opções publicadas. Alternar a exibição de preços, alterar a pergunta e verificar se a prévia acompanha a configuração antes de criar e compartilhar.
