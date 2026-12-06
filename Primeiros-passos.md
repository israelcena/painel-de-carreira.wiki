# Primeiros passos

## Rodar tudo com Docker

Pré-requisito: Docker Desktop (ou Docker Engine com o plugin compose).

```bash
git clone https://github.com/israelcena/painel-de-carreira.git
cd painel-de-carreira

# (opcional) copie e ajuste as variáveis de ambiente
cp .env.example .env

# sobe o Postgres e o app
docker compose up --build -d
```

Abra **http://localhost:3000** e entre com as credenciais do `.env` (padrão `admin` / `admin123`).

- As migrations e o seed rodam sozinhos quando o container do app sobe. O seed cria as 7 etapas e,
  num banco vazio, um rascunho "Meu Pitch".
- Os dados ficam no volume `pgdata`: `docker compose down` preserva, `docker compose down -v` apaga
  tudo.
- Antes de expor o app fora da sua máquina, troque `APP_PASSWORD` e `SESSION_SECRET` (veja
  [[Configuração|Configuração]]).

## Desenvolvimento local (app fora do Docker)

Pré-requisitos: [bun](https://bun.sh) e Node 24.

```bash
docker compose up -d db      # só o banco
bun install
bunx prisma migrate dev      # aplica as migrations e roda o seed
bun run dev                  # http://localhost:3000
```

O `.env.example` já traz `POSTGRES_PRISMA_URL` e `POSTGRES_URL_NON_POOLING` apontando para o
Postgres do compose em `localhost:5432`.

### Abrir o dev no celular

Com um Cloudflare Tunnel (`cloudflared tunnel --url http://localhost:3000`), os domínios
`*.trycloudflare.com` e `*.cloudflared.com` já estão liberados em `allowedDevOrigins` no
`next.config.ts`. Outro domínio precisa ser acrescentado ali, senão a página carrega mas não
hidrata.

## Conferências antes de abrir um PR

```bash
bun run lint         # ignora .claude/worktrees
bun run typecheck    # next typegen + tsc
bun run test         # node --test nos src/**/*.test.ts
bun run build
```

São os mesmos passos do CI. Veja [[Contribuindo|Contribuindo]].
