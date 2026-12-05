# Etapa 1 - Estrutura de dados e recepção

Antes de qualquer chamada ao modelo, defina onde o sistema guarda o que faz. Crie, na aba **Data tables** do projeto, uma tabela de demandas, uma de casos escalonados e uma de falhas, com as colunas que as etapas seguintes vão exigir. A tabela de demandas precisa ao menos de protocolo, `id_externo`, dados de contato, categoria, prioridade, setor, resumo, situação, resposta, resultado da revisão, indicação de escalonamento e tokens consumidos.

Monte em seguida o início do workflow de recepção. O nó **Webhook** recebe o POST no caminho `desafio02-demandas`, com **Authentication** em **Header Auth** e uma credencial que exige o cabeçalho `X-Chave-Central`, e com **Respond** em **Using 'Respond to Webhook' Node**. Um **Edit Fields** normaliza os campos do corpo, e um **If** recusa a demanda sem `id_externo` ou com texto muito curto, devolvendo HTTP 422 por um **Respond to Webhook** antes de qualquer gasto com o modelo.

A deduplicação fecha esta etapa. Portais reenviam mensagens quando a rede falha, e cada reenvio processado gera um protocolo novo, uma resposta duplicada e um custo desnecessário. Consulte a Data table pelo `id_externo` e, se a demanda já existir, devolva o protocolo original com a situação `DUPLICADA`.

> **Nota:** O endereço (URL) de teste (`/webhook-test/...`) só responde enquanto o editor está escutando e atende uma chamada por vez. Para enviar as 24 demandas em sequência, publique o workflow com **Publish** e use o endereço de produção (`/webhook/...`). Na execução de referência, uma chamada sem o cabeçalho de chave recebeu HTTP 403 sem que o workflow fosse executado.
