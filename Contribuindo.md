# Contribuindo

## Fluxo

1. Crie uma branch a partir do `main` atualizado.
2. Faça a mudança, com testes quando mexer em regra de domínio (etapas, rejeição, arquivamento,
   posições, métricas).
3. Rode as conferências locais (veja [[Primeiros passos|Primeiros-passos]]).
4. Abra o PR. O CI roda o job `check`.
5. Depois da revisão, o merge no `main` **publica em produção sozinho** (veja
   [[Produção e deploy|Produção-e-deploy]]).

## Regras do projeto

Estão no [`AGENTS.md`](https://github.com/israelcena/painel-de-carreira/blob/main/AGENTS.md) e valem
para pessoas e agentes:

- **Idioma:** tudo em inglês (código, comentários novos, testes, commits, issues, PRs,
  `CONTEXT.md`, ADRs e entradas novas do `CHANGELOG.md`), exceto o texto da interface, que fica em
  português do Brasil.
- **Changelog:** toda mudança visível para quem usa ganha uma entrada na seção não publicada do
  [`CHANGELOG.md`](https://github.com/israelcena/painel-de-carreira/blob/main/CHANGELOG.md), no
  mesmo PR.
- **Conferências:** `lint`, `typecheck` e `build` precisam passar; mudança de regra de domínio vem
  com testes.
- **Migrations:** só aditivas, salvo quando uma pessoa faz a mudança; PR com migration leva o label
  `migration`.
- **Vocabulário:** use os termos do [`CONTEXT.md`](https://github.com/israelcena/painel-de-carreira/blob/main/CONTEXT.md)
  (veja o [[Glossário|Glossário]]) e respeite os ADRs em `docs/adr/`. Se uma mudança contradiz um
  ADR, diga isso no PR.

## CI

O workflow [`ci.yml`](https://github.com/israelcena/painel-de-carreira/blob/main/.github/workflows/ci.yml)
roda em todo PR e em todo push no `main`, com um Postgres 17 de serviço:

1. `bun install --frozen-lockfile`
2. `prisma generate`
3. `prisma migrate deploy` num banco vazio (prova que todas as migrations aplicam do zero)
4. seed
5. `npm run lint`
6. `npm run typecheck`
7. `npm run test`
8. `npm run build`

## Issues

As issues ficam no GitHub, com cinco labels de triagem: `needs-triage`, `needs-info`,
`ready-for-agent`, `ready-for-human` e `wontfix`. Uma issue `ready-for-agent` pode ser implementada
por um agente seguindo o
[runbook](https://github.com/israelcena/painel-de-carreira/blob/main/docs/agents/issue-runbook.md),
sempre numa sessão acompanhada: o agente abre o PR, e uma pessoa revisa e faz o merge.
