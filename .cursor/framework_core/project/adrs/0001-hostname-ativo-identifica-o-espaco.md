# ADR 0001 - Hostname ativo identifica o espaco

- status: proposto
- data: 2026-11-21
- decisores: ainda sem dono humano (`DR-01`); a spec `specs/2026-11-21-dominio-proprio-por-espaco/` adota esta premissa

## Contexto

As paginas publicas acham a casa pelo nome unico ou pelo UUID (`venuePublicKeyWhere`). Os links copiados usam o host fixo `event-hub-dashboard.vercel.app`. Um espaco passa a poder ter um dominio proprio, e `https://{dominio}/links` nao traz o nome da casa na barra.

## Problema

Com a rota curta `/links`, o nome deixa de estar na URL. O servidor precisa saber qual casa servir a partir do `Host`, sem cair em outra casa quando o dominio esta pendente, removido ou desconhecido.

## Opcoes consideradas

### Opcao 1

Rewrite fixo no `vercel.json`, um caminho por espaco.

Vantagens:

- a SPA nao precisa ler o host.

Desvantagens:

- o arquivo e estatico; cada dominio novo exigiria deploy.

### Opcao 2

O hostname ativo, gravado no banco, resolve a casa. A SPA so trata `/links` quando esse hostname esta ativo.

Vantagens:

- cabe inquilino novo sem deploy de rota.
- o host padrao e os caminhos `/espaco` e `/venue` continuam iguais.

Desvantagens:

- o dominio tem de estar no projeto da SPA para o reload devolver `index.html`.
- escrita errada de hostname vira troca de casa; a unicidade e o estado ativo sao obrigatorios.

## Decisao

Adotar a opcao 2. So hostname com estado `ACTIVE` resolve a casa. `Venue.url` continua sendo o site colado, nao o host do EventHub.

## Consequencias

### Positivas

- `/links` fica estavel na barra.
- links antigos no host padrao nao dependem do dominio novo.

### Custos

- tabela nova, leitura publica por host e token da Vercel so no servidor.
- `www.ar756.com` ja e outro site; o attach desse nome espera confirmacao (`DR-10`).

## Links relacionados

- `specs/2026-11-21-dominio-proprio-por-espaco/03-design.md`
- `plans/2026-11-21-dominio-proprio-por-espaco-plan.md`
- `management/decision-register.md` (`DR-08`, `DR-09`, `DR-10`)
