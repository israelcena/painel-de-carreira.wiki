# Rejeição automática

Uma vaga que fica parada tempo demais vai sozinha para **Rejeitado**. A ideia é que o quadro mostre
só os processos que ainda estão vivos, sem você precisar rejeitar à mão cada empresa que nunca
respondeu.

## A regra

- Vale para vagas **não arquivadas** em **Aplicado, Contato/Screening, Entrevista, Teste Técnico ou
  Oferta**. **Interesse nunca é tocado**: é a sua fila de vagas ainda não enviadas.
- O limite é um número de dias, o mesmo para todas as etapas: **10 por padrão**, de 1 a 90.
- A contagem começa no mais recente destes momentos:
  - a entrada na etapa atual;
  - a data da **próxima ação**;
  - o último desarquivamento.
- Ao vencer o limite, a vaga vai para o topo de Rejeitado com o motivo **"Sem retorno (ghosting)"**
  (ou **"Outro"**, se estava em Oferta) e um detalhe como *"Movida automaticamente após 10 dias sem
  movimentação em Aplicado."*. No histórico aparece "Rejeitada automaticamente: …".
- A rejeição é **datada do dia em que o limite venceu**, não do dia em que você abriu o app. Assim,
  tempo por etapa, dias em Rejeitado e "Ordenar por mais recentes" não dependem de quando o app foi
  aberto.
- Não há aviso antes.

## Quando roda

Não existe agendador. A varredura roda sempre que o **Quadro**, o **Dashboard** ou o **Histórico**
é aberto, antes de ler os dados, então você nunca vê esses números sem ela ter rodado
([ADR-0004](https://github.com/israelcena/painel-de-carreira/blob/main/docs/adr/0004-automatic-rejection-on-page-load.md)).
Cada movimento é uma atualização condicional: duas abas abertas ao mesmo tempo não rejeitam a mesma
vaga duas vezes, e qualquer mudança feita na vaga entre a leitura e a gravação adia o movimento para
o próximo carregamento.

## Configurar

No **Dashboard**, o card **Rejeição automática** (ao lado da meta semanal) liga e desliga a regra e
define o número de dias.

A regra é **retroativa**: ligar ou baixar o limite move, no próximo carregamento, todas as vagas que
já passaram dele.

## Como evitar que uma vaga seja rejeitada

- Dê a ela uma **próxima ação** com data de hoje em diante: a contagem só começa nessa data.
- Mova a vaga de etapa, se o processo andou.
- **Arquive** a vaga, se quer tirá-la do quadro sem registrar rejeição.
- Desligue a regra ou aumente o limite no Dashboard.

## Como desfazer

Abra a vaga em Rejeitado e use **Retornar ao funil**. Isso limpa a rejeição atual (ela continua no
histórico) e recomeça a contagem. Se a rejeição em si estiver certa mas o motivo não, use
**Editar motivo**.

## Na métrica

Rejeições automáticas usam "Sem retorno (ghosting)", que **não conta como resposta** na taxa de
resposta. Ao corrigir o motivo com **Editar motivo**, a taxa passa a usar o motivo corrigido. Veja
[[Métricas do dashboard|Métricas-do-dashboard]].

## Ao atualizar uma instalação antiga

A versão que trouxe a rejeição automática chega com ela **ligada**. No primeiro carregamento depois
da atualização, toda vaga parada há 10 dias ou mais vai para Rejeitado. Para manter tudo onde está,
rode antes do primeiro acesso:

```sql
INSERT INTO settings (key, value) VALUES ('autoRejectionEnabled', 'false');
```

e ligue pelo Dashboard quando quiser. O limite fica na chave `idleLimitDays` da mesma tabela.
