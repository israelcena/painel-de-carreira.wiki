# Banco de dados e migrations

PostgreSQL 17 com Prisma 6. O schema está em
[`prisma/schema.prisma`](https://github.com/israelcena/painel-de-carreira/blob/main/prisma/schema.prisma).

## Conexões

- `POSTGRES_PRISMA_URL`: usada pelo app em tempo de execução.
- `POSTGRES_URL_NON_POOLING`: conexão direta, usada pelas migrations.

Localmente as duas apontam para o mesmo Postgres do compose.

## Seed

`prisma/seed.mjs` garante as 7 etapas (cria ou atualiza nome, ordem, cor e a marca de etapa de
rejeição) e, num banco sem nenhum rascunho, cria o "Meu Pitch". Roda depois de toda migration:
na subida do container local, no `prisma migrate dev` e em cada deploy de produção.

## Configurações guardadas no banco

A tabela `settings` guarda pares chave/valor:

| Chave | Uso |
|---|---|
| `weeklyGoal` | meta semanal (1 a 200) |
| `autoRejectionEnabled` | rejeição automática ligada (`true`/`false`) |
| `idleLimitDays` | limite de dias parada (1 a 90; padrão 10) |

## Criar uma migration

```bash
bunx prisma migrate dev --name descricao_curta
```

Regras do projeto:

- **Só migrations aditivas** (tabelas ou colunas novas). Apagar ou renomear fica para uma pessoa
  fazer, com cuidado extra.
- PR com migration leva o label `migration`.
- O CI aplica todas as migrations num banco vazio a cada PR, então uma migration quebrada não passa.

## Migrations existentes

| Migration | O que faz |
|---|---|
| `init` | schema inicial |
| `v2_swot_docs_planejamento` | SWOT, documentos, rascunhos, a tabela `settings` e o link da candidatura |
| `remove_section_country_required` | fim da divisão Nacional/Internacional: grava país `BR` nas vagas nacionais e **apaga a coluna da seção** (faça backup antes) |
| `renumber_positions_per_stage` | renumera as posições das raias unidas, preservando a ordem manual |
| `application_resume` | coluna opcional do currículo por vaga |

## Atualizar uma instalação existente

- As migrations rodam sozinhas: na subida do container (Docker local) e no serviço `migrate` de
  cada deploy em produção.
- A versão com rejeição automática chega com ela ligada e retroativa. Veja
  [[Rejeição automática|Rejeição-automática]] para desligar antes do primeiro acesso.
- Em produção, a migration roda **antes** da troca do container, então o app antigo segue no ar por
  alguns segundos já com o schema novo. Migrations aditivas não atrapalham; uma que apague ou
  renomeie colunas pode dar erro nesse intervalo.
- Como todo merge no `main` vai para produção sozinho, **faça um dump antes de mergear uma
  migration destrutiva**. O rollback automático do deploy volta a imagem, mas não desfaz dados.

## Backup

Em produção o banco entra no backup diário da VPS. Como os currículos ficam no próprio Postgres
(ADR-0003), o backup do banco já inclui os arquivos.
