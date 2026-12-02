# Criar orçamento a partir de um print do WhatsApp

Proposta para o painel interno do EventHub. A abordagem usa OCR em português no navegador e regras em TypeScript, com custo de API de leitura igual a zero. Há trabalho de implementação, manutenção das regras e entrega dos arquivos do OCR. A precisão no print de referência ainda não foi medida.

## Fluxo do operador

1. Em Orçamentos do espaço, abrir **Novo Orçamento**.
2. Abrir **Preencher com print**, colar uma imagem na área de importação ou selecionar PNG/JPEG.
3. Aguardar a leitura e revisar os campos sugeridos. Resolver ambiguidades, como ano ausente ou horário indisponível.
4. Aplicar as sugestões escolhidas. Corrigir dados, completar os obrigatórios e conferir o orçamento no formulário.
5. Salvar pelo botão existente. Se desistir da leitura ou ocorrer um erro, preencher normalmente.

## Caminho dos dados

```mermaid
flowchart LR
  A["Colar ou selecionar print"] --> B["Validar imagem localmente"]
  B --> C["Tesseract.js em worker"]
  C --> D["Blocos de texto e posições"]
  D --> E["Regras e sugestões"]
  E --> F["Revisão e aplicação no formulário"]
  F --> G["Validações e estimativa existentes"]
  G --> H["Salvar pelo fluxo atual"]
```

Imagem, texto bruto e posições ficam em memória temporária no navegador. A revisão trabalha com sugestões por campo. O servidor recebe os dados normais da estimativa ou da criação, pelos contratos atuais. A proposta envolve o repositório `frontend` e esta documentação em `docs`.

## Resultado esperado para a referência

| Informação visível | Resultado proposto |
|---|---|
| 16/12 sem ano | Mostrar dia e mês e pedir o ano |
| Das 18h às 23h | Sugerir horários; em diária, sinalizar 23h porque a validação aceita até 22h |
| 30 pessoas | Sugerir 30 e validar no formulário |
| Confraternização | Sugerir a categoria Empresarial / confraternização quando o tipo for Evento |
| Telefone no cabeçalho individual | Sugerir WhatsApp se a leitura for inequívoca |
| Nome e canal pelo qual conheceu o espaço | Sugerir nome rotulado ou nome contextual para conferência. Reconhecer origem respondida na linha seguinte e ignorar opções do questionário. |
| Duas datas informadas | Mostrar as duas, pedir ano se necessário e aplicar os demais campos enquanto a data aguarda escolha. |

A [spec de sugestões editáveis](../specs/2026-12-02-orcamento-print-sugestoes-editaveis/00-overview.md) registra a evolução para respostas livres e rotuladas. As imagens e o texto bruto ficam no navegador.

## Fases de entrega

1. [Captura do print e OCR local](../specs/2026-11-28-orcamento-print-captura-ocr/00-overview.md)
2. [Extração e validação das sugestões](../specs/2026-11-28-orcamento-print-extracao-campos/00-overview.md)
3. [Revisão e aplicação no modal](../specs/2026-11-28-orcamento-print-integracao-modal/00-overview.md)
4. [Validação e liberação](../specs/2026-11-28-orcamento-print-validacao-rollout/00-overview.md)

A fase 1 define o contrato de blocos para a fase 2. O parser pode começar com blocos sintéticos após esse contrato ser acordado. A fase 3 pode montar a revisão com resultados simulados, mas precisa das duas primeiras para fechar a integração. A fase 4 começa a preparar as amostras cedo e conclui após a integração.

O MVP cobre criação interna, por pessoa e por diária. Integração com WhatsApp, IA externa, mudança de preço, edição de proposta existente e importação no formulário público ficam fora do escopo.

## Referências técnicas

- `frontend/src/pages/VenueBudgets.tsx` no repositório `eventhub-vista-dashboard`
- [Convenções do frontend](../topics/frontend-application.md)
- [Cálculo de propostas](../topics/pricing-and-proposal-calculation.md)
- [Segurança e dados pessoais](../topics/auth-and-security.md)
- [Tesseract.js](https://github.com/naptha/tesseract.js)
