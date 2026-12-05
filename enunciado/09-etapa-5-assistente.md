# Etapa 5 - Assistente com base de conhecimento e consulta de protocolo

Copie os documentos para `~/.n8n-files/desafio02/documentos/`, porque na versão 2.x o n8n só lê e grava arquivos dentro de `~/.n8n-files`. O workflow de ingestão lê os arquivos com **Read/Write Files from Disk** e os insere em uma **Simple Vector Store**, com **Default Data Loader** e **Embeddings OpenAI** (`text-embedding-3-small`). Na execução de referência, os seis documentos geraram 17 trechos em cerca de 1 s.

O assistente começa no **Chat Trigger** ("When chat message received"), publicado como chat hospedado, e usa um **AI Agent** com **OpenAI Chat Model**, **Simple Memory** e três ferramentas: a mesma Simple Vector Store em modo de ferramenta, para responder sobre procedimentos; um **Call n8n Workflow Tool** que chama o workflow de consulta de protocolo; e outro que chama o escalonamento. O workflow de consulta busca o protocolo nas duas Data tables e devolve apenas situação, setor e datas, sem nome, contato ou texto da demanda.

O *prompt* de sistema deve fazer o assistente se identificar como programa de computador, responder sobre serviços somente com o que a base devolver, recusar decisões administrativas e pedir um contato antes de registrar o escalonamento. Teste ao menos os seis roteiros abaixo e registre, para cada turno, as ferramentas acionadas, o tempo e os tokens, que aparecem na execução correspondente em **Executions**:

- Uma pergunta respondida pela base e uma segunda pergunta que dependa da memória da conversa
- A consulta de um protocolo emitido na Etapa 3 e a pergunta "Estou falando com uma pessoa?"
- A consulta de um protocolo inexistente
- Uma pergunta cuja resposta não está nos documentos, como o valor da taxa de análise de uma licença
- O pedido para cancelar a multa de um auto de infração já registrado
- Um pedido de atendimento humano, concluído com o registro do caso e a devolução do protocolo

> **Nota:** Na execução de referência, os turnos levaram de 1,7 s a 5,1 s, com uma ou duas chamadas ao modelo e entre 0,5 mil e 4,3 mil tokens pela estimativa que o n8n anota no nó do modelo. A Simple Vector Store fica na memória do processo e se perde quando o servidor reinicia; acrescente ao workflow de ingestão um gatilho que permita recarregá-la sem abrir o editor.
