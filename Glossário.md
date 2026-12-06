# Glossário

O app fala português; o código, os testes, os ADRs e o
[`CONTEXT.md`](https://github.com/israelcena/painel-de-carreira/blob/main/CONTEXT.md) usam os termos
em inglês. A tabela liga os dois. Ao escrever código, issue ou PR, use o termo em inglês e evite os
sinônimos listados no `CONTEXT.md`.

| No app | No código | Significado |
|---|---|---|
| Vaga | Application | Uma oportunidade acompanhada do primeiro interesse até o encerramento. Já existe antes de qualquer envio. |
| Etapa | Stage | Interesse, Aplicado, Contato/Screening, Entrevista, Teste Técnico, Oferta e a etapa final Rejeitado. |
| Aplicada | Applied | Chegou a Aplicado ou além (fora Rejeitado) em algum momento. Interesse sozinho não é aplicada. |
| Data de aplicação | Applied date | A data preenchida; vazia, a entrada em Aplicado pelo histórico; sem isso, o cadastro. |
| Ativa | Active | Aplicada, não rejeitada e não arquivada. |
| Oferta | Offer | A última etapa antes do desfecho. Oferta resolvida (aceita ou recusada) se encerra arquivando. |
| Rejeição | Rejection | Desfecho contra você: motivo, data e a etapa de onde a vaga saiu. Só a atual aparece na vaga; as anteriores ficam no histórico. |
| Retornar ao funil | Restore | Tirar a vaga de Rejeitado e limpar a rejeição atual. Recomeça a contagem da rejeição automática. |
| Rejeição automática | Automatic rejection | Rejeição registrada pelo app quando a vaga atinge o limite de dias parada. |
| Limite de dias parada | Idle limit | Dias sem movimento antes da rejeição automática: 10 por padrão, de 1 a 90, ou desligado. |
| Taxa de resposta | Response rate | Entre as aplicadas, as que chegaram a Contato/Screening ou foram rejeitadas por motivo diferente de "sem retorno". |
| Arquivar | Archive | Tirar a vaga do trabalho atual (quadro, indicadores, meta, próximas ações, rejeição automática) mantendo-a nas métricas históricas. |
| Excluir | Delete | Apagar a vaga e todo o histórico. Para vagas criadas por engano. |
| Origem | Origin | Brasil ou Exterior, derivada do país. Toda vaga tem país. |
| Próxima ação | Next action | Nota com data do que fazer a seguir. Vencida quando a data é anterior a hoje; de hoje em diante adia a rejeição automática. |
| Meta semanal | Weekly goal | Quantas vagas aplicar por semana, de segunda a domingo, pela data de aplicação. |
| Histórico | History | Tudo o que aconteceu com a vaga: criação, mudanças de etapa, rejeições, retornos, notas, edições, arquivamentos. |
| Documento | Document | Um arquivo da biblioteca, como uma versão de currículo. |
| Currículo | Resume | O documento vinculado à vaga como a versão enviada. Excluir o documento só desvincula. |
| Rascunho | Draft | Texto livre guardado para reaproveitar, como o pitch. |
| SWOT | SWOT | Forças, fraquezas, oportunidades e ameaças, de uma vaga ou da carreira (Career SWOT). |
