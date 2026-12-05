# Etapa 6 - Relatório agendado

Construa o relatório como um workflow iniciado por **Schedule Trigger** às 18h, com o fuso `America/Cuiaba` definido nas configurações do workflow, porque sem essa definição vale o fuso da instância, que é o de Nova York quando `GENERIC_TIMEZONE` não foi configurada. Um nó **Data table** lê as demandas, um nó **Code** calcula os indicadores das últimas 24 horas e o modelo redige apenas um parágrafo de síntese a partir desses indicadores. Um **Convert to File** transforma o texto em arquivo, e um **Read/Write Files from Disk** o grava em `~/.n8n-files/desafio02/relatorios/relatorio-AAAA-MM-DD.md`.

O relatório deve conter, no mínimo, as demandas por categoria, por prioridade e por situação, a lista dos casos encaminhados à equipe com o motivo, as respostas retidas para revisão, as falhas do período e o total de tokens com a média por demanda. Os números vêm sempre do nó Code, nunca do texto gerado pelo modelo, que apenas comenta o que as tabelas já mostram.

> **Nota:** O Schedule Trigger só dispara com o workflow publicado. Para gerar o relatório durante o desafio, sem esperar as 18h, execute o workflow pelo editor ou acrescente um segundo gatilho sob demanda. Na execução de referência, a geração levou 3,3 s e cerca de 1,3 mil tokens.
