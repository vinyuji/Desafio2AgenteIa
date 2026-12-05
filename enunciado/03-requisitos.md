# Requisitos

Este desafio integra o conteúdo das quatro aulas de n8n e pressupõe os conceitos de classificação, saída estruturada e geração aumentada por recuperação do Módulo Básico de IA Generativa. Vale rever, antes de começar:

| Assunto | Onde foi estudado |
|---|---|
| Editor, Publish, Executions, expressões, Edit Fields, If, HTTP Request, Data table | Aula 13 |
| Nó OpenAI com "Message a Model", Switch, resposta padrão, Error Trigger | Aula 14 |
| Schedule Trigger, fuso horário, Code, Read/Write Files from Disk, idempotência | Aula 15 |
| Chat Trigger, AI Agent, Simple Memory, Simple Vector Store, Call n8n Workflow Tool | Aula 16 |
| Saída estruturada com esquema | Aula 08 do Módulo de IA Generativa |
| Geração aumentada por recuperação (RAG) | Aulas 11 e 12 do Módulo de IA Generativa |

**Ambiente:** n8n 2.42.5 em execução local, com acesso à interface em `http://localhost:5678`, e a credencial `OpenAI (curso)` com o modelo `gpt-5.6-luna`. Para gerar e enviar os dados é preciso Python 3.10 ou superior com `httpx` e `python-dotenv`. A chave do webhook deve ficar no `.env` da raiz do curso, como `DESAFIO02_CHAVE_WEBHOOK`, e nunca no workflow nem no código.

> **Nota:** Nenhuma etapa obrigatória depende de conta Google. As integrações com Gmail, Google Sheets e Google Drive estão nas Extensões Opcionais, porque a autorização pelo protocolo OAuth, de acesso delegado a contas Google, exige um projeto no Google Cloud que nem todo participante terá disponível durante o desafio.
