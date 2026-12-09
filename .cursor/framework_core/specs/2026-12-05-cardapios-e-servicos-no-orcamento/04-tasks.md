# Tarefas e critérios de aceite

| Ordem | Frente | Entrega e dependência |
|---|---|---|
| T-01 | `backend` | Fechar DTOs e exemplos; migrar catálogo, arquivos, arquivamento e cópia da composição de forma aditiva. |
| T-02 | `frontend` | Cadastro de seções/itens, duplicação e galeria. Integração com T-01. |
| T-03 | `backend` | Escrita, revisão, publicação e aceite da composição por proposta comum e por opção. Proteger histórico e contra concorrência. Depende de T-01. |
| T-04 | `frontend` | Editor por evento, prévia do vendedor e apresentação pública de espaço e orçamento. Depende do contrato de T-01/T-03. |
| T-05 | `backend` + `frontend` | Detalhamento de quantidades, meia, cortesia, adicionais e paridade de valores nos fluxos autenticados e públicos. Integrar com T-03/T-04 antes de liberar cobrança nova. |
| T-06 | `backend` + `frontend` | Ficha imprimível, revisão após aceite, leitura de contrato/evento e homologação. Depende de T-03/T-05. |

## Cenários obrigatórios

1. Cadastrar buffet com duas seções e várias artes. Em duas propostas, trocar e retirar itens em uma e conferir que catálogo e outra proposta conservam sua composição. Incluir uma arte exclusiva, ocultar uma arte do catálogo e conferir prévia e link em tela móvel.
2. Em uma proposta com duas opções, verificar cardápios, artes e totais independentes. Revisar, publicar, aceitar uma opção e conferir a ficha do evento. Alterar e arquivar o serviço no catálogo e conferir que cardápio, mídia e preço aceitos permanecem disponíveis.
3. Evento com 100 pessoas. Buffet a R$ 120 com 80 inteiras, 15 meias e 5 cortesias soma R$ 10.500. Open bar para 70, a R$ 90 com 10 cortesias, soma R$ 5.400. Adicional fixo de R$ 800 leva o subtotal dos serviços a R$ 16.700. Conferir cotação, gravação, apresentação, revisão e aceite.
4. Cobrir preço unitário de valor ímpar em centavos, cortesia integral, adicional por pessoa, combinações inválidas, queda do número de convidados abaixo do atendimento, ajustes por hora, serviço obrigatório, desconto existente, subtotal manual, permuta e proposta diária.
5. Em proposta pública, demonstrar ajuste permitido e bloqueio de ajuste fora do escopo. Testar tentativa de acessar mídia de outro espaço ou mídia privada via link público, arquivo incompatível e reenvio após falha parcial.
6. Com gravações concorrentes, comprovar que revisão obsoleta retorna conflito e que repetir aceite não duplica registros nem muda o valor. Depois do aceite, testar revisão que altera valor e exige nova confirmação, preservando histórico, documento assinado e cobrança já emitida.
7. Abrir propostas anteriores à mudança, inclusive com imagem única e sem composição. Conferir totais legados, detalhes disponíveis e acesso aos documentos. Validar navegação por teclado e galeria no celular.

## Verificação e entrega

- Backend: cenários unitários de cálculo, testes de autorização e de fluxo com Prisma, suíte Vitest e `npx prisma validate`.
- Frontend: suíte Vitest, build, lint e homologação da prévia, proposta pública e ficha em celular e desktop.
- Preparar primeiro a migration aditiva em branch do PlanetScale. Publicar backend retrocompatível antes do frontend. Validar em espaço de teste e conferir propostas legadas antes de ativar a edição nova. Para rollback de aplicação, ocultar a edição nova mantendo legíveis as revisões criadas. Nenhuma etapa de implementação autoriza deploy em produção por si só.
