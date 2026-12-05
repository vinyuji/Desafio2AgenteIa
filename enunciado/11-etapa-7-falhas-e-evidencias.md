# Etapa 7 - Tratamento de falhas e evidências

Crie o workflow de falhas com o **Error Trigger** e um registro em Data table com nome do workflow, nó, mensagem de erro, número da execução e horário. Selecione-o como **Error workflow** nas configurações dos demais workflows e publique-o, porque na versão 2.42.5 um workflow de erros não publicado não é chamado. Ative também, nos nós do modelo, a nova tentativa em caso de falha (**Retry On Fail**), para que uma instabilidade momentânea do provedor não vire erro.

Provoque uma falha de propósito, trocando o nome do modelo do nó de classificação por um inexistente, envie uma demanda nova e confirme o registro na tabela de falhas. Restaure o modelo em seguida e responda, no `LEIA-ME.md`, o que acontece com essa demanda: ela foi perdida, ficou registrada pela metade ou pode ser reenviada com segurança. Por fim, exporte os sete workflows em JSON pelo menu **Download** ou pela interface de programação (API, *Application Programming Interface*) pública do n8n, e confira que nenhum arquivo traz chave de acesso.

> **Atenção:** O comando `n8n execute` da interface de linha de comando roda em um processo separado, no qual as Data tables vêm desativadas e a Simple Vector Store não é a do servidor. Por isso, todas as execuções deste desafio devem ser feitas pelo editor ou pelos webhooks, com o servidor no ar.
