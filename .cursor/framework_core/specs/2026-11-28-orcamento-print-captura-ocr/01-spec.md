# Spec — Captura do print e OCR local

## Problema

O pedido recebido no WhatsApp é transcrito manualmente para o orçamento. Esta fase resolve a parte de captura do print e ocr local.

## Objetivos

Ler imagens coladas ou selecionadas, em português, dentro do navegador.

## Fora de escopo

Integração com WhatsApp, processamento remoto de imagem, alteração do cálculo de preços e mudança nos contratos de criação.

## User stories ou cenarios principais

Quem cria um orçamento interno consegue usar a etapa desta fase e voltar ao preenchimento manual em caso de dúvida ou falha.

## Criterios de aceite

- `R-01`: Aceitar Ctrl+V na área de importação e seleção de PNG/JPEG. Colar texto em campos continua funcionando.
- `R-02`: Validar formato real, decodificação e dimensões. Processar com Tesseract.js em worker local, com idioma português e posição dos blocos de texto.
- `R-03`: Exibir progresso, resultado vazio e erro recuperável. Limpar imagem e texto temporários ao cancelar, substituir ou fechar. Nenhum print sai do navegador.

## Requisitos implicitos esperados

Usar o acesso atual ao painel. Conservar os dados extraídos em memória local até a revisão. Evitar conteúdo pessoal em logs e manter a edição manual disponível.

## Casos de erro e borda obrigatorios

- Build de produção carrega worker e idioma em mesma origem. Imagem sintética em português retorna texto e coordenadas.
- Colagem, seletor, cancelamento, arquivo inválido e troca rápida conferidos. Upload e logs de conteúdo ausentes.

## Impacto esperado

Ler imagens coladas ou selecionadas, em português, dentro do navegador.

## Areas impactadas

Componente de importação e leitor OCR novos no frontend; `vite.config.ts` e `package.json` para integração dos assets.

## Restricoes e cuidados

Manter a criação voluntária e a validação atual. Nos testes, usar dados fictícios ou anonimizados.

## Dependencias

Nenhuma fase anterior.

## Mapeamento leve requisito -> task -> prova

- R-02 → `T-01` → Build de produção carrega worker e idioma em mesma origem. Imagem sintética em português retorna texto e coordenadas.
- R-01, R-03 → `T-02` → Colagem, seletor, cancelamento, arquivo inválido e troca rápida conferidos. Upload e logs de conteúdo ausentes.

## Perguntas em aberto

Ver [Clarify](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `nao se aplica`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
