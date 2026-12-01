# Design — Revisão e aplicação no modal

## Visao geral da solucao

Em `VenueBudgets.tsx`, a modalidade do espaço escolhe `PerPersonProposalForm` ou `PerDayProposalForm`. Adicionar a mesma interface de importação aos dois formulários. Mostrar campo, sugestão e motivo para pendências. Oferecer “Aplicar sugestões” e cancelamento. Aplicar via React Hook Form, respeitando edição feita enquanto o OCR rodava: conferir os valores e dirtyFields no momento de aplicar. Para campos com default operacional, como tipo e origem, mostrar proposta de mudança explícita na revisão, mesmo sem edição anterior. Não alterar tipo de proposta automaticamente.

| Sugestão | Por pessoa | Por diária |
|---|---|---|
| Data completa | `date` | `startDay` e `endDay` só quando houver datas explicitamente compatíveis com a modalidade; data isolada pode sugerir início, com fim manual |
| Horários | `startHour` e `endHour` conforme opções e duração atuais | Mesmos campos; schema aceita 07:00 a 22:00, logo 23:00 do exemplo exige revisão |
| Quantidade | `guestNumber` como string, sujeito à capacidade | `guestNumber` como string, exibido como hóspedes |
| Categoria | `eventCategory` se o tipo for `EVENT` | Mesma regra |
| Contato e origem | `whatsapp` e `trafficSource` conforme a validação atual | Mesmos campos |

A data 16/12 sem ano aparece na revisão e só chega ao campo de data após escolha do ano. Usar a convenção wall-clock. Aplicar o conjunto aceito com atualização e validação no formulário; deixar `buildQuoteInput` e `useProposalQuote` reagirem aos campos válidos por pessoa e preservar serviços obrigatórios. O submit continua em `createProposalPerPerson` ou `createProposalPerDay`. A consulta normal de estimativa pode enviar os campos previstos pelo contrato existente, sem imagem ou texto bruto.

## Componentes e modulos impactados

`src/pages/VenueBudgets.tsx`, `src/components/proposal/forms/PerPersonProposalForm.tsx`, `PerDayProposalForm.tsx` e `src/lib/proposal-quote-input.ts`.

## Reuso previsto

React Hook Form, Zod, store de propostas, serviços obrigatórios e estimativa existente.

## Contratos e dados

O contrato local descrito acima é interno ao frontend. Os DTOs de criação e estimativa permanecem os atuais. O material bruto deve ser descartado ao encerrar a importação.

## Falhas, casos de borda e invariantes

- Duas modalidades, navegação por teclado, foco contido, progresso acessível e valores manuais preservados.
- Data sem ano, diária com 23h, EVENT versus outros tipos, capacidade, estimativa existente e único POST de criação após salvar.

## Decisoes arquiteturais importantes

- architecture: sem mudança de topologia. OCR executado em worker do navegador.
- database: sem mudança de persistência ou migration.
- design: seguir os componentes, estados e acessibilidade do painel.
- observability: medir resultado e tempo na validação com amostras sintéticas ou anonimizadas.
- security: PII em memória local, sem envio do print e sem logs de conteúdo.
- patterns/06: preservar o ciclo de vida da leitura e evitar aplicação de resultados de execução anterior.

## Riscos e mitigacoes

Sobrescrever preenchimento manual, aplicar horário inválido ou confundir categoria do evento com modalidade/tipo. Preservar a operação manual sempre que faltar evidência.

## Rollout, observabilidade e rollback

Liberar a interface após a fase 4. Registrar as evidências de teste e reverter a entrada de importação se a regressão atingir o fluxo de orçamento.

## Estrategia de validacao

- R-01 → `T-01` → Duas modalidades, navegação por teclado, foco contido, progresso acessível e valores manuais preservados.
- R-02, R-03 → `T-02` → Data sem ano, diária com 23h, EVENT versus outros tipos, capacidade, estimativa existente e único POST de criação após salvar.
