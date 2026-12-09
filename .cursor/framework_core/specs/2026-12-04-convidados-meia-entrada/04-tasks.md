# Tasks — Convidados que pagam meia na locação

## Ordem macro

`T-01` fecha conta, coluna e contrato. `T-02` só começa com esse contrato. `T-03` percorre o fluxo com as duas prontas.

## Tasks

### T-01 - Aplicar a meia na cotação e na persistência

- objetivo: a locação e a hora extra usam inteira mais metade da meia, e a quantidade grava na proposta e na opção
- cobre requisitos: `R-02`, `R-03`, `R-04`, `R-05`, `R-08`
- depende de: review da spec
- pode rodar em paralelo com: nenhuma
- reusa: `calcProposalAmounts`, `supportsGuestExemption`, schemas e use cases da isenção
- prompt recomendado: `normal`
- estrategia de teste: Vitest em `proposal-amounts` e nos use cases de quote, create, update, recalculate e opções; `npx prisma validate`
- cenarios obrigatorios:
  - 80 convidados, 70 isentos, 4 meia, unitário 100: base 800
  - meia zero reproduz o preço do caso só com isentos
  - soma acima do total, número quebrado e modalidade sem suporte respondem 400
  - serviço por pessoa continua no total de convidados
  - piso e desconto permanecem na etapa atual; total manual vence
  - recálculo público ignora meia do corpo e, no clamp, reduz a meia antes dos isentos
  - opção sem a chave lê zero
- definition of done:
  - migration Prisma `halfGuestCount INT NOT NULL DEFAULT 0` no repositório, sem deploy na `main`
  - `payingGuestCount` da cotação segue `convidados − isentos` e a resposta inclui `halfGuestCount`
  - `project/api-endpoints.md#Ajustes de orçamento e opções` e `topics/pricing-and-proposal-calculation.md#Pipeline atual` descrevem a meia
  - Vitest dos cenários acima verde

#### Context Pack

- frente principal: cálculo e contrato da locação
- superficie sensivel: sim (preço); sem auth nova
- risco principal: hora extra ou opção antiga divergirem da base
- repos tocados: `art56_server_v3`
- fora de escopo desta task: tela, formulário público, deploy PlanetScale na `main`
- prova minima desta task: o teste 80 / 70 / 4 produz base 800 e o corpo público com meia não altera a quantidade salva
- criterio de escalada: percentual diferente de 50%, meia em diária ou DDL na `main` sem aprovação nomeada
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `framework-libs/database/skills/writing-zero-downtime-migrations.md#1. Classificar a mudanca`
- documentos obrigatorios: `03-design.md#Falhas, casos de borda e invariantes`, `topics/pricing-and-proposal-calculation.md#Pipeline atual`, `project/api-endpoints.md#Ajustes de orçamento e opções`, `project/planetscale.md`
- caminhos candidatos: `art56_server_v3/src/functions/proposal-amounts.ts`, `art56_server_v3/src/use-cases/proposal/quote-proposal/use-case-quote-proposal.ts`, `art56_server_v3/src/use-cases/proposal/recalculate-public-proposal/use-case-recalculate-public-proposal.ts`
- palavras-chave ou simbolos de busca: `exemptGuestCount`, `payingGuestCount`, `supportsGuestExemption`, `halfGuestCount`
- testes provaveis: `art56_server_v3/src/functions/proposal-amounts.spec.ts`
- nao ler por padrao: `01-spec.md` inteiro, `security`, tela do dashboard

### T-02 - Campo no painel e leitura da meia

- objetivo: o painel edita **Convidados meia** e o link mostra a meia quando ela é maior que zero
- cobre requisitos: `R-01`, `R-06`, `R-07`
- depende de: `T-01`
- pode rodar em paralelo com: nenhuma
- reusa: `GuestExemptionField`, formulários por pessoa, `ProposalView`, `PublishedProposalOptions`
- prompt recomendado: `normal`
- estrategia de teste: Vitest do campo e do texto de ajuda; build do dashboard
- cenarios obrigatorios:
  - o campo aparece só em `PER_PERSON` e `PER_PERSON_HOUR`, ao lado dos isentos
  - soma acima do total mostra erro no campo e o submit não segue
  - meia zero mantém o texto atual de pagantes
  - meia maior que zero mostra "inteira · meia · isentos" no painel e no link
  - reabrir a proposta devolve a quantidade
  - falha de cotação não apaga o que foi digitado
