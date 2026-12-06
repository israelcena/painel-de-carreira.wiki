# Produção e deploy

Produção: **https://promove.appcena.com.br**

O app roda em container Docker numa VPS própria, atrás do Traefik (HTTPS com Let's Encrypt), e usa
o Postgres da própria VPS. Não depende de Vercel nem de Neon. Os arquivos de produção ficam em
[`deploy/vps/`](https://github.com/israelcena/painel-de-carreira/tree/main/deploy/vps), e o
[README de lá](https://github.com/israelcena/painel-de-carreira/blob/main/deploy/vps/README.md) tem o
layout no servidor e a primeira instalação.

## Deploy automático

**Todo push no `main` vai para produção sozinho**, em cerca de um minuto mais o tempo do build.

1. Um timer do systemd (`promove-autodeploy.timer`) roda
   [`autodeploy.sh`](https://github.com/israelcena/painel-de-carreira/blob/main/deploy/vps/autodeploy.sh)
   a cada minuto.
2. O script lê o `main` no GitHub por HTTPS (o repositório é público, então o servidor não guarda
   chave nem token) e compara com o commit que está no ar.
3. Se mudou, entrega o código do commit para
   [`deploy.sh`](https://github.com/israelcena/painel-de-carreira/blob/main/deploy/vps/deploy.sh),
   que:
   - constrói a imagem `promove:<commit>`;
   - roda `prisma migrate deploy` e o seed com a role dona do banco;
   - troca o container do app e espera o healthcheck (`/login`).
4. Sucesso ou falha geram um aviso no ntfy.

Detalhes que importam:

- **Só o `main` é publicado.** Branches e PRs não chegam ao servidor; não há ambiente de preview.
- **Rollback automático:** se o app novo não ficar saudável, `deploy.sh` volta para a imagem
  anterior. O commit que falhou fica marcado e não é tentado de novo a cada minuto; o próximo push
  tenta normalmente.
- O rollback volta a imagem, **não os dados**. Uma migration destrutiva exige dump antes do merge
  (veja [[Banco de dados e migrations|Banco-de-dados-e-migrations]]).
- Ficam guardadas só a imagem em uso e a anterior.
- Logo depois da troca do container, o Traefik pode levar uns 2 segundos para rotear o novo; um
  acesso nesse instante pode receber 404.
- Mudanças em `deploy/vps/compose.yml` e `deploy/vps/deploy.sh` **não** são aplicadas pelo deploy
  automático: são copiadas à mão para o servidor, de propósito, porque controlam o acesso do
  container ao servidor.

## Publicar à mão

De um checkout com acesso SSH ao servidor:

```bash
git fetch origin
git archive --format=tar origin/main | ssh <vps> "bash /opt/promove/deploy.sh $(git rev-parse --short origin/main)"
```

Um deploy manual de outro commit é substituído pelo `main` no minuto seguinte. Para segurar o
deploy automático: `systemctl stop promove-autodeploy.timer` (e `start` para voltar).

## Operação

No servidor, em `/opt/promove`:

```bash
docker compose ps                        # estado
docker compose logs -f app               # logs do app
docker compose run --rm migrate          # só migrations + seed
journalctl -u promove-autodeploy -n 20   # últimas verificações do deploy automático
```

- **Trocar a senha de login:** editar `APP_PASSWORD` no arquivo de ambiente do app e rodar
  `docker compose up -d app`.
- **Trocar `SESSION_SECRET`** desloga todas as sessões.

## Segurança

- O container roda sem capabilities (`cap_drop: ALL`), com `no-new-privileges`, limite de memória e
  CPU.
- O Traefik aplica cabeçalhos de segurança (HSTS, `nosniff`, bloqueio de iframe, `noindex` para
  buscadores) e limite de requisições.
- O cookie de sessão é só HTTPS (`SESSION_COOKIE_SECURE=true`).
- O app conecta ao banco com uma role que só lê e grava dados; criar ou alterar tabelas fica para a
  role das migrations.
