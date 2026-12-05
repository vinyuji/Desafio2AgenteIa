# Extensões Opcionais

Para quem terminar antes do prazo, cada extensão abaixo aprofunda um tema específico:

- **Canais Google.** Troque o webhook por um **Gmail Trigger** na caixa da central, envie as respostas aprovadas pelo nó **Gmail**, grave o relatório em uma planilha com **Google Sheets** e leia os documentos da base a partir de uma pasta do **Google Drive**. A Aula 14 descreve o cadastro do cliente OAuth no Google Cloud e o modo de teste, cujos tokens expiram em sete dias.
- **Formulário próprio.** Acrescente um **n8n Form Trigger** como segunda entrada, para o cidadão que não usa o portal, e faça as duas entradas convergirem para o mesmo fluxo de classificação.
- **Aprovação humana das respostas retidas.** Em vez de enviar a mensagem padrão, faça o workflow aguardar a decisão de um servidor, por um formulário do n8n ou pela operação **Send and Wait for Response** do Gmail, e só então envie o texto aprovado ou corrigido.
- **Atualização de situação.** Crie um workflow que permita ao servidor mudar a situação de uma demanda e confira que o assistente passa a informar a situação nova pelo protocolo.
- **Protocolo sequencial.** Substitua o protocolo derivado da execução por um contador guardado em Data table, e discuta o que acontece quando duas demandas chegam ao mesmo tempo.
