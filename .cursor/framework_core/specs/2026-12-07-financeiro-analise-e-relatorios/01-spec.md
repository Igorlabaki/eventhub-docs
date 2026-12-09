# Indicadores, orçamento e relatórios

## Problema

Operação precisa comparar períodos e abrir as origens de cada valor.

## Objetivos

Entregar análise por regime, orçamento e arquivos reconciliáveis.

## Fora de escopo

Sincronização bancária e previsão de enquadramento fiscal.

## User stories ou cenarios principais

- Agregar indicadores e orçamento. Atraso usa saldo e vencimento e margem usa receita entregue positiva.
- Apresentar análises e comparação. Mudança de período preserva as dimensões aplicáveis e atualiza totais.
- Gerar arquivos privados e reproduzíveis. Arquivo e tela fecham os mesmos totais para o mesmo corte.
- Homologar agregados e arquivos. Totais podem ser reproduzidos a partir da origem e dos filtros.

## Criterios de aceite

- `R-01` Atraso usa saldo e vencimento e margem usa receita entregue positiva
- `R-02` Ausência de data ou denominador devolve indisponível ou marca cobertura, sem trocar por zero
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Mudança de período preserva as dimensões aplicáveis e atualiza totais
- `R-05` Leitor de tela alcança os mesmos valores e ações do gráfico
- `R-06` Arquivo e tela fecham os mesmos totais para o mesmo corte
- `R-07` Revogação bloqueia download e dados textuais não viram fórmulas em planilha
- `R-08` Totais podem ser reproduzidos a partir da origem e dos filtros
- `R-09` Consultas de outro espaço e exportações de escopo revogado são negadas
- `R-10` Em piloto, os resultados são reconciliáveis pelas origens e a fase pode ser desativada com preservação dos fatos.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Medir latência, cobertura, fila e consistência entre tela e arquivo.

## Casos de erro e borda obrigatorios

- Ausência de data ou denominador devolve indisponível ou marca cobertura, sem trocar por zero. Prova em `T-01`.
- Leitor de tela alcança os mesmos valores e ações do gráfico. Prova em `T-02`.
- Revogação bloqueia download e dados textuais não viram fórmulas em planilha. Prova em `T-03`.
- Consultas de outro espaço e exportações de escopo revogado são negadas. Prova em `T-04`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto e comprove saldo a partir de suas origens.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada.

## Dependencias

Fontes econômicas, caixa e revisões seladas consistentes. Referência: [fase 6](../2026-12-07-financeiro-fechamentos-e-repasses/00-overview.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → Reconciliação por indicador, orçamento e carga com cardinalidade assimétrica.
- `R-02` → `T-01` → Reconciliação por indicador, orçamento e carga com cardinalidade assimétrica.
- `R-03` → `T-01` → Reconciliação por indicador, orçamento e carga com cardinalidade assimétrica.
- `R-04` → `T-02` → Vitest, acessibilidade e jornada com comparação mensal.
- `R-05` → `T-02` → Vitest, acessibilidade e jornada com comparação mensal.
- `R-06` → `T-03` → Contrato de formatos, volume, revogação e conteúdo seguro.
- `R-07` → `T-03` → Contrato de formatos, volume, revogação e conteúdo seguro.
- `R-08` → `T-04` → LOAD, ISO e reconciliação de tela, CSV e extrato.
- `R-09` → `T-04` → LOAD, ISO e reconciliação de tela, CSV e extrato.
- `R-10` → `T-04` → LOAD, ISO e reconciliação de tela, CSV e extrato.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 7](../../../../../eventhub-financial-feature/16-implementacao/fase-07-relatorios.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/reports-and-kpis.md).

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
