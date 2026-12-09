# Titulares, participações e reembolsos

## Problema

O vínculo atual do proprietário com o espaço não registra direitos e vigências financeiras.

## Objetivos

Manter percentuais, papéis e saldos individuais explicáveis.

## Fora de escopo

Extrato publicado, selo e distribuição definitiva.

## User stories ou cenarios principais

- Versionar participação e vínculo de acesso. Mudança de 50/50 para 70/30 altera apenas o segmento vigente.
- Registrar crédito, capital e ressarcimento. Despesa de 600 paga pelo titular e reembolso de 250 deixam crédito de 350.
- Exibir perfil e extrato preliminar. Operador vê a diferença entre ressarcimento, capital e adiantamento.
- Conferir trilha individual. Abertura, créditos, liquidações e saldo final fecham por rubrica.

## Criterios de aceite

- `R-01` Mudança de 50/50 para 70/30 altera apenas o segmento vigente
- `R-02` Titular vizinho ou revogado não obtém extrato ou dados bancários
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Despesa de 600 paga pelo titular e reembolso de 250 deixam crédito de 350
- `R-05` O custo é reconhecido uma vez e o banco só registra o ressarcimento próprio
- `R-06` Operador vê a diferença entre ressarcimento, capital e adiantamento
- `R-07` Configuração retroativa exige nova revisão e explica seu alcance
- `R-08` Abertura, créditos, liquidações e saldo final fecham por rubrica
- `R-09` Revogação mantém histórico e impede novas consultas pelo titular
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar sobreposição de vigência e diferenças de crédito individual.

## Casos de erro e borda obrigatorios

- Titular vizinho ou revogado não obtém extrato ou dados bancários. Prova em `T-01`.
- O custo é reconhecido uma vez e o banco só registra o ressarcimento próprio. Prova em `T-02`.
- Configuração retroativa exige nova revisão e explica seu alcance. Prova em `T-03`.
- Revogação mantém histórico e impede novas consultas pelo titular. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Recebimentos e custos por proposta estabilizados. Referência: [fase 3](../2026-12-07-financeiro-resultado-por-evento/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → CT3, CT16, intervalos invertidos, revogação e ISO.
- `R-02` → `T-01` → CT3, CT16, intervalos invertidos, revogação e ISO.
- `R-03` → `T-01` → CT3, CT16, intervalos invertidos, revogação e ISO.
- `R-04` → `T-02` → CT8, CT19, reembolso concorrente, prova ausente e replay.
- `R-05` → `T-02` → CT8, CT19, reembolso concorrente, prova ausente e replay.
- `R-06` → `T-03` → Vitest e jornada PF/PJ com revisão de acesso e máscara.
- `R-07` → `T-03` → Vitest e jornada PF/PJ com revisão de acesso e máscara.
- `R-08` → `T-04` → Jornada integrada com duas organizações e dois titulares.
- `R-09` → `T-04` → Jornada integrada com duas organizações e dois titulares.
- `R-10` → `T-04` → Jornada integrada com duas organizações e dois titulares.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 4](../../../../../eventhub-financial-feature/16-implementacao/fase-04-proprietarios.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/permissions-catalog.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
