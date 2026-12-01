# Design — Captura do print e OCR local

## Visao geral da solucao

Usar uma área focável com ação “Selecionar imagem” e suporte a paste via ClipboardEvent. Extrair o File de clipboardData.items; chamar preventDefault apenas ao aceitar imagem na área. O seletor cobre navegadores e dispositivos sem colagem de imagem.

Carregar Tesseract.js sob demanda com worker, WASM e dados do idioma hospedados junto ao frontend, fixados à versão usada e com licenças preservadas. Verificar compatibilidade com o build do Vite, CSP e caminhos em produção. Pedir saída estruturada de blocos para manter texto e coordenadas, incluindo dimensões da imagem. Contrato local: `{ width, height, blocks: [{ text, bounds: { x0, y0, x1, y1 } }] }`. A fase 2 consome esse contrato.

Limites iniciais propostos: 10 MB e 16 megapixels. Verificar a assinatura e ler as dimensões do cabeçalho antes de decodificar imagens grandes. Cancelar o worker ao fechar ou trocar o print e invalidar a execução anterior para descartar resultados atrasados. Revogar qualquer URL de preview e liberar referências. Usar textos de erro sem reproduzir o conteúdo da conversa.

## Componentes e modulos impactados

Componente de importação e leitor OCR novos no frontend; `vite.config.ts` e `package.json` para integração dos assets.

## Reuso previsto

React e componentes do painel para seleção de arquivo, foco e progresso.

## Contratos e dados

O contrato local é interno ao frontend: `{ width, height, blocks: [{ text, bounds: { x0, y0, x1, y1 } }] }`. Os DTOs de criação e estimativa permanecem os atuais. O material bruto deve ser descartado ao encerrar a importação.

## Falhas, casos de borda e invariantes

- Build de produção carrega worker e idioma em mesma origem. Imagem sintética em português retorna texto e coordenadas.
- Colagem, seletor, cancelamento, arquivo inválido e troca rápida conferidos. Upload e logs de conteúdo ausentes.

## Decisoes arquiteturais importantes

- architecture: sem mudança de topologia. OCR executado em worker do navegador.
- database: sem mudança de persistência ou migration.
- design: seguir os componentes, estados e acessibilidade do painel.
- observability: medir resultado e tempo na validação com amostras sintéticas ou anonimizadas.
- security: PII em memória local, sem envio do print e sem logs de conteúdo.
- patterns/06: cancelar e invalidar leitura anterior em substituição ou fechamento.

## Riscos e mitigacoes

Peso dos assets no primeiro uso e qualidade do OCR em imagens pequenas. Limites e desempenho serão medidos na fase 4. Preservar a operação manual sempre que faltar evidência.

## Rollout, observabilidade e rollback

Liberar a interface após a fase 4. Registrar as evidências de teste e reverter a entrada de importação se a regressão atingir o fluxo de orçamento.

## Estrategia de validacao

- R-02 → `T-01` → Build de produção carrega worker e idioma em mesma origem. Imagem sintética em português retorna texto e coordenadas.
- R-01, R-03 → `T-02` → Colagem, seletor, cancelamento, arquivo inválido e troca rápida conferidos. Upload e logs de conteúdo ausentes.
