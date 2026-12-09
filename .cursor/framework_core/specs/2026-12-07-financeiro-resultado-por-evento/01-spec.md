# Resultado financeiro por evento

## Problema

Valores de proposta, datas, pagamentos e compras têm granularidades diferentes.

## Objetivos

Explicar contratado, recebido, aberto e margem por proposta confirmada.

## Fora de escopo

Repasses, reconhecimento fiscal definitivo e emissão de cobrança.

## User stories ou cenarios principais

- Vincular custos realizados ao previsto. Uma compra de 1000 dividida em três mantém soma exata com empate estável.
- Registrar entrega, recebimentos e devoluções. Proposta com duas datas mantém um contratado e um saldo a receber.
- Explicar o financeiro da proposta. Usuário autorizado chega à origem de cada valor.
- Reconciliar proposta de teste. A proposta de homologação mantém contratado e recebido separados.

## Criterios de aceite

- `R-01` Uma compra de 1000 dividida em três mantém soma exata com empate estável
- `R-02` Custo previsto vinculado entra no real via despesa reconhecida uma única vez
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Proposta com duas datas mantém um contratado e um saldo a receber
- `R-05` Reembolso confirmado reduz recebimentos e preserva custo já incorrido
- `R-06` Usuário autorizado chega à origem de cada valor
- `R-07` Se houver recebimento parcial ou informação ausente, a interface explica saldo e cobertura
- `R-08` A proposta de homologação mantém contratado e recebido separados
- `R-09` Usuário sem acesso a uma origem privada não a lê pelo novo relatório
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar diferenças entre Payment, espelho e agregado legado.

## Casos de erro e borda obrigatorios

- Custo previsto vinculado entra no real via despesa reconhecida uma única vez. Prova em `T-01`.
- Reembolso confirmado reduz recebimentos e preserva custo já incorrido. Prova em `T-02`.
- Se houver recebimento parcial ou informação ausente, a interface explica saldo e cobertura. Prova em `T-03`.
- Usuário sem acesso a uma origem privada não a lê pelo novo relatório. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Despesas utilizáveis, parciais e modelos de saldo reconciliados. Referência: [fase 2](../2026-12-07-financeiro-series-parcelas-fornecedores/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → CT9, base zero e duas compras consumindo o mesmo plano.
- `R-02` → `T-01` → CT9, base zero e duas compras consumindo o mesmo plano.
- `R-03` → `T-01` → CT9, base zero e duas compras consumindo o mesmo plano.
- `R-04` → `T-02` → CT13, alteração de Payment, valor bruto e líquido, replay.
- `R-05` → `T-02` → CT13, alteração de Payment, valor bruto e líquido, replay.
- `R-06` → `T-03` → Vitest e jornada com uma remarcação e duas datas.
- `R-07` → `T-03` → Vitest e jornada com uma remarcação e duas datas.
- `R-08` → `T-04` → Integração API/painel, ISO e regressão de proposta.
- `R-09` → `T-04` → Integração API/painel, ISO e regressão de proposta.
- `R-10` → `T-04` → Integração API/painel, ISO e regressão de proposta.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 3](../../../../../eventhub-financial-feature/16-implementacao/fase-03-eventos.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/pricing-and-proposal-calculation.md).

## Operacao

- tipo: `spec`
- proxima task: nenhuma nesta spec
- execucao recomendada: `normal`
- repo-local: `sim`
- review pre-implementacao: `pendente`
- proxima acao: `fw:review` da entrega de `T-01` a `T-04`
- entrada publica recomendada: `fw:review`
