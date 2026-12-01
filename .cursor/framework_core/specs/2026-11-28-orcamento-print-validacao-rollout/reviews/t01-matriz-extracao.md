# Matriz de extração — amostras sintéticas

Telefone e nomes são fictícios. O esperado de cada caso está declarado em `extraction-matrix.test.ts` antes da chamada ao OCR.

A camada `parser` recebe o texto do layout, sem imagem, e ficou abaixo de 1 ms. A camada `ocr` lê o PNG gerado e só então chama o parser. A latência do OCR inclui subir e encerrar o worker. Medição de 2026-11-28. O teste `extraction-matrix.test.ts` repete a prova: nenhuma sugestão indevida fora da imagem borrada e o exemplo nítido sem campo omitido.

| Caso | Camada | ms | data | início | fim | quantidade | categoria | whatsapp | origem | nota |
| --- | --- | ---: | --- | --- | --- | --- | --- | --- | --- | --- |
| exemplo-telefone | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| recorte-sem-cabecalho | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| tema-escuro | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| imagem-borrada | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| datas-conflitantes | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| opcoes-na-mensagem-padrao | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| resposta-longa | parser | 0 | acerto | acerto | acerto | acerto | acerto | acerto | acerto |  |
| exemplo-telefone | ocr | 905 | acerto | acerto | acerto | acerto | acerto | acerto | acerto | 17 linhas |
| recorte-sem-cabecalho | ocr | 766 | acerto | acerto | acerto | acerto | acerto | acerto | acerto | 15 linhas |
| tema-escuro | ocr | 1179 | acerto | acerto | acerto | acerto | acerto | acerto | acerto | 17 linhas |
| imagem-borrada | ocr | 687 | omitido | omitido | omitido | omitido | omitido | omitido | acerto | 13 linhas; Pás o. NTE .. - | “”e e—. | e... | aa O O | e . 0 | s./... | e | Vem - ” ” * oe... | =“ em. ce. | º — “o | e. "”. . | ' e... | . |
| datas-conflitantes | ocr | 810 | acerto | acerto | acerto | acerto | acerto | acerto | acerto | 15 linhas |
| opcoes-na-mensagem-padrao | ocr | 823 | acerto | acerto | acerto | acerto | acerto | acerto | acerto | 14 linhas |
| resposta-longa | ocr | 1013 | acerto | acerto | acerto | acerto | acerto | acerto | acerto | 17 linhas |

- Sugestão indevida no OCR: nenhuma.
- Campo omitido no OCR: imagem-borrada/data, imagem-borrada/inicio, imagem-borrada/fim, imagem-borrada/quantidade, imagem-borrada/categoria, imagem-borrada/whatsapp.
- Latência OCR: exemplo-telefone 905 ms; recorte-sem-cabecalho 766 ms; tema-escuro 1179 ms; imagem-borrada 687 ms; datas-conflitantes 810 ms; opcoes-na-mensagem-padrao 823 ms; resposta-longa 1013 ms.
