# Fundação financeira e Despesas

## Problema

Expense mistura cadastro, projeção e data de pagamento, sem saldo explicado por baixas.

## Objetivos

Entregar uma agenda de despesas simples por espaço, vazia no corte.

## Decisão de corte

Herdada da fase 0 em 07/12/2026. Não importar as 6 linhas de `expense`. Sem saldo de abertura. Relatórios de despesa e de publicidade leem só a agenda nova. Não alterar, não regravar e não apagar proposta, `amountPaid`, pagamento, comprovante, documento, proprietário, vínculo, casa, organização, permissão, `proposalCost` nem a junção. Ver [D-10](../../project/project-decisions.md).

## Fora de escopo

Séries novas, parciais na interface, rateios e fiscal. Conversão do legado de `expense` e a conta “original = migrada + pendente + descartada”.

## User stories ou cenarios principais

- Fundar escopo, trilha e preservação. Trocar espaço no path, corpo ou cursor provoca negação consistente. A agenda nasce vazia.
- Cadastrar e corrigir obrigações. Duas despesas de mesmo nome são aceitas com origens distintas.
- Registrar baixa integral e estorno. Duas quitações concorrentes aceitam apenas uma e o retry idêntico retorna a mesma baixa.
- Entregar agenda e ações de despesas. Cards e lista retornam valores do mesmo recorte e mostram atraso e parcial quando aplicável.
- Conferir comparação e retorno. A agenda nova explica o próprio saldo. As contagens preservadas permanecem iguais.

## Criterios de aceite

- `R-01` Trocar espaço no path, corpo ou cursor provoca negação consistente
- `R-02` Duas passagens preservam a contagem de proposta, pagamento, proprietário, vínculo e permissão. Nenhuma linha de `expense` vira baixa nem saldo de abertura
- `R-03` O fluxo valida o escopo de todos os IDs envolvidos, inclusive referências de outro espaço.
- `R-04` Duas despesas de mesmo nome são aceitas com origens distintas
- `R-05` Publicidade nova exige canal. O relatório deixa de somar as linhas antigas de `expense`
- `R-06` Duas quitações concorrentes aceitam apenas uma e o retry idêntico retorna a mesma baixa
- `R-07` Estorno restaurado recompõe o aberto e respeita período protegido
- `R-08` Cards e lista retornam valores do mesmo recorte e mostram atraso e parcial quando aplicável
- `R-09` Troca rápida de espaço refaz o cache sem exibir consultas do espaço anterior
- `R-10` A agenda nova explica o próprio saldo pelas baixas nela cadastradas. O legado de `expense` não entra como origem, pendência ou descarte
- `R-11` Desligar a escrita no piloto mantém baixas da agenda nova disponíveis em leitura segura
- `R-12` Em piloto, o saldo da agenda nova é reconciliável pelas baixas cadastradas nela e a fase pode ser desativada sem alterar as tabelas preservadas.

## Requisitos implicitos esperados

Validar organização, espaço, permissões e objetos aninhados antes da ação. Uma intenção repetida mantém o resultado original. Uma alteração conflitante explica o que precisa ser revisto. Privacidade e autoria do histórico valem também para relatórios e jobs. Monitorar divergência, replay e latência por espaço.

## Casos de erro e borda obrigatorios

- Duas passagens preservam a contagem de proposta, pagamento, proprietário, vínculo e permissão. Nenhuma linha de `expense` vira baixa. Prova em `T-01`.
- Publicidade nova exige canal e o relatório deixa de somar `expense` antigo. Prova em `T-02`.
- Estorno restaurado recompõe o aberto e respeita período protegido. Prova em `T-03`.
- Troca rápida de espaço refaz o cache sem exibir consultas do espaço anterior. Prova em `T-04`.
- Desligar a escrita no piloto mantém as baixas da agenda nova em leitura segura, sem alterar as tabelas preservadas. Prova em `T-05`.

## Impacto esperado

Permitir que a fase funcione em um espaço piloto, com a agenda começando em zero e o saldo saindo das baixas cadastradas nela.

## Areas impactadas

API Express, Prisma/PlanetScale, painel React e documentação do framework, conforme as fronteiras do design.

## Restricoes e cuidados

Provar em dados sintéticos ou ambiente autorizado. Mudanças de schema aditivas seguem o fluxo PlanetScale, com autorização específica para aplicar. Toda rota financeira é privada. Nenhuma escrita em proposta, pagamento, comprovante, proprietário ou permissão.

## Dependencias

Aceite do corte de despesas na fase 0. Recorte do piloto e política de acesso. Referência: [fase 0](../2026-12-07-financeiro-descoberta-financeira/00-overview.md) e [D-10](../../project/project-decisions.md).

## Mapeamento leve requisito -> task -> prova

- `R-01` → `T-01` → ISO e REPLAY em banco de teste, com contagem das tabelas preservadas antes e depois.
- `R-02` → `T-01` → ISO e REPLAY em banco de teste, com contagem das tabelas preservadas antes e depois.
- `R-03` → `T-01` → ISO e REPLAY em banco de teste, com contagem das tabelas preservadas antes e depois.
- `R-04` → `T-02` → CRUD autorizado, cifra exata, regressão ADS e arquivo de categoria.
- `R-05` → `T-02` → CRUD autorizado, cifra exata, regressão ADS e arquivo de categoria.
- `R-06` → `T-03` → Integração MySQL com RACE, estorno, replay e data civil.
- `R-07` → `T-03` → Integração MySQL com RACE, estorno, replay e data civil.
- `R-08` → `T-04` → Vitest de estados, permissão e jornada do cadastro à correção.
- `R-09` → `T-04` → Vitest de estados, permissão e jornada do cadastro à correção.
- `R-10` → `T-05` → Ensaio com agenda vazia, ADS lendo a agenda nova e restauração.
- `R-11` → `T-05` → Ensaio com agenda vazia, ADS lendo a agenda nova e restauração.
- `R-12` → `T-05` → Ensaio com agenda vazia, ADS lendo a agenda nova e restauração.

## Perguntas em aberto

[Clarificações](02-clarify.md). Base: [plano da fase 1](../../../../../eventhub-financial-feature/16-implementacao/fase-01-despesas.md), [backlog FIN](../../../../../eventhub-financial-feature/17-backlog/tarefas.md), [matriz](../../../../../eventhub-financial-feature/17-backlog/matriz-de-rastreabilidade.md), [invariantes financeiras](../../../../../eventhub-financial-feature/15-testes/invariantes-financeiras.md) e [tópico do framework](../../topics/reports-and-kpis.md).

## Operacao

- tipo: `spec`
- proxima task: nenhuma no lote; prova de banco real ainda aberta
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente` (o lote rodou mesmo assim)
- proxima acao: `fw:review` + `entrega`, se o humano pedir
- entrada publica recomendada: `fw:review` + `entrega`
