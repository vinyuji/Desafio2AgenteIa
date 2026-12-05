# Entregáveis

Ao final, entregue uma pasta compactada contendo:

| Item | Descrição |
|---|---|
| `workflows/` | Os sete workflows exportados em JSON, sem chaves e com as credenciais apenas pelo nome |
| `resultado_envio.json` | Saída do `enviar_demandas.py` com as 24 respostas e a conferência com o gabarito |
| `relatorio-AAAA-MM-DD.md` | Relatório gerado pelo workflow da Etapa 6 depois do envio das demandas |
| `conversas.md` | Os seis roteiros da Etapa 5, com as falas, as respostas e, por turno, ferramentas, tempo e tokens |
| `evidencias/` | Capturas da lista de Executions, de uma execução da recepção aberta e da tabela de falhas com o registro provocado |
| `LEIA-ME.md` | Como importar e executar o sistema, decisões técnicas e respostas às perguntas abaixo |

No `LEIA-ME.md`, responda explicitamente a cinco perguntas:

- Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?
- Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?
- Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês com os preços do provedor?
- O que acontece com uma demanda quando o provedor do modelo fica fora do ar?
- Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?
