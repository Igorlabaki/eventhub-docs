# State — Validação e liberação

## Snapshot

- status: tasks executadas; sem review de entrega; painel não aceito
- ultima task concluida: `T-02`
- task em andamento: nenhuma
- proxima task exata: nenhuma nesta fase
- prova mais recente: Vitest 524; build ok; matriz em `reviews/t01-matriz-extracao.md`; browser parou no login

## Delta da ultima task

- mudou: matriz sintética, linhas do OCR, horário que não consome a quantidade e a nota de reversão
- ficou pendente: colar, anexar, cancelar, aplicar e salvar no painel autenticado
- lacunas de prova: cache frio/quente e as duas modalidades no navegador; o lint global segue com erros antigos fora desta frente

## Decisoes recentes

- OCR entrega uma caixa por linha. Imagem borrada omite campo e não inventa valor. Reversão: tirar `PrintImport` dos dois formulários internos.

## Riscos ou bloqueios

- `/venue/1/budgets` redireciona para `/login`. O aceite de produção continua humano.

## Memoria promovida

- topics atualizados: nenhum
- project-decisions atualizados: nenhum
- ADRs criados ou alterados: nenhum

## Veredito

- veredito: pendente
- bloqueantes: prova autenticada no painel
- achados: nenhuma revisão de entrega executada
