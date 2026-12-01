# Spec — Sugestão de preço por dia da semana

## Problema e objetivo

O gestor precisa comparar fechamentos e orçamentos por dia da semana e ver uma sugestão explicável sobre o preço vigente. O gestor decide se aplica algum ajuste pelos fluxos atuais.

## Fora de escopo

Aplicação automática, alterações em propostas, metas ou taxas sazonais, reconstrução histórica de disponibilidade, instrumentação de pedidos barrados antes da persistência e escolha de faixa de convidados no MVP.

## Critérios de aceite

| Requisito | Critério verificável | Task e prova |
|---|---|---|
| R-01 | Retornar sete linhas em ordem ISO para todo o histórico registrado quando a chamada não envia filtros. Manter o recorte legado quando mês e ano forem enviados juntos. | T-02, T-03 · testes de histórico acumulado e recorte legado |
| R-02 | Contar por ID cada `DateEvent` do tipo `EVENT` com proposta atualmente aprovada da mesma casa. Atribuir ao início literal, inclusive quando atravessa a meia-noite. | T-03 · fixtures de vínculo, tipo, hora e múltiplos eventos |
| R-03 | Contar por ID cada `Proposal` do tipo `EVENT` da casa, por início atualmente registrado e com qualquer status de aprovação. | T-03 · fixtures de edição, tipos e datas |
| R-04 | Medir conversão entre as propostas de R-03 com idade de pelo menos 30 dias. Uma proposta aprovada com um ou mais eventos elegíveis converte uma vez no dia da proposta, inclusive se o evento estiver em outro período. Retornar fração, `null` sem denominador e zero quando há denominador sem fechamento. | T-03 · casos de maturidade, remarcação e conversão distinta |
| R-05 | Usar até 24 meses completos anteriores ao mês corrente, limitados ao histórico comparável da casa e independentes das contagens acumuladas. | T-02, T-04 · testes de relógio, casa nova e histórico acumulado |
| R-06 | Dividir fechamentos históricos pelas ocorrências de cada dia no calendário. Calcular o índice pela média simples das sete taxas, incluindo taxas zero. Exigir sete denominadores positivos, média positiva, 24 eventos totais e oito datas para a linha com sugestão. | T-02 · amostra insuficiente, zero e denominadores desiguais |
| R-07 | Aplicar as faixas do design antes de arredondar o índice e distinguir `0%` de ajuste indisponível. | T-02 · testes dos quatro limites |
| R-08 | Aplicar ajuste ao preço-base vigente em BRL e devolver centavos e unidade do modelo. Base ausente ou `TIERED` sem faixa preserva o percentual e omite o valor. | T-02 · modelos, preços inválidos e arredondamento |
| R-09 | Exigir autenticação e autorização efetiva por casa para expor agregados e preços. Negar consulta de outra casa ou organização. | T-03 · testes negativos de autorização |
| R-10 | Exibir o card em Metas/Preços com o padrão visual de Relatórios, sem filtro de mês ou ano. Identificar o histórico acumulado, a janela da sugestão e a conversão de orçamentos com 30 dias ou mais. Exibir carregamento, erro com retry e indisponibilidade. Mudanças em agenda, proposta e preço atualizam o card. | T-04 · testes de consulta, cache e prova responsiva |
| R-11 | Disponibilizar o card de leitura para qualquer casa autorizada, inclusive com histórico insuficiente. Validar cobertura de agenda, duplicatas, maturação, comparabilidade e dias sem eventos com amostras agregadas autorizadas. | T-01, T-05 · evidência agregada, homologação e regressão |

## Dependências e perguntas em aberto

Veja [permissões e validação de dados](02-clarify.md) e o [contrato](03-design.md#contrato-da-api).

## Operacao

- tipo: feature multi-repo
- proxima task: T-01 para validar a amostra e T-05 para homologar a entrega
- execucao recomendada: amostra agregada autorizada e homologação com a operação
- proxima acao: registrar a amostra e verificar o card autenticado no navegador
- entrada publica recomendada: `fw:run` para T-01
