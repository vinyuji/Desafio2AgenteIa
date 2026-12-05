# O que Você Vai Construir

O sistema é formado por sete workflows que conversam entre si por sub-workflows, Data tables e arquivos. A entrada principal é um webhook, isto é, um endereço HTTP (*Hypertext Transfer Protocol*) que o n8n expõe e que outro sistema chama para entregar dados; neste desafio, o papel do portal é feito por um script que envia as demandas hipotéticas. A Figura 1 mostra a arquitetura, e a tabela a seguir indica em que aula cada peça se apoia.

![Figura 1](figura-1.png)

*Figura 1: Os sete workflows da Central de Demandas e suas ligações. Observe que a Data table de demandas é o ponto de encontro entre a recepção, a consulta de protocolo e o relatório, e que o escalonamento é chamado de dois lugares, como sub-workflow e como ferramenta do assistente.*

| Workflow | Função | Aulas de apoio |
|---|---|---|
| 1. Recepção de demandas | Recebe, valida, classifica, responde, registra e decide o escalonamento | 13 e 14 |
| 2. Escalonamento humano | Registra o caso na fila da equipe e devolve protocolo e prazo | 14 e 16 |
| 3. Consulta de protocolo | Informa a situação de uma demanda sem dados pessoais | 15 e 16 |
| 4. Ingestão da base de conhecimento | Carrega os documentos do setor no armazenamento vetorial | 16 |
| 5. Assistente da Central | Atende o cidadão com memória, base de conhecimento e ferramentas | 16 |
| 6. Relatório diário | Calcula os indicadores do dia e grava o relatório | 15 |
| 7. Tratamento de falhas | Registra toda falha dos demais workflows | 14 e 15 |
