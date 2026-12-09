# Requisitos

## Problema

O cadastro atual permite cadastrar preços para unidades diferentes, mas escolhe um único modelo por espaço. Os ajustes de data e os pisos também são do espaço inteiro. Uma locação para filmagem precisa ter sua própria tarifa, disponibilidade e regras de preço, mesmo quando o espaço já vende eventos.

## Objetivos

Dar à equipe controle sobre os nomes e as regras das categorias de locação. Mostrar ao cliente o nome informado pelo espaço e a unidade usada na cotação. Preservar a configuração e os documentos comerciais já existentes.

## Fora de escopo

Metas por categoria, relatórios novos por categoria de locação, catálogo de serviços por categoria, mais de uma categoria no mesmo orçamento e cobrança por hora atravessando meia-noite. A sugestão de preço por dia da semana continua voltada ao tipo operacional `EVENT`.

## User stories ou cenarios principais

- Um espaço sem vínculo inicial escreve **Estúdio de foto** e cadastra R$ 350 por hora, de segunda a sexta e com mínimo de 3 horas. Outro espaço pode chamar a mesma oferta de **Ensaio de marca**.
- A AR756 começa com **Eventos**, usando sua configuração atual. A Guaecá House começa com **Estadia**, usando sua diária, pernoite e condições atuais. Cada equipe pode cadastrar outras categorias com os nomes que quiser.
- A equipe adiciona 15% nas sextas de Filmagens. Ao voltar para Eventos, ela continua vendo seu adicional de sábado e seus próprios descontos e pisos.
- O cliente escolhe Filmagens no link do espaço, informa terça-feira das 9h às 13h30 e recebe uma locação de R$ 1.575 antes de ajustes e serviços.
- Depois de enviar o orçamento, a equipe sobe a tarifa de Filmagens. O link já enviado continua mostrando os valores da publicação.

## Criterios de aceite

- **R-01** · Usuários com permissão de edição criam, renomeiam, configuram e arquivam categorias do próprio espaço. O nome é livre, é único no espaço e independe da unidade e do tipo operacional. Cada categoria ativa tem unidade, preço, dias permitidos e modalidade de agendamento. O catálogo começa vazio salvo os dois vínculos iniciais de R-10.
- **R-02** · Cada categoria guarda seus próprios adicionais, descontos, piso padrão e pisos por período. Em uma categoria nova, a equipe pode começar sem regras ou copiar as de outra categoria do mesmo espaço. A cópia é independente e o editor identifica a categoria de destino.
- **R-03** · Em Metas e Preços, a seleção da categoria atualiza a tarifa, os dias disponíveis e as regras. No celular, o seletor fica acima do detalhe. A tela tem estados de carregamento, vazio e erro, permite navegação por teclado e protege alterações pendentes ao trocar de categoria.
- **R-04** · A seção Metas do espaço mostra o consolidado das propostas fechadas de todas as categorias. O reajuste por meta da configuração atual segue a regra legada, inclusive se a equipe vinculá-la a uma categoria. As categorias com preço próprio aplicam suas regras.
- **R-05** · O painel oferece as categorias ativas com os nomes informados pelo espaço. Ao habilitar categorias no formulário público, ele usa os mesmos nomes. Uma única opção é pré-selecionada. A categoria escolhida define a unidade e o período do formulário e se reflete na cotação.
- **R-06** · O servidor calcula locação por pessoa, hora ou diária usando a configuração da categoria. Uma sessão de 4h30 a R$ 350 por hora resulta em R$ 1.575 independentemente do nome da categoria e do tamanho da equipe. Categorias por hora podem exigir duração mínima. Rejeitar períodos invertidos, duração insuficiente e datas fora dos dias permitidos, com mensagem específica.
- **R-07** · A cotação, a proposta gravada e a publicação discriminam locação, unidade, quantidade cobrada, ajustes, eventual piso e serviços. A edição de uma regra afeta cotações futuras. O orçamento publicado ou aceito conserva a composição da respectiva revisão.
- **R-08** · Proposta e opções usam uma categoria de locação única. Uma mudança de categoria em rascunho pede nova cotação de todas as opções e revisão de condições comerciais. O ajuste público permitido usa a categoria publicada e mostra o novo preço para confirmação quando houver alteração. Propostas bloqueadas pelo fluxo de fechamento preservam os valores aceitos.
- **R-09** · Todas as categorias usam a mesma agenda do espaço. No fechamento, uma reserva das 9h às 11h impede outra das 10h às 12h, inclusive com categorias diferentes ou duas confirmações concorrentes. Um horário contíguo pode ser utilizado quando as demais regras permitirem.
- **R-10** · A implantação vincula a configuração atual da **AR756** a **Eventos** e a da **Guaecá House** a **Estadia**, preservando preço, regras, modalidade e disponibilidade já configurados. Em novos orçamentos sem categoria explícita, usar o vínculo quando o tipo e o período forem compatíveis. A categoria escolhida pelo usuário tem precedência. O histórico e os links existentes usam os dados já gravados, e a API de diária do Guaecá mantém seu contrato. Os demais espaços podem vincular a configuração atual quando quiserem.
- **R-11** · O backend valida espaço, categoria e permissões em cada operação. Categoria de outro espaço ou arquivada é recusada para nova cotação. A lista pública entrega apenas as categorias disponíveis e os campos de apresentação e formulário. O valor da locação é calculado no servidor.
- **R-12** · O painel, o link e os documentos gerados depois da mudança exibem a unidade correta. Uma locação por hora mostra horas e tarifa por hora. Documentos já emitidos, pagamentos e saldos vinculados continuam usando os valores gravados.

