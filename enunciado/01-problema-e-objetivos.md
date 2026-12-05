# Problema

A Secretaria de Estado de Meio Ambiente de Mato Grosso (SEMA-MT) decidiu reunir em uma única central de atendimento as demandas que hoje chegam espalhadas pelo portal, pelo e-mail institucional e pelo WhatsApp. O volume é alto e heterogêneo: pedidos de licenciamento ambiental, dúvidas sobre o Cadastro Ambiental Rural (CAR), pedidos de outorga de uso de água, defesas de auto de infração, pedidos de acesso à informação e, sobretudo, denúncias. Uma parte dessas denúncias relata incêndio, desmatamento ou vazamento acontecendo no momento, e cada hora de atraso na triagem significa dano ambiental que poderia ter sido contido.

A equipe da central é pequena e não programa, mas a Secretaria já tem um servidor do n8n instalado. A chefia pediu um sistema que receba cada demanda, a classifique e registre com protocolo, responda ao cidadão em linguagem formal sem prometer o que não pode cumprir, envie à equipe humana os casos que não podem ser tratados automaticamente e produza, todo fim de tarde, um relatório do dia. Pediu também um assistente de conversa que oriente o cidadão com base nos documentos do setor e informe o andamento de uma demanda pelo número de protocolo.

A pergunta que este desafio responde é se os recursos estudados nas Aulas 13 a 16, combinados em um conjunto de workflows do n8n, dão conta dessa central sem uma linha de programação fora da ferramenta. A resposta precisa ser demonstrada com execuções reais, números medidos e o registro honesto do que o sistema não decide sozinho. O desafio é feito inteiramente no n8n 2.42.5, com nós Code quando a lógica exigir, e dispensa LangFlow, OpenCode e scripts Python próprios.

## Objetivos

- Integrar em um conjunto de workflows do n8n a recepção, a classificação com IA, o registro, a resposta, o escalonamento, o relatório e o atendimento conversacional estudados nas Aulas 13 a 16
- Expor um ponto de entrada protegido por chave e validar os dados recebidos antes de gastar chamadas ao modelo
- Combinar regras fixas e decisões do modelo na triagem, deixando explícito o que cada uma decide
- Construir um assistente com memória, base de conhecimento e ferramentas que consulte o andamento pelo protocolo sem expor dados pessoais
- Tratar falhas, medir tempo e consumo de tokens pelas Executions e documentar os limites do sistema
