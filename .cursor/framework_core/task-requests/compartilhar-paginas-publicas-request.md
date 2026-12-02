# Solicitação da tarefa

## Nome sugerido da tarefa

Compartilhar orçamento, apresentação e Linktree

## Resumo da solicitação

Permitir que qualquer visitante encaminhe o link da página pública que está vendo, sem precisar entrar no painel.

## Context Pack

- Frente principal e repositório: `frontend` (`eventhub-vista-dashboard/`)
- Superfície: rotas públicas existentes, com atenção aos dados de clientes no orçamento
- Escopo operacional: botão e fluxo de compartilhamento no frontend
- Prova mínima: verificar as três páginas sem login, em celular e desktop, incluindo um navegador sem compartilhamento nativo
- Nível de autonomia: `L2`
- Camada transversal: `design`

## Minimal Read Set

- `topics/public-pages-and-branding.md`
- `src/pages/ProposalView.tsx`, `src/pages/VenuePresentation.tsx` e `src/pages/VenueLinks.tsx` no frontend
- Helpers de URL pública e ações de cópia já existentes no frontend
- Libs `react` e `design`

## Critérios de aceite

- **Orçamento** — exibir **Compartilhar orçamento** logo abaixo de **Conversar com nossa equipe**, com estilo secundário. Sem WhatsApp, manter a ação disponível na mesma área. Verificar tanto `/proposal/:id/view` quanto `/espaco/:venueName/orcamento/:ref`.
- **Apresentação** — exibir **Compartilhar apresentação** logo abaixo de **Conversar com nossa equipe**. Sem WhatsApp, posicionar abaixo de **Fazer orçamento** quando essa ação existir. Se o bloco de ações inteiro estiver oculto, manter o compartilhamento disponível em outra área visível da página.
- **Linktree** — posicionar **Compartilhar página** no canto superior direito da coluna, sem sobrepor logo, slogan ou vídeo. Se usar só o ícone, fornecer o mesmo nome acessível.
- Em cada página, compartilhar a URL pública correspondente, respeitando o domínio da página e os formatos de link existentes. Enviar apenas a URL no compartilhamento do orçamento, evitando incluir dados do cliente no texto da mensagem.
- Abrir o menu nativo de compartilhamento quando disponível. Se o navegador não oferecer esse recurso, copiar o endereço e confirmar com **Link copiado**. Se a cópia falhar, disponibilizar o endereço para cópia manual. Cancelar o menu nativo encerra a ação sem copiar.
- Os botões funcionam sem login e têm rótulo acessível e foco visível. Conferir desktop e celular com e sem WhatsApp configurado.

## Operação

- Tipo: `task-request`
- Faixa: `A`
- Candidato a spec: não
- Execução recomendada: `smart`
- Próximo passo: executar
- Entrada pública recomendada: `fw:run`
- Derivação repo-local: não se aplica
