# State — Coluna de criacao e faixa de valor na lista de orcamentos

## Snapshot

- status: `T-01` e `T-02` no codigo; browser parado no login
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma; falta a prova da tela logada
- prova mais recente: vitest da listagem 23; tabela 5; faixa de valor 5; `tsc` do painel sem erro

## Delta da ultima task

- mudou: a API devolve `createdAt` e aceita idade e teto; a lista de orcamentos mostra a coluna, "Criado ha" e Minimo/Maximo
- ficou pendente: ver na tela logada o `GET` com `createdWithinDays=7` e com `maxAmount`, e o Valor no mes parado
- lacunas de prova: browser redirecionou para `/login`; a lista de eventos nao foi aberta

## Decisoes recentes

- idade rolante de N dias de 24 horas; a comparacao anual recua um ano
- minimo e maximo nao entram em `summarizeWindow`
- faixa invertida nao dispara busca e a lista fica na ultima resposta valida
- trocar mes ou ano zera so minimo e maximo
- sem migration

## Riscos ou bloqueios

- a tela nova ainda nao foi vista logada
- publicar a API antes da tela, senao ordenar por `createdAt` responde 400

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: codigo das duas tasks escrito; prova de browser pendente
- bloqueantes: sessao no login
- achados: nenhum
