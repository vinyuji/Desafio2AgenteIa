# Desafio 02 — Central de Demandas Ambientais com n8n

**Dupla:**

- Vinycius Yuji Mogami
- Victor Griggi Moreira Regis da Silva

Entrega do Desafio 02 do curso Formação em IA (UNEMAT/RISC): uma central de
demandas da SEMA-MT, em cenário hipotético, feita em sete workflows do
n8n 2.42.5.

**Comece por [`entrega/LEIA-ME.md`](entrega/LEIA-ME.md).** Ele traz a
arquitetura, como importar e executar, as decisões técnicas e as respostas às
cinco perguntas obrigatórias.

| Pasta | O que tem |
| :--- | :--- |
| [`entrega/`](entrega/) | Os entregáveis: os 7 workflows exportados, `resultado_envio.json`, o relatório diário, as conversas do assistente e as capturas do n8n |
| [`enunciado/`](enunciado/README.md) | O enunciado do desafio em Markdown; a versão em Word é `Desafio-02-Central-de-Demandas-Ambientais.docx`, na raiz |
| [`exemplos/`](exemplos/) | O material fornecido com o desafio: as demandas, o gabarito, os documentos da base de conhecimento e o script `enviar_demandas.py` |

O resultado oficial do envio é `entrega/resultado_envio.json`. O arquivo de
mesmo nome em `exemplos/dados/` é onde o script grava por padrão e não é o
da entrega.

As chaves (`OPENAI_API_KEY` e `DESAFIO02_CHAVE_WEBHOOK`) ficam no `.env`, que
não é versionado. Os workflows citam as credenciais do n8n só pelo nome.
