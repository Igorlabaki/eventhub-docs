# Clarify

## Perguntas criticas

- O hostname `PENDING` ja gravado gera URL curta? Premissa: sim. Risco se errada: links ficam no host padrao ate uma verificacao que esta spec nao chama.
- Parceiro e colaborador entram nesta leva? Premissa: sim. Risco se errada: dois botoes de copia continuam no host padrao.
- A lista de redirects substitui o desafio DNS? Premissa: sim. Risco se errada: a tela ainda ensina a apontar o dominio inteiro para a Vercel.
- Dominio ja anexado na Vercel e removido daqui? Premissa: nao. Risco se errada: o delete desta fatia derruba um anexo que o produto nao criou agora.

## Respostas confirmadas

- Cada espaco informa o proprio hostname. A AR756 e exemplo, nao caso especial.
- O dominio inteiro nao passa a servir o dashboard. So os caminhos publicos listados em `01-spec.md#Criterios de aceite`.
- A home e o resto do site continuam no provedor atual do espaco.
- O EventHub nao cria o redirect. A tela mostra origem curta e destino no host padrao.
- Os enderecos antigos do dashboard continuam abrindo.
- Publicar o codigo vem antes de divulgar os links novos.

## Requisitos implicitos confirmados

- write com `EDIT_VENUE_INFO` no backend (`D-05`);
- sem schema novo (`D-09` nao se aplica nesta fatia);
- deploy continua na Vercel, sem novo dominio de projeto (`D-04`).

## Premissas assumidas

- Hostname valido em `PENDING` ou `ACTIVE` e o hostname de compartilhamento. `REMOVED` e ausencia devolvem o host padrao.
- Save, verify e delete deixam de chamar `VenueDomainRegistrar`. A classe pode permanecer no repositorio para nao apagar a porta antiga nesta fatia.
- A lista da aba geral usa `{codigo}` no lugar do codigo do orcamento. O botao de cada orcamento usa o `ref` real.
- Links de WhatsApp, e-mail, mapa, tour e URL colada nao mudam de host.

## Perguntas de erro e borda ainda abertas

Nenhuma. A execucao segue pelas premissas.

## Itens bloqueantes

Nenhum.

## O que pode seguir mesmo com lacunas

A spec inteira. O redirect real no provedor nao bloqueia o codigo: sem ele, o caminho curto nao abre o EventHub e o endereco antigo continua valido.
