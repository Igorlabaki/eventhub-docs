# Provisão tributária e apuração

## Problema

Uma estimativa por evento pode ser liquidada por guia mensal consolidada.

## Objetivos

Guardar estimativas gerenciais e reconciliá-las com apuração aprovada.

## Fora de escopo

Emissão, transmissão e motor externo em produção.

## User stories ou cenarios principais

- Definir perfis, regras e exceções. Uma proposta com locação e serviço admite tratamentos e sujeitos separados.
- Versionar estimativa explicável. Trocar percentual cria nova memória e mantém a previsão anterior consultável.
- Consolidar apuração e gerar guia. Estimativas de 300 e 200 dão lugar a apuração única de 550, repartida em 330 e 220.
- Mostrar fila de revisão fiscal. Contador abre os itens que compõem a apuração e identifica o pagador.

## Criterios de aceite

- `R-01` Uma proposta com locação e serviço admite tratamentos e sujeitos separados
- `R-02` Ausência de enquadramento gera revisão explícita e acesso fiscal é restrito
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Trocar percentual cria nova memória e mantém a previsão anterior consultável
- `R-05` Zero validado permanece zero em relatórios e falha mantém pendência
- `R-06` Estimativas de 300 e 200 dão lugar a apuração única de 550, repartida em 330 e 220
- `R-07` Receita externa e retenção reconciliam com a guia sem duplicar gasto
- `R-08` Contador abre os itens que compõem a apuração e identifica o pagador
- `R-09` Perfil sem direito fiscal não recebe valores ou documentos da fila
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar estimativas vencidas, guias duplicadas e diferenças por competência.

## Casos de erro e borda obrigatorios

- Ausência de enquadramento gera revisão explícita e acesso fiscal é restrito. Prova em `T-01`.
- Zero validado permanece zero em relatórios e falha mantém pendência. Prova em `T-02`.
- Receita externa e retenção reconciliam com a guia sem duplicar gasto. Prova em `T-03`.
- Perfil sem direito fiscal não recebe valores ou documentos da fila. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Dados de evento, papéis e aprovação contábil dos casos do piloto. Referência: [fase 4](../2026-12-07-financeiro-titulares-e-reembolsos/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → CT1–CT7 com contador, troca de regra e autorização.
- `R-02` → `T-01` → CT1–CT7 com contador, troca de regra e autorização.
- `R-03` → `T-01` → CT1–CT7 com contador, troca de regra e autorização.
- `R-04` → `T-02` → CT6, CT7, taxa sem cobertura e cálculo com revisão concorrente.
- `R-05` → `T-02` → CT6, CT7, taxa sem cobertura e cálculo com revisão concorrente.
- `R-06` → `T-03` → CT14, CT15 e caso multiespaço, replay e retificação.
- `R-07` → `T-03` → CT14, CT15 e caso multiespaço, replay e retificação.
- `R-08` → `T-04` → Vitest, jornada com erro por item e revisão contábil em sandbox.
- `R-09` → `T-04` → Vitest, jornada com erro por item e revisão contábil em sandbox.
- `R-10` → `T-04` → Vitest, jornada com erro por item e revisão contábil em sandbox.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 5](../../../../../eventhub-financial-feature/16-implementacao/fase-05-impostos.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/backend-api.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
