# ProMove — movimento profissional

Gerenciador pessoal de candidaturas a vagas de emprego. Cada vaga é um card num quadro kanban único,
com país e bandeira, e anda pelas etapas do processo até a oferta ou a rejeição. Junto do quadro há
análise SWOT (por vaga e da carreira), uma biblioteca de currículos e rascunhos de pitch, o
histórico de tudo o que aconteceu e um dashboard de métricas.

É um app de uma pessoa só: um login, sem cadastro de usuários.

| | |
|---|---|
| **Produção** | https://promove.appcena.com.br |
| **Código** | [README](https://github.com/israelcena/painel-de-carreira#readme) · [CHANGELOG](https://github.com/israelcena/painel-de-carreira/blob/main/CHANGELOG.md) |
| **Stack** | Next.js 16 · React 19 · Prisma 6 · PostgreSQL 17 · Docker |

## Para quem usa

- [[Guia de uso|Guia-de-uso]]: quadro, vagas, planejamento, documentos e histórico.
- [[Rejeição automática|Rejeição-automática]]: por que uma vaga parada vai sozinha para Rejeitado e
  como ajustar isso.
- [[Métricas do dashboard|Métricas-do-dashboard]]: o que cada número conta.
- [[Glossário|Glossário]]: os termos do app e os nomes equivalentes no código.

## Para quem desenvolve ou opera

- [[Primeiros passos|Primeiros-passos]]: rodar com Docker ou em modo de desenvolvimento.
- [[Configuração|Configuração]]: variáveis de ambiente.
- [[Arquitetura|Arquitetura]]: stack, pastas e decisões registradas (ADRs).
- [[Banco de dados e migrations|Banco-de-dados-e-migrations]]: Prisma, seed e cuidados ao atualizar.
- [[Produção e deploy|Produção-e-deploy]]: VPS, deploy automático a cada push no `main` e rollback.
- [[Contribuindo|Contribuindo]]: fluxo de branch e PR, regras do projeto e CI.
