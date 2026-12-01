# Estado da spec

## Snapshot

- status: implementação local de T-01 a T-03, com validação integrada pendente
- última task concluída: T-02 com validação de rota em memória
- task em andamento: evidências de T-02 e T-03
- próxima task exata: validar T-03 com contas global e local em ambiente de teste
- prova mais recente: Prisma Client gerado, schema Prisma validado, teste do router Express em memória aprovado, TypeScript dos arquivos administrativos do backend verificado e build Vite concluído

## Delta da ultima task

- mudou: autorização global persistida, API de leitura, rota /admin, dois totais e duas listas pesquisáveis
- migração: aplicada na main de igorlabakig/ar756 pelo [deploy request #57](https://app.planetscale.com/igorlabakig/ar756/deploy-requests/57) em 2026-12-01; SHOW CREATE TABLE confirmou a definição.
- ficou pendente: homologação com MySQL e navegador, incluindo busca, paginação e verificação móvel
- lacunas de prova: sandbox bloqueou a conexão HTTP em loopback. A validação de autorização foi executada sem socket, com o repositório simulado

## Decisoes recentes

- A migração cria a tabela de acesso vazia. A concessão inicial é uma operação separada.
- A busca de usuários usa POST para manter e-mails fora da URL. Datas sem fonte comprovada aparecem como “Indisponível”.
- A data dos espaços é exibida no fuso America/Sao_Paulo.

## Riscos ou bloqueios

- A ativação exige publicação da aplicação e concessão inicial autorizada.

## Memoria promovida

- ADR 0002, registro de decisões, mapa da API e Board do projeto.
