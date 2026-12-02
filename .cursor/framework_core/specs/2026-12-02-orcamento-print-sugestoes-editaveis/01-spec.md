# Requisitos — Sugestões editáveis do print

## Escopo

Importação local no Novo Orçamento por dia e por pessoa. Reutiliza o OCR, o modal e os formulários atuais. API, banco, formulário público e motor de OCR ficam fora do escopo.

## Requisitos verificáveis

- **R-01** — Extrair o nome em `Nome: Isadora`, preservando grafia, acentos e nomes de uma palavra. Associar ao campo `completeClientName` após confirmação.
- **R-02** — Sugerir nome sem rótulo quando a linha vier junto de dados coerentes de um mesmo pedido. No exemplo livre, sugerir nome, `15:00–19:00`, Aniversário e 80 convidados.
- **R-03** — Associar a continuação de um valor ao rótulo no mesmo trecho da resposta. No roteiro, ler `pool party de final de ano da` seguido de `empresa` como Corporativo e `google` após o rótulo de origem como Google.
- **R-04** — Normalizar início `10` ou `10h` e fim `18h` em `10:00–18:00` e ler `Número estimado de convidados: 40`. Manter a leitura de intervalos livres como `15h as 19h`.
- **R-05** — Manter as opções `28/02` e `07/03` visíveis e selecionáveis. Pedir o ano para a opção escolhida ou para uma data única como `15/12`, quando ausente.
- **R-06** — Mostrar um candidato plausível em controle editável com indicação de conferência. Exibir conflitos com os valores disponíveis e permitir aplicar outros campos enquanto o conflito aguarda escolha.
- **R-07** — Ignorar questionário sem resposta, exemplos entre parênteses, saudações, horários da interface e mensagens paralelas sem relação com a solicitação. Ler WhatsApp do cabeçalho individual quando válido. Origem e WhatsApp ausentes ficam sem sugestão.
- **R-08** — Preservar campos já editados no formulário. Aplicar horas, datas, quantidade e categoria somente quando compatíveis com as validações do formulário e com o tipo selecionado. Um horário indisponível fica visível para ajuste.
- **R-09** — Manter imagem e texto bruto em memória local. Testes versionados usam dados fictícios e a conferência com imagem distingue falha de OCR de falha de interpretação.

## Rastreabilidade

- R-01 a R-07, extração — T-01, testes com blocos OCR sintéticos.
- R-01 e R-05 a R-08, interação — T-02, testes do modal e da aplicação.
- R-02 a R-09, fluxo completo — T-03, imagens anonimizadas e registro de resultados.

## Operacao

- tipo: `spec`
- proxima task: `T-03` para conferir o painel autenticado
- execucao recomendada: `normal`
- repo-local: `nao se aplica`
- review pre-implementacao: `pendente`
- proxima acao: `revisar entrega`
- entrada publica recomendada: `fw:review`
