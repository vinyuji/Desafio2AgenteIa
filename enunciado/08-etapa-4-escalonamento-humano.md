# Etapa 4 - Escalonamento humano

Construa o escalonamento como um workflow separado, iniciado por **When Executed by Another Workflow**, com entradas para protocolo, origem, prioridade, motivo, resumo, contato e sessão. O workflow registra o caso na Data table de escalonamentos com a situação `AGUARDANDO ATENDIMENTO` e o prazo correspondente à prioridade, e devolve protocolo e prazo a quem o chamou. Quando a chamada vier do assistente, sem protocolo prévio, o próprio sub-workflow gera um protocolo de atendimento.

A recepção chama esse workflow pelo nó **Execute Sub-workflow** sempre que a demanda for escalonada, e o assistente da Etapa 5 o chama como ferramenta. Ter um único ponto de registro garante que a fila humana seja a mesma, qualquer que seja o canal de origem. A notificação da equipe por e-mail pode ficar no workflow como nó **Gmail** desativado, a ser ligado na extensão opcional.
