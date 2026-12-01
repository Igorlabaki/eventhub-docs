# Liberação — prova de T-02

## O que passou

- `npm test` no frontend: 91 arquivos, 524 testes, em 2026-11-28.
- `npm run build`: concluiu. O aviso de chunk grande já existia no bundle.
- ESLint dos arquivos de print alterados: sem erro. O `npm run lint` do projeto inteiro continua com erros antigos fora desta frente.
- As duas modalidades internas montam a importação: `PerPersonProposalForm` com `per-person` e `PerDayProposalForm` com `per-day`. `VenueBudgets` escolhe a diária quando o espaço tem pernoite. O formulário público não monta `PrintImport`.
- O preenchimento manual permanece no formulário. Sem sugestão, a tela diz para preencher à mão. Cancelar e fechar chamam `discard`, abortam a leitura e revogam o preview.
- A matriz de `T-01` não teve sugestão indevida. A imagem borrada só omitiu campos.

## Rede

No dev server `http://localhost:8081`:

- `GET /ocr/worker.min.js` respondeu 200, `Content-Type: text/javascript`, mesma origem.
- `GET /ocr/lang/por.traineddata.gz` respondeu 200, mesma origem.
- A segunda leitura do worker também foi 200, com `Cache-Control: no-cache`. Não houve 304.
- O código de `print-ocr` não usa `fetch`, axios nem `FormData`. O print não vai para a API.

A inspeção de colar, anexar e salvar dentro do painel, com cache frio e quente no navegador, não foi feita.

## Painel

`/venue/1/budgets` redirecionou para `/login`. Sem sessão de teste, ficaram sem prova no navegador: colar, anexar, cancelar, corrigir, aplicar, salvar, seletor em mobile e as duas modalidades na tela.

## Como reverter

Não há chave de liga/desliga. Para tirar a importação e manter o orçamento manual, remover o `PrintImport` de:

- `eventhub-vista-dashboard/src/components/proposal/forms/PerPersonProposalForm.tsx`
- `eventhub-vista-dashboard/src/components/proposal/forms/PerDayProposalForm.tsx`

Se a interface já tiver saído num release do frontend, reverter esse release. A API e o banco não mudam.
