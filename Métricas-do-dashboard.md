# Métricas do dashboard

O Dashboard separa dois tipos de número:

- **Situação atual**: indicadores, meta semanal, próximas ações e a tabela por país. Contam só vagas
  **não arquivadas**.
- **Histórico**: aplicações por mês, funil, motivos de rejeição, tempo médio por etapa e atividade
  recente. **Incluem as arquivadas**, porque arquivar encerra a vaga sem apagar o que aconteceu.

## Termos usados nas regras

- **Aplicada**: a vaga que chegou a Aplicado ou a qualquer etapa posterior (fora Rejeitado) em algum
  momento da história dela. Só Interesse não basta.
- **Etapa alcançada**: a mais avançada que a vaga já ocupou, pelo histórico e pela etapa atual. Para
  uma rejeitada, conta também a etapa de onde ela saiu.
- **Data de aplicação**: a data preenchida na vaga; vazia, o dia em que ela entrou em Aplicado ou
  além pelo histórico; sem esse registro, a data de cadastro.

## Indicadores

| Indicador | O que conta (vagas não arquivadas) |
|---|---|
| Aplicações | todas as vagas do quadro |
| Ativas | as que não estão em Rejeitado |
| Entrevistas | as que alcançaram Entrevista ou além |
| Ofertas | as que alcançaram Oferta |
| Rejeições | as que estão em Rejeitado |
| Taxa de resposta | entre as aplicadas, a fração que alcançou Contato/Screening **ou** foi rejeitada por um motivo diferente de "Sem retorno (ghosting)" |

Na taxa de resposta, uma rejeição corrigida com **Editar motivo** conta pelo motivo corrigido. As
rejeições automáticas usam "Sem retorno" e, por isso, não contam como resposta.

## Meta semanal

Quantas vagas você quer aplicar por semana (de 1 a 200), de segunda a domingo, contadas pela data de
aplicação. Só contam vagas aplicadas: uma vaga nova em Interesse não entra.

Ao lado fica o card **Rejeição automática** (veja [[Rejeição automática|Rejeição-automática]]).

## Próximas ações

As próximas ações pendentes das vagas não arquivadas, com as vencidas (data anterior a hoje) em
destaque.

## Por país

Vagas por país, Brasil incluído, com a coluna de ativas.

## Gráficos históricos

- **Aplicações por mês**: últimos 6 meses, pela data de aplicação; só vagas aplicadas.
- **Funil de conversão**: quantas vagas alcançaram cada etapa.
- **Motivos de rejeição**: a distribuição dos motivos das vagas rejeitadas.
- **Tempo médio por etapa**: quanto tempo as vagas costumam ficar em cada etapa.
- **Atividade recente**: os últimos eventos, inclusive de vagas arquivadas.
