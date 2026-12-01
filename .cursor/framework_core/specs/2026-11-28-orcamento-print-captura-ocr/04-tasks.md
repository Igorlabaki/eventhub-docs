# Tasks — Captura do print e OCR local

## Ordem macro

`T-01` prepara a base da fase. `T-02` fecha a integração ou validação com base nessa entrega.

## Tasks

### T-01 - Preparar OCR local

- objetivo: Preparar OCR local.
- cobre requisitos: R-02
- depende de: Nenhuma fase anterior
- pode rodar em paralelo com: preparação das amostras da fase 4
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: Vitest onde aplicável e verificação em navegador do comportamento integrado
- cenarios obrigatorios: Build de produção carrega worker e idioma em mesma origem. Imagem sintética em português retorna texto e coordenadas.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Peso dos assets no primeiro uso e qualidade do OCR em imagens pequenas. Limites e desempenho serão medidos na fase 4.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Build de produção carrega worker e idioma em mesma origem. Imagem sintética em português retorna texto e coordenadas.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`, `design`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: Componente de importação e leitor OCR novos no frontend; `vite.config.ts` e `package.json` para integração dos assets.
- palavras-chave ou simbolos de busca: Tesseract, ClipboardEvent, recognize
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.

### T-02 - Capturar imagem e controlar execução

- objetivo: Capturar imagem e controlar execução.
- cobre requisitos: R-01, R-03
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma task da fase
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: Vitest onde aplicável e verificação em navegador do comportamento integrado
- cenarios obrigatorios: Colagem, seletor, cancelamento, arquivo inválido e troca rápida conferidos. Upload e logs de conteúdo ausentes.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Peso dos assets no primeiro uso e qualidade do OCR em imagens pequenas. Limites e desempenho serão medidos na fase 4.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Colagem, seletor, cancelamento, arquivo inválido e troca rápida conferidos. Upload e logs de conteúdo ausentes.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`, `design`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: Componente de importação e leitor OCR novos no frontend; `vite.config.ts` e `package.json` para integração dos assets.
- palavras-chave ou simbolos de busca: Tesseract, ClipboardEvent, recognize
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.
