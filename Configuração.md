# Configuração

Tudo é configurado por variáveis de ambiente. No Docker local elas vêm do `.env` (copie de
`.env.example`); em produção, de arquivos fora do repositório (veja
[[Produção e deploy|Produção-e-deploy]]).

| Variável | Padrão | Descrição |
|---|---|---|
| `APP_USER` / `APP_PASSWORD` | `admin` / `admin123` | O único login do app. |
| `SESSION_SECRET` | — | Segredo que sela o cookie de sessão. Mínimo de 32 caracteres. **Troque.** |
| `SESSION_COOKIE_SECURE` | `false` | `true` em produção atrás de HTTPS: o cookie só trafega por HTTPS. |
| `APP_PORT` | `3000` | Porta do app no host (compose local). |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | `painel` | Credenciais do Postgres do compose local. |
| `POSTGRES_PORT` | `5432` | Porta do Postgres exposta no host (compose local). |
| `POSTGRES_PRISMA_URL` | localhost | Conexão do Prisma em tempo de execução. |
| `POSTGRES_URL_NON_POOLING` | localhost | Conexão direta, usada pelas migrations. |

## Observações

- No compose local, o app recebe as duas URLs montadas a partir de `POSTGRES_USER`,
  `POSTGRES_PASSWORD` e `POSTGRES_DB`, apontando para o serviço `db`. As do `.env.example`
  (`localhost:5432`) servem para o `bun run dev` fora do Docker.
- Trocar `SESSION_SECRET` desloga todas as sessões abertas.
- O cookie de sessão se chama `painel_sessao`. Sem `SESSION_COOKIE_SECURE=true` ele também trafega
  por HTTP, o que é o esperado no Docker local.
- Em produção o app e as migrations usam roles diferentes do banco: o app só lê e grava dados; a
  role dona das tabelas é usada só pelas migrations e pelo seed.