- definition of done:
  - criação, edição e opções enviam `halfGuestCount`
  - divisor da referência por pagante no link é inteira + meia / 2
  - testes do campo verdes e `npm run build` do dashboard ok

#### Context Pack

- frente principal: formulário de orçamento por pessoa no painel e leitura no link
- superficie sensivel: sim (exibição do preço)
- risco principal: o texto novo aparecer também quando a meia é zero
- repos tocados: `eventhub-vista-dashboard`
- fora de escopo desta task: fórmula no backend, formulário público, schema
- prova minima desta task: com 4 de meia o texto mostra "6 inteira · 4 meia · 70 isentos"; com meia zero o texto de pagantes permanece
- criterio de escalada: o campo precisar existir no formulário público
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Contratos e dados`
- libs obrigatorias: `framework-libs/design/rules/06_forms_and_input_ux.md#Validacao`
- documentos obrigatorios: `03-design.md#Reuso previsto`, `project/frontend-map.md#Rotas`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/proposal/GuestExemptionField.tsx`, `eventhub-vista-dashboard/src/components/proposal/forms/PerPersonProposalForm.tsx`, `eventhub-vista-dashboard/src/pages/ProposalView.tsx`, `eventhub-vista-dashboard/src/lib/proposal-quote-input.ts`
- palavras-chave ou simbolos de busca: `GuestExemptionField`, `exemptGuestCount`, `pagantes na locação`
- testes provaveis: teste do `GuestExemptionField` ou do par de campos
- nao ler por padrao: `01-spec.md` inteiro, `security`, use cases de pagamento

### T-03 - Verificar o fluxo no navegador

- objetivo: o exemplo 80 / 70 / 4 fecha no painel, na reabertura e no link
- cobre requisitos: `R-01` a `R-08`
- depende de: `T-01`, `T-02`
- pode rodar em paralelo com: nenhuma
- reusa: formulário por pessoa e a página pública já usados pela isenção
- prompt recomendado: `smart`
- estrategia de teste: percorrer o fluxo no navegador com a API local; não gravar em produção
- cenarios obrigatorios:
  - 80 convidados, 70 isentos, 4 meia: estimativa da locação igual à cotação (6 inteiras + 4 metades)
  - subir a meia até a soma passar de 80 mostra erro e não salva
  - salvar, reabrir e ver 4 no campo
  - link mostra a linha com meia e não oferece o campo para editar
- definition of done:
  - os quatro cenários anotados na entrega, com o que foi visto
  - se o preço ou o texto divergirem, corrigir e repetir o cenário

#### Context Pack

- frente principal: criação no painel e leitura no link
- superficie sensivel: sim (preço exibido)
- risco principal: provar contra o banco de produção ou gravar orçamento real
- repos tocados: `eventhub-vista-dashboard`, `art56_server_v3`
- fora de escopo desta task: deploy, formulário público, mudança de fórmula
- prova minima desta task: no navegador, 4 de meia geram a cotação de 6 inteiras + 4 metades, o erro bloqueia a soma acima de 80 e o link mostra a meia
- criterio de escalada: a prova exigir a `main` do PlanetScale
- nivel de autonomia: `L2`

#### Minimal Read Set

- ler primeiro: `03-design.md#Estrategia de validacao`
- libs obrigatorias: nenhuma além do que `T-01` e `T-02` já usaram
- documentos obrigatorios: `01-spec.md#Criterios de aceite`, `03-design.md#Contratos e dados`
- caminhos candidatos: `eventhub-vista-dashboard/src/components/proposal/forms/PerPersonProposalForm.tsx`, `eventhub-vista-dashboard/src/pages/ProposalView.tsx`
- palavras-chave ou simbolos de busca: `Convidados meia`, `halfGuestCount`
- testes provaveis: os Vitest de `T-01` e `T-02` como rede, mais o passe no navegador
- nao ler por padrao: `security`, specs de desconto e de preço negociado
