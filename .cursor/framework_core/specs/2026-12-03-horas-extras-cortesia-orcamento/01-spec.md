# Spec — Horas extras de cortesia na locação

## Problema e escopo

Permitir ao dono oferecer parte das horas adicionais do espaço em uma opção. As horas do evento e os serviços acompanhando o horário continuam com a duração integral.

O escopo cobre os orçamentos montados no painel e apresentados pelo link do cliente. A captação pelo formulário público segue o fluxo atual.

## Requisitos

- **R-01** — Exibir **Dar cortesia** na linha de horas extras quando a regra de locação da modalidade identificar horas adicionais. Esconder o controle em pernoites e modalidades sem parcela extra identificável.
- **R-02** — Aceitar quantidade de zero até as horas extras calculadas. Usar a unidade aceita na cotação da locação e recusar uma fração que o horário não suporte.
- **R-03** — Calcular `extras cobradas = extras apuradas − extras de cortesia`. Com 4 h incluídas, 6 h de evento e 1 h de cortesia, cobrar 1 h extra.
- **R-04** — Quando a tarifa por pessoa por hora incorporar todas as horas no preço, usar a duração padrão cotável para identificar a faixa extra e abater apenas a quantidade oferecida da duração cobrável.
- **R-05** — Aplicar a cortesia à locação. Agenda, duração do evento, disponibilidade e cotação de serviços usam duração real.
- **R-06** — Se o dono reduzir a duração e a cortesia exceder as extras, pedir correção antes de salvar. Mostrar quando a política de piso determinar o preço.
- **R-07** — Persistir quantidade e discriminação da cobrança. Na prévia e no link, mostrar extras apuradas, cortesia e extras cobradas. Proposta antiga usa zero.
- **R-08** — Apenas operador autorizado do espaço altera essa cortesia. No recálculo público legado, usar a cortesia gravada limitada às extras do novo cálculo. A página com opções obedece à versão publicada.

## Dependências

O ajuste pode ser entregue no orçamento de uma opção. Na integração com [Várias opções](../2026-12-03-multiplas-opcoes-orcamento/00-overview.md), persistir e publicar o ajuste por opção.

## Aceite de UX e UI

- Testar a redução do horário após dar cortesia. O dono identifica a quantidade a corrigir na própria linha. Painel e link distinguem duração do evento, horas de cortesia e horas extras cobradas.
- Conferir painel e link público em desktop e celular com dados representativos. Verificar leitura do total, acesso à ação principal, foco visível, navegação por teclado, rótulos acessíveis e contraste usando as cores do espaço.
- Exercitar carregamento, erro e recuperação. A tela mantém o contexto e os valores já digitados. Ao corrigir a falha, o usuário retoma a tarefa no mesmo ponto.
- Registrar a verificação visual e funcional na entrega. Se um problema impedir entender o preço ou completar a tarefa, corrigir e repetir o cenário antes do aceite.

## Operacao

- tipo: `spec`
- proxima task: `T-01`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: `revisar spec`
- entrada publica recomendada: `fw:review`
