# Design — Sugestões editáveis do print

## Extração

Reutilizar `suggestPrintFields` e os caminhos atuais para texto rotulado e livre. Manter a grafia original do nome e usar texto normalizado para reconhecer rótulos e padrões. Usar ordem, posição e proximidade dos blocos para associar continuação e nome ao mesmo trecho da resposta. Isolar exemplos e rótulos vazios antes de acumular candidatos. Dar preferência à resposta rotulada nesse trecho e deduplicar valores equivalentes. Quando houver alternativas reais, conservar valores e motivo da dúvida no resultado interno. Reaproveitar a normalização de horários e os mapeamentos atuais de categoria e origem.

## Revisão e aplicação

Manter `PrintImport`, `reviewPrint`, `PrintReviewView` e `applyReviewPatch`. Acrescentar nome ao snapshot, à revisão e ao patch dos dois formulários. Usar os controles existentes para edição e um controle acessível de escolha para alternativas. Os rótulos e avisos devem funcionar com teclado e ter texto além da cor. Separar valor exibido de valor elegível para aplicação. Alternativas sem escolha e data sem ano ficam fora do patch. O botão aplica os demais valores válidos após confirmação. Uma edição explícita incompatível recebe erro no campo. Preservar o estado de campos digitados manualmente e validar o conjunto final de horários.

## Fronteiras, verificação e liberação

- Arquitetura e dados — ampliação do contrato TypeScript interno. Reusar o campo de nome e os contratos de gravação.
- Design — seguir os controles existentes e as regras de estados e formulários da lib `design`.
- Segurança — processamento local e transitório. Usar dados fictícios em testes e omitir texto, imagem, telefone e nome dos logs.
- Observabilidade — conferir os resultados pelos testes e pela sessão de validação. Registrar falhas por etapa em evidência de teste.
- Concorrência — reaproveitar o ciclo de captura e revisão existente. Iniciar uma nova revisão sem edições da captura anterior.
- Validação e rollback — testar extração, patch e tela nos dois modos, com fixtures sintéticas e imagens anonimizadas. A publicação segue o frontend e o rollback usa a versão anterior do painel.
- Referências — [fluxo de orçamento por print](../../flows/orcamento-por-print-whatsapp.md), [D-06 sobre horário civil](../../project/project-decisions.md#d-06-datas-de-evento-com-semantica-wall-clock) e índices locais de `react`, `design`, `security` e `observability`.