## Requisitos implicitos esperados

Registrar mudanças de configuração com o autor autenticado e a categoria, seguindo o padrão de histórico do domínio. As ações de configuração exigem as permissões de preços existentes. Mensagens de indisponibilidade devem distinguir dias proibidos, choque de agenda e categoria arquivada.

## Casos de erro e borda obrigatorios

- Cópia de regras entre categorias com dias diferentes, nome duplicado e arquivamento da categoria em uso num orçamento publicado.
- Filme cotado em sábado, pedido abaixo do mínimo de duração, sessão de 4h30, mais de um piso no mesmo período e desconto que reduziria o preço abaixo do piso.
- Mudança de tarifa entre prévia e publicação, alteração de data em opção publicada, confirmação concorrente e leitura de orçamento anterior à migração.

## Impacto esperado

O mesmo espaço opera diferentes formas de locação em uma única tela e em uma única agenda. O cliente vê o preço na unidade que contratou.

## Areas impactadas

Metas e Preços, Configurações do espaço, cotação e orçamento, formulário e link públicos, opções publicadas, contrato, agenda e compatibilidade com integrações existentes.

## Restricoes e cuidados

Evolução aditiva do schema. Horários usam a data e a hora civis do espaço. A categoria de locação convive com o tipo operacional e com a classificação de evento dos relatórios.

## Dependencias

A tela depende do contrato de categorias. A jornada pública depende do cálculo, da persistência da revisão e da validação de conflitos na agenda. A validação cobre os fluxos legado e novo antes de habilitar por espaço.

## Mapeamento leve requisito -> task -> prova

| Requisitos | Tarefas | Prova |
|---|---|---|
| R-01, R-02, R-04, R-10, R-11 | T-01, T-04, T-06 | Isolamento, cópia, permissões, fallback legado e migração em branch de teste |
| R-03 | T-04 | Navegação, estados, edição por categoria, teclado e celular |
| R-05, R-06, R-07, R-08, R-12 | T-02, T-05, T-06 | Testes de cálculo, persistência, link, PDF e jornada pública |
| R-09 | T-03, T-06 | Sobreposição, horários contíguos, falha parcial e concorrência em banco de teste |

## Perguntas em aberto

As premissas de faturamento, cobrança por hora, disponibilidade e histórico estão em [decisões de produto](02-clarify.md).

## Operacao

- tipo: `spec`
- proxima task: `T-06`
- execucao recomendada: `normal`
- repo-local: `ainda nao`
- review pre-implementacao: `pendente`
- proxima acao: homologar em ambiente de teste
- entrada publica recomendada: `fw:run + spec + task: T-06`
