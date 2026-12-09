# Estado

- Data: 08/12/2026
- Status: implementação local, aguardando migração e homologação
- Origem: solicitação do gestor neste chat
- Repositórios alterados: backend e frontend
- Código das etapas T-01 a T-06 disponível localmente
- Próxima tarefa: T-07 do [plano](04-tasks.md)

## Decisão confirmada

Os gastos apontam para o cadastro atual Expense. Criar uma despesa pela tarefa usa o mesmo caso de uso, com data de pagamento, tipo esporádico e sem recorrência. É possível associar várias despesas avulsas a uma tarefa. Cada despesa pode pertencer a uma tarefa.

## Como habilitar

1. Aplicar a migração aditiva `art56_server_v3/prisma/migrations/20261208150000_venue_tasks/migration.sql` no ambiente autorizado. Para produção, seguir o deploy request do PlanetScale. A migração cria quatro tabelas. A listagem de Despesas também consulta os vínculos, portanto o schema precisa estar disponível antes da API.
2. Gerar o Prisma Client e publicar backend e painel nessa ordem.
3. Em espaços existentes, conceder Tarefas na gestão de permissões, com consulta ou edição conforme o perfil. Para concessão em lote, executar no backend `npx tsx scripts/grant-venue-tasks.ts ID_DO_VINCULO --edit` para simular. O identificador é de UserVenuePermission. Omitir --edit para conceder só consulta. Acrescentar --apply apenas para gravar no ambiente autorizado. O script preserva os direitos anteriores.
4. Recarregar as permissões e abrir Dia a dia → Tarefas. Para cadastrar ou associar gastos também é necessário editar Despesas. Novos espaços concedem os dois direitos de tarefas ao criador.

## Escolhas de implementação

- A data civil segue America/Sao_Paulo. Estimativas ficam em centavos. Os gastos continuam usando amount e paymentDate de Expense.
- Fotos e PDFs de até 3 MB ficam no banco, com download autenticado. Comprovantes continuam restritos mesmo após desvincular.
- A listagem carrega as tarefas do espaço e pagina no navegador. O painel usa um resumo separado. Reavaliar paginação no servidor caso o volume cresça.
- O vínculo operacional usa uma data do evento. A página interna da proposta reúne as tarefas das respectivas datas.

## Evidência e pendências

O gestor assumiu a validação dos fluxos. Há casos automatizados de regras e filtros no código. A migração, o script de concessão e a publicação não foram executados em ambiente real.

- proxima task exata: `T-07` Homologar no ambiente autorizado
- prova mais recente: validação do schema Prisma e compilação do painel. A checagem global de tipos aponta erros em outros módulos.
- lacunas de prova: execução da migração em MySQL, concorrência e cenários funcionais de 01-spec.md
