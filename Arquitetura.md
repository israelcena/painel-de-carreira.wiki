# Arquitetura

## Stack

Next.js 16 (App Router, Server Actions) · React 19 · TypeScript · Tailwind CSS v4 · Prisma 6 +
PostgreSQL 17 · dnd-kit (arrastar e soltar) · Recharts (gráficos) · iron-session (sessão) · bun ·
Docker (build `standalone` do Next) · Traefik em produção.

## Como as peças se encaixam

- **Páginas** em `src/app/(app)/` são Server Components que leem o banco pelo Prisma.
- **Escritas** passam por Server Actions em `src/app/actions/` (vagas, SWOT, documentos, rascunhos,
  configurações e login). Não há API REST, exceto a rota de download de documentos.
- **Login** de uma pessoa só: usuário e senha vêm das variáveis de ambiente, e a sessão é um cookie
  selado com iron-session.
- **Regras de domínio** ficam em `src/lib/` (métricas, rejeição automática, filtros do quadro,
  histórico de rejeições), com testes `*.test.ts` rodados por `node --test`.
- **Histórico**: cada mudança relevante numa vaga grava um evento (`application_events`), que
  alimenta a timeline, o funil, o tempo por etapa e a atividade recente.

## Estrutura

```
src/
  app/(app)/board            → kanban único (filtros por origem, país e data)
  app/(app)/dashboard        → métricas
  app/(app)/planejamento     → SWOT geral de carreira
  app/(app)/documentos       → currículos e rascunhos
  app/(app)/historico        → eventos com filtros
  app/login                  → autenticação
  app/actions/               → server actions
  app/api/documentos/[id]    → download de documentos (?inline=1 exibe PDF e texto)
  components/                → board, modals, history, swot, documents, dashboard, layout, ui
  lib/                       → prisma, sessão, métricas, domínio, países, filtros, rejeição automática
prisma/                      → schema, migrations, seed das etapas
compose.yml · Dockerfile     → ambiente local (db + web)
deploy/vps/                  → produção (compose com Traefik, deploy automático e manual)
CONTEXT.md · docs/adr/       → glossário do domínio e decisões de arquitetura
```

## Decisões registradas (ADRs)

Ficam em [`docs/adr/`](https://github.com/israelcena/painel-de-carreira/tree/main/docs/adr), em
inglês:

1. **[Quadro único com país obrigatório](https://github.com/israelcena/painel-de-carreira/blob/main/docs/adr/0001-single-board-with-required-country.md)**:
   acabou a divisão Nacional/Internacional; a origem (Brasil/Exterior) é derivada do país. Não
   reintroduzir um campo de seção.
2. **[Rejeição é uma etapa final, não um status](https://github.com/israelcena/painel-de-carreira/blob/main/docs/adr/0002-rejection-as-terminal-stage.md)**:
   toda vaga está em exatamente uma raia. A etapa de origem fica em `rejectedFromStageId`, e só as
   ações de rejeitar e retornar entram ou saem de Rejeitado.
3. **[Documentos guardados no Postgres](https://github.com/israelcena/painel-de-carreira/blob/main/docs/adr/0003-documents-stored-in-postgres.md)**:
   os arquivos (até 8 MB) ficam como bytes na tabela `documents`: um só armazenamento, sem
   credenciais extras, e o backup do banco já inclui os arquivos.
4. **[Rejeição automática ao renderizar a página](https://github.com/israelcena/painel-de-carreira/blob/main/docs/adr/0004-automatic-rejection-on-page-load.md)**:
   sem agendador; a varredura roda antes de Quadro, Dashboard e Histórico lerem dados. Toda página
   nova que mostre dados dependentes da etapa precisa rodar a varredura antes.

Os ADRs 3 e 4 citam a Vercel, onde o app rodava quando foram escritos. Hoje a produção é a VPS
(veja [[Produção e deploy|Produção-e-deploy]]); as decisões continuam valendo.
