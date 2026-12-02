# Solicitacao da Tarefa

## Nome sugerido da tarefa

Manter os modais do orçamento abertos após fechar a sidebar mobile

## Resumo da solicitacao

No celular, os modais **Entrar em contato** e **Enviar Orçamento** somem ao selecionar a ação na sidebar. Isso impede que a pessoa edite a mensagem e prossiga para o WhatsApp.

## Context Pack

- Frente principal e repo tocado — `frontend` (`eventhub-vista-dashboard/`).
- Superfície sensível — o fluxo usa o telefone do cliente já disponível. Use dados fictícios nas evidências.
- Risco principal — abrir o modal e fechar a sidebar no mesmo toque desmonta o componente que mantém o modal.
- Escopo operacional — ciclo de vida dos modais da sidebar do orçamento. Rotas, permissões e integração com WhatsApp seguem o fluxo atual.
- Prova mínima — abrir ambos os modais pelo menu em viewport mobile, verificar que o menu fecha e o modal continua utilizável, e confirmar que o contato abre a conversa com a mensagem editada em uma proposta de teste.
- Escalada — revisar o escopo se a correção exigir mudança no contrato de envio ou nas permissões.
- Nível de autonomia — `L2`.

## Minimal Read Set

- Ler primeiro `src/components/sidebar/SectionedNav.tsx`, `src/components/SidebarNav.tsx`, `src/components/Header.tsx` e `src/components/ProposalNav.tsx`, no repo frontend.
- Consultar `project/frontend-map.md` e a [spec da sidebar mobile](../specs/2026-11-29-sidebar-mobile-painel/00-overview.md).
- Libs do framework — `react`, `design` e `security` para o uso de dados fictícios na validação. Consultar os respectivos índices em `framework_global/framework-libs/`.
- Candidatos — `DashboardLayout.tsx`, `ContactMessageDialog.tsx` e `SendProposalDialog.tsx`.
- Símbolos — `onDialog`, `onNavigate`, `mobileMenuOpen` e `clientDialog`.
- Testes relacionados — `SectionedNav.test.tsx`, `sidebar-mobile-shell.test.tsx` e `ContactMessageDialog.test.tsx`. A regressão envolve a interação real entre menu e modal, portanto a validação em navegador é necessária.
- A leitura de backend e schema fica fora deste diagnóstico.

## Contexto informado na entrada

Relato em chat de que o modal abre e fecha imediatamente no celular, impedindo o contato com o cliente.

## Problema atual

Ao selecionar uma ação de modal, `SectionedNav` chama `onDialog` e `onNavigate` no mesmo clique. No mobile, `onNavigate` fecha o `Sheet` do `Header`. `ProposalNav` mantém o estado e renderiza os modais dentro do conteúdo desmontado com o menu. Diagnóstico por leitura do código, com reprodução no navegador pendente.

## Objetivo da mudanca

Permitir usar cada modal do orçamento depois que a sidebar mobile fecha.

## Escopo inicial percebido

Ações de contato e envio de orçamento na sidebar do orçamento, com regressão de navegação e desktop.

## Itens incluidos neste request

- Em viewport mobile, abrir um orçamento e tocar em **Entrar em contato**. O menu fecha e o modal fica aberto. A pessoa consegue editar a mensagem e abrir o WhatsApp de teste com o destinatário e o texto esperados.
- Repetir com **Enviar Orçamento**. O menu fecha, o modal permanece utilizável e o fluxo de envio mantém o comportamento atual.
- Fechar cada modal pelo controle disponível e conseguir reabrir pelo menu. Ao dispensar o modal, a tela volta a responder a toque e rolagem.
- Validar os dois modais no desktop e confirmar que um item de navegação comum continua abrindo a rota e fechando o menu no mobile.

## Requisitos implicitos ja visiveis

Os modais usam o orçamento em exibição e preservam as condições de habilitação já existentes.

## Casos de erro e borda ja percebidos

Contato sem telefone válido mantém o envio desabilitado. Abrir, fechar e escolher outra ação deve exibir o modal correspondente ao último toque.

## Dependencias

Ambiente autenticado com orçamento de teste e telefone fictício para validar o link do WhatsApp.

## Restricoes e cuidados

Limitar a mudança ao frontend e usar somente dados de teste nas evidências.

## Perguntas em aberto

Quais aparelhos e navegadores apresentaram a falha no uso real? Registrar os ambientes verificados na execução.

## Prioridade sugerida

Alta, pois o fluxo de contato fica bloqueado no celular.

## Faixa sugerida para task workflow

`B` — correção localizada no frontend, envolvendo o ciclo de vida da sidebar e dos dois modais.

## Candidato a spec

`nao`. O ajuste corrige uma regressão na jornada existente.

## Sugestao de nome do arquivo

`modais-orcamento-sidebar-mobile-request.md`

## Operacao

- tipo: `task-request`
- faixa: `B`
- candidato a spec: `nao`
- execucao recomendada: `normal`
- status: entregue na main do frontend em `e114074`. A ligação da ação foi movida para o menu do orçamento e o modal aguarda o fechamento da sidebar. Em Edge com toque emulado a 390 px, os dois modais abriram, o contato reabriu e o link do WhatsApp recebeu o destinatário fictício e o texto editado.
- proximo passo: `review`
- entrada publica recomendada: `fw:run`
- derivacao repo-local: `nao se aplica` (um repo)
