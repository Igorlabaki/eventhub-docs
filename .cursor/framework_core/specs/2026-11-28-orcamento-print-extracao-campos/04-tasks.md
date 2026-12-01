# Tasks — Extração e validação das sugestões

## Ordem macro

`T-01` prepara a base da fase. `T-02` fecha a integração ou validação com base nessa entrega.

## Tasks

### T-01 - Extrair datas, horários e quantidade

- objetivo: Extrair datas, horários e quantidade.
- cobre requisitos: R-01, R-03
- depende de: [Captura do print e OCR local](../2026-11-28-orcamento-print-captura-ocr/00-overview.md)
- pode rodar em paralelo com: preparação das amostras da fase 4
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: unitário com blocos sintéticos
- cenarios obrigatorios: Casos com ano ausente, datas inválidas, quantidade em faixa, horários do chat e alternativas conflitantes.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Mensagens misturadas, múltiplos pedidos e datas alternativas aumentam a chance de falso positivo.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Casos com ano ausente, datas inválidas, quantidade em faixa, horários do chat e alternativas conflitantes.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: Parser novo em `src/lib/`; reusar `src/lib/event-category.ts`, `src/lib/whatsapp-mask.ts` e `src/types/proposal.ts`.
- palavras-chave ou simbolos de busca: EventCategory, TrafficSource, guestNumber
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.

### T-02 - Resolver categoria, WhatsApp e origem

- objetivo: Resolver categoria, WhatsApp e origem.
- cobre requisitos: R-02, R-03
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma task da fase
- reusa: código e contratos descritos no design.
- prompt recomendado: normal
- estrategia de teste: unitário com blocos sintéticos
- cenarios obrigatorios: Caso do briefing com telefone fictício, resposta de origem ausente, grupo, número duplicado e opções da pergunta.
- definition of done: requisitos cobertos, comportamento esperado verificado e evidência registrada no framework.

#### Context Pack

- frente principal: frontend
- superficie sensivel: imagem e dados pessoais temporários
- risco principal: Mensagens misturadas, múltiplos pedidos e datas alternativas aumentam a chance de falso positivo.
- repos tocados: `frontend` e `docs` para evidência
- fora de escopo desta task: alteração na API, banco ou formulário público
- prova minima desta task: Caso do briefing com telefone fictício, resposta de origem ausente, grupo, número duplicado e opções da pergunta.
- criterio de escalada: necessidade de enviar imagem, mudar persistência ou ampliar o fluxo para outro produto.
- nivel de autonomia: L2

#### Minimal Read Set

- ler primeiro: [Visão geral do design](03-design.md#visao-geral-da-solucao)
- libs obrigatorias: `react`, `security`
- documentos obrigatorios: [Design](03-design.md#falhas-casos-de-borda-e-invariantes)
- caminhos candidatos: Parser novo em `src/lib/`; reusar `src/lib/event-category.ts`, `src/lib/whatsapp-mask.ts` e `src/types/proposal.ts`.
- palavras-chave ou simbolos de busca: EventCategory, TrafficSource, guestNumber
- testes provaveis: testes da frente frontend e cenários obrigatórios da task.
- nao ler por padrao: backlog histórico e repositório backend inteiro.
