# Clarificações

## Confirmado

A visualização fica no Link Tree interno, com resumo acima da lista e números por card. A coleta cobre as páginas públicas de links e formulário. Envios são aferidos pelo histórico de criação. A v1 começa na ativação, aceita inflação por chamadas públicas e mantém as limitações do request.

## Premissas de execução

| Pergunta | Premissa default | Risco se estiver errada |
|---|---|---|
| Manter `people` na tabela diária? | Omitir. A contagem mensal sai de `PublicSurfaceVisitor`. | Uma futura demanda por visitantes diários exigirá outra definição e dados adicionais. |
| Como tratar a primeira janela parcial? | Usar um instante de ativação estável no backend, comum à coleta e à consulta. Exibir “Dados desde DD/MM” quando a janela do mês começar depois do primeiro dia às 00:00. | Reconfigurar o instante após a publicação muda a janela dos históricos e pode distorcer a taxa. |
| O endereço de um card oculto ainda redireciona? | Usar a lista pública atual como fonte e responder 404 quando o card já não estiver disponível. | Links de redirecionamento antigos deixam de abrir. |
| Como provar o domínio próprio? | Seguir o fluxo de domínio já existente para o espaço, inclusive quando o provedor faz redirect para a rota padrão. Medir na página renderizada. | A prova no host direto fica pendente se nenhum domínio configurado estiver disponível. |
| Qual limite de POST é viável no ambiente serverless? | Limite em memória por instância, usando apenas a origem confiável da requisição e descarte por janela. Ajustar o limiar com o comportamento observado. | Instâncias diferentes têm limites independentes e um limiar baixo pode atingir redes compartilhadas. |
| Como expirar as chaves de visitantes? | Vencimento do cookie na próxima virada do mês em São Paulo. Sem expurgo automático na v1, pois a API aceita consulta por mês. | O volume acumulado pode exigir política futura de retenção e expurgo. |

## Bloqueios

Nenhuma decisão de produto impede o início. A publicação depende da prova da migração e do instante de ativação definido para o ambiente. A ausência de domínio configurado restringe a prova em domínio próprio, sem impedir o teste da rota pública padrão.
