# Design — Validação e liberação

## Visao geral da solucao

Preparar conjunto de imagens sintéticas em português, incluindo o layout do exemplo com telefone fictício, recorte sem cabeçalho, tema escuro, imagem borrada, datas conflitantes, opções de origem na mensagem padrão e respostas longas. Definir esperado por campo antes de analisar. Separar testes do OCR dos do parser para identificar a causa de cada erro.

Executar `npm test`, `npm run lint` e `npm run build` no frontend. Provar em navegador autenticado: colar, anexar, cancelar, corrigir, aplicar e salvar em ambiente apropriado com dados de teste. Conferir rede em cache frio e quente, origem dos assets, ausência de upload e descarte ao fechar. Validar desktop e o seletor em mobile. Medir latência de ponta a ponta nas duas condições.

Critérios mínimos propostos para liberação: exemplo com os campos esperados e as pendências corretas, zero sugestão indevida nos cenários obrigatórios de ambiguidade e zero regressão crítica no fluxo manual. Registrar métricas de cobertura e latência no review. Definir limiar operacional adicional se os resultados exigirem ajuste. Usar o mecanismo de release já adotado no frontend; se houver regressão, remover a entrada de importação ou reverter o release.

## Componentes e modulos impactados

Testes Vitest do frontend, modal interno em `VenueBudgets.tsx` e evidências em `reviews/` da spec.

## Reuso previsto

Vitest, lint, build e fluxo de revisão do framework.

## Contratos e dados

O contrato local descrito acima é interno ao frontend. Os DTOs de criação e estimativa permanecem os atuais. O material bruto deve ser descartado ao encerrar a importação.

## Falhas, casos de borda e invariantes

- Matriz esperado versus observado, com latência e falhas por campo, sem números reais de clientes.
- Build, lint e testes; prova das duas modalidades, fallback manual, inspeção de rede e instrução de reversão.

## Decisoes arquiteturais importantes

- architecture: sem mudança de topologia. OCR executado em worker do navegador. A leitura entrega uma caixa por linha, para o cabeçalho não se misturar com a pergunta.
- database: sem mudança de persistência ou migration.
- design: seguir os componentes, estados e acessibilidade do painel.
- observability: medir resultado e tempo na validação com amostras sintéticas ou anonimizadas.
- security: PII em memória local, sem envio do print e sem logs de conteúdo.
- patterns/06: preservar o ciclo de vida da leitura e evitar aplicação de resultados de execução anterior.

## Riscos e mitigacoes

Precisão e latência ainda sem medição. Disponibilidade de ambiente autenticado de teste deve ser confirmada antes do aceite. Preservar a operação manual sempre que faltar evidência.

## Rollout, observabilidade e rollback

Liberar a interface após a fase 4. Registrar as evidências de teste e reverter a entrada de importação se a regressão atingir o fluxo de orçamento.

## Estrategia de validacao

- R-01, R-02 → `T-01` → Matriz esperado versus observado, com latência e falhas por campo, sem números reais de clientes.
- R-01, R-02, R-03 → `T-02` → Build, lint e testes; prova das duas modalidades, fallback manual, inspeção de rede e instrução de reversão.
