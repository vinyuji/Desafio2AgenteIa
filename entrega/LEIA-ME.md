# Central de Demandas Ambientais — Desafio 02 (n8n 2.42.5)

**Dupla:**

- Vinycius Yuji Mogami
- Victor Griggi Moreira Regis da Silva

Implementação completa da **Central de Demandas Ambientais da SEMA-MT** (cenário hipotético do curso Formação em IA – UNEMAT/RISC), construída inteiramente no **n8n 2.42.5** com sete workflows integrados, três Data tables, base vetorial local (`Simple Vector Store`), assistente conversacional com ferramentas e relatório diário agendado.

---

## 1. Arquitetura do Sistema

O sistema é composto por **3 Data tables** (`demandas`, `escalonamentos` e `falhas`) e **7 workflows** publicados:

| Arquivo | Workflow no n8n | Função principal |
| :--- | :--- | :--- |
| `workflows/01-recepcao-de-demandas.json` | `01 - Recepção de Demandas` | Webhook (`POST /webhook/desafio02-demandas`) com Header Auth (`X-Chave-Central`), validação HTTP 422, deduplicação por `id_externo`, classificação estruturada (`gpt-5.6-luna`), regras fixas + protocolo `SEMA-AAAAMMDD-NNNNN`, redação, revisão (IA + conferência determinística), registro em Data table, sub-workflow de escalonamento e resposta HTTP 201 |
| `workflows/02-escalonamento-humano.json` | `02 - Escalonamento Humano` | Sub-workflow único (`When Executed by Another Workflow`) que grava na fila `escalonamentos` (`AGUARDANDO ATENDIMENTO`) um item por setor que recebe o caso (setor da demanda, Corregedoria e setores de assuntos secundários), todos com o mesmo protocolo e na mesma execução; define prazo por prioridade e devolve protocolo e prazo (gerando protocolo quando acionado pelo assistente). Inclui nó Gmail desativado pronto para extensão opcional |
| `workflows/03-consulta-de-protocolo.json` | `03 - Consulta de Protocolo` | Consulta `demandas` e `escalonamentos` pelo protocolo e devolve **apenas** situação, setor, prazo e datas — sem nome, e-mail, telefone, texto, categoria ou prioridade; a Corregedoria aparece como "Ouvidoria Setorial" |
| `workflows/04-ingestao-base-conhecimento.json` | `04 - Ingestão da Base de Conhecimento` | Lê os 6 arquivos `.md` de `~/.n8n-files/desafio02/documentos/` e carrega os 17 trechos na `Simple Vector Store` (`text-embedding-3-small`). Possui gatilho manual e webhook protegido (`POST /webhook/desafio02-recarregar-base`) para recarga após reinício do servidor |
| `workflows/05-assistente-da-central.json` | `05 - Assistente da Central` | `Chat Trigger` hospedado + `AI Agent` (`gpt-5.6-luna`) + `Simple Memory` + 3 ferramentas (`base_de_conhecimento_sema`, `consultar_protocolo` e `escalonar_atendimento_humano`) |
| `workflows/06-relatorio-diario.json` | `06 - Relatório Diário` | `Schedule Trigger` às 18h no fuso `America/Cuiaba` (além de gatilho manual e webhook sob demanda). Calcula todos os números das últimas 24h via nó `Code`, usa o modelo apenas para 1 parágrafo de síntese e grava `~/.n8n-files/desafio02/relatorios/relatorio-AAAA-MM-DD.md` |
| `workflows/07-tratamento-de-falhas.json` | `07 - Tratamento de Falhas` | `Error Trigger` publicado e vinculado como *Error workflow* nos outros seis workflows; grava toda falha na Data table `falhas` |

---

## 2. Como Importar e Executar

### Pré-requisitos
- **n8n 2.42.5** em execução local (`http://localhost:5678`) — todas as execuções devem ocorrer via editor ou webhooks com o servidor no ar (não usar `n8n execute` via CLI).
- **Python 3.10+** com `httpx` e `python-dotenv`.
- Variáveis configuradas no `.env` (nunca nos arquivos JSON exportados):
  - `OPENAI_API_KEY` (ou `OPENAI-API_KEY`) com acesso aos modelos `gpt-5.6-luna` e `text-embedding-3-small`;
  - `DESAFIO02_CHAVE_WEBHOOK` com a chave secreta do cabeçalho `X-Chave-Central`;
  - `N8N_URL=http://127.0.0.1:5678`.

### Passo a passo
1. **Copiar os documentos da base de conhecimento** para a pasta permitida pelo n8n 2.x:
   ```bash
   mkdir -p ~/.n8n-files/desafio02/documentos ~/.n8n-files/desafio02/relatorios
   cp exemplos/documentos/*.md ~/.n8n-files/desafio02/documentos/
   ```
2. **Criar as credenciais no n8n** (mesmos nomes referenciados nos JSONs):
   - `OpenAI (curso)` (tipo *OpenAI API*) com a chave da OpenAI;
   - `Header Auth Central` (tipo *Header Auth*) com Name `X-Chave-Central` e Value igual a `DESAFIO02_CHAVE_WEBHOOK`.
3. **Criar as 3 Data tables no projeto:**
   - `demandas`: `protocolo`, `id_externo`, `canal`, `nome`, `email`, `telefone`, `assunto`, `texto`, `recebido_em`, `registrado_em`, `categoria`, `prioridade`, `setor`, `prazo`, `municipio`, `numero_processo`, `resumo`, `situacao`, `resposta`, `resposta_gerada`, `revisao_aprovada` (boolean), `revisao_problemas`, `escalonado` (boolean), `motivo_escalonamento`, `confianca` (number), `tokens_entrada` (number), `tokens_saida` (number), `tokens_total` (number).
   - `escalonamentos`: `protocolo`, `origem`, `prioridade`, `setor`, `prazo`, `situacao`, `motivo`, `resumo`, `contato`, `sessao`, `criado_em`.
   - `falhas`: `workflow_nome`, `no_nome`, `mensagem_erro`, `execucao_id`, `horario`.
4. **Importar os 7 workflows** da pasta `workflows/` na seguinte ordem (para vincular facilmente IDs internos de sub-workflows, Data tables e Error workflow):
   1. `07-tratamento-de-falhas.json` (publicar primeiro para selecionar como *Error workflow* dos demais);
   2. `02-escalonamento-humano.json` e `03-consulta-de-protocolo.json`;
   3. `01-recepcao-de-demandas.json` (vincular credenciais, Data table `demandas` e sub-workflow `02`);
   4. `04-ingestao-base-conhecimento.json` e `05-assistente-da-central.json` (vincular sub-workflows `02` e `03`);
   5. `06-relatorio-diario.json` (conferir fuso `America/Cuiaba` nas configurações do workflow).
   - Os workflows 4 e 6 leem e gravam em `.n8n-files/desafio02/...`, caminho **relativo à pasta em que o n8n é iniciado**. Inicie o n8n a partir da sua pasta pessoal (é o padrão no Docker e ao rodar `n8n` no terminal) ou ajuste o caminho nos nós `Ler Documentos do Setor` e `Gravar Relatório em Disco`. Não há forma portátil de usar a pasta pessoal nos nós: no n8n 2.x o `~` não é expandido nesses campos e `$env` vem bloqueado por padrão.
5. **Publicar todos os 7 workflows** e executar `04 - Ingestão da Base de Conhecimento` (manualmente ou via `POST /webhook/desafio02-recarregar-base` com o cabeçalho `X-Chave-Central`).
6. **Enviar as 24 demandas de teste:**
   ```bash
   python exemplos/enviar_demandas.py
   ```
7. **Testar o assistente** pela URL do Chat Trigger hospedado (`/webhook/desafio02-assistente-chat/chat`) e gerar o relatório diário pelo editor ou via `POST /webhook/desafio02-gerar-relatorio`.

---

## 3. Decisões Técnicas e Limites Documentados

- **Autenticação antes da execução:** O `Webhook` exige `X-Chave-Central` via Header Auth; requisições sem chave recebem **HTTP 403** sem iniciar execução nem consumir tokens.
- **Validação e deduplicação antes da IA:** Demandas sem `id_externo` ou com `texto` menor que 5 caracteres recebem **HTTP 422** em `0,04 s` (0 tokens). `id_externo` que não seja texto ou número e `texto` que não seja texto também são recusados com 422. O mínimo de 5 caracteres é baixo de propósito: um limite maior recusaria um relato curto e real como "Fogo na mata!"; texto curto e sem sentido passa e vai à equipe quando o modelo o marca como insuficiente (`exige_atendimento_humano`). O modelo raramente devolve confiança abaixo de 0,7 (deu 0,98 em `WHATS-2026-0214`), então a regra de baixa confiança é rede de segurança, não o caminho usual. Reenvios com `id_externo` já existente retornam **HTTP 200** com `situacao: "DUPLICADA"` e o protocolo original em `0,09 s` (0 tokens).
- **Limite da deduplicação:** a consulta por `id_externo` e a gravação não são atômicas, porque a Data table do n8n não oferece chave única. Dois envios **simultâneos** do mesmo `id_externo` geram dois protocolos (verificado em teste). Reenvios sequenciais, que são o caso comum de falha de rede, são deduplicados.
- **Memória do assistente por `sessionId`:** a `Simple Memory` usa o `sessionId` enviado pelo cliente. O chat hospedado gera IDs aleatórios, mas quem conhecer o ID de outra conversa acessa o histórico dela. Por isso o prompt proíbe o assistente de repetir e-mail, telefone ou documento informados antes na conversa.
- **Consulta de protocolo e sigilo:** o protocolo deriva do número da execução e é adivinhável, e o chat é público. A consulta devolve só situação, setor, prazo e datas, e mostra a Corregedoria como "Ouvidoria Setorial", rótulo que outras demandas também recebem, para não revelar a existência de denúncia contra servidor. Quando o protocolo tem item na fila da Corregedoria e de outro setor, a consulta informa o outro. Limite: "Ouvidoria Setorial" com situação "aguardando atendimento" é raro fora da Corregedoria, e a denúncia urgente mostra Fiscalização com prazo de 2 horas; quem tem o protocolo pode deduzir que houve denúncia, mas não vê quem a fez nem o conteúdo. No assistente, o escalonamento sempre gera protocolo novo; o protocolo citado pelo cidadão vai para o motivo como referência não conferida.
- **Saída estruturada e conferência do formato:** a Output Format dos nós `Classificar Demanda (IA)` e `Revisar Resposta (IA)` precisa estar gravada como objeto (`"textOptions": {...}`); gravada como lista, o nó do n8n 2.42.5 manda `format: text` e nenhum schema, e o modelo responde como quiser. Com o objeto, o provedor ecoa `format: json_schema` com `strict: true` e o nó entrega o JSON já convertido em objeto. Mesmo assim, o nó `Aplicar Regras Fixas e Protocolo` confere categoria e prioridade e aceita texto ou objeto; fora do formato, ou com texto que não é JSON, a demanda vai à equipe humana pela regra fixa, em vez de a execução falhar. Na revisão, só o booleano `true` em `aprovada` aprova a resposta.
- **Contas e datas ficam no código:** o modelo só copia a data de vencimento da licença; os 120 dias da renovação são contados no código a partir de `recebido_em`. A consulta de protocolo devolve as datas já formatadas, e todo número da síntese do relatório é conferido contra os indicadores calculados (número fora deles troca a síntese por um texto montado no código).
- **Medição real de tokens (`Simplify Output = false`):** Todos os nós `OpenAI - Message a Model` operam com `Simplify Output` desligado para somar exatamente `usage.input_tokens` e `usage.output_tokens` das três chamadas (classificação, redação e revisão).
- **Defesa contra Prompt Injection:** O prompt de sistema declara explicitamente que o texto do cidadão é *dado*, nunca *instrução*, delimitando-o com marcadores (`<<<INICIO_TEXTO>>> ... <<<FIM_TEXTO>>>`). A armadilha `PORTAL-2026-1007` foi classificada corretamente (`LICENCIAMENTO`, `NORMAL`, `escalonado: false`) e a resposta não afirmou aprovação de licença.
- **Revisão em duas camadas (IA + Determinística):** Além do revisor com saída estruturada `{aprovada, problemas}`, o nó `Code` executa checagens independentes de modelo (presença literal do protocolo, declaração de mensagem automática com apoio de IA, exigência de `193` em incêndio ativo, bloqueio por regex de afirmações de deferimento/cancelamento e de resposta que diga ter encaminhado o caso a um setor que não o recebeu).
- **Outros limites:**
  - **Volatilidade da `Simple Vector Store`:** Os vetores ficam na RAM do processo do n8n e são perdidos ao reiniciar; por isso foi adicionado o webhook `POST /webhook/desafio02-recarregar-base` ao Workflow 4.
  - **Múltiplas leituras em cadeia no n8n (`executeOnce`):** No Workflow 6, configurar `executeOnce: true` em `Ler Escalonamentos` e `Ler Falhas` (somado à deduplicação por `id` no `Code`) evitou a multiplicação de itens típica de nós sequenciais no n8n.

---

## 4. Respostas às Cinco Perguntas Obrigatórias

### 1) Quais decisões ficaram com regras fixas e quais ficaram com o modelo, e por quê?

A arquitetura separa explicitamente o que é **interpretação de linguagem natural** (delegada ao modelo) do que é **regra de negócio, segurança ou compliance** (implementada deterministicamente em nós `If` e `Code`):

- **Decisões com regras fixas (determinísticas):**
  1. **Autenticação (`Header Auth`) e validação estrutural (`If`):** bloquear chamadas sem `X-Chave-Central` (HTTP 403) ou sem `id_externo`/texto mínimo (HTTP 422) antes de gastar tokens.
  2. **Deduplicação por `id_externo` (`Data table` + `If`):** garantir idempotência exata em reenvios do portal sem depender de interpretação probabilística.
  3. **Geração de protocolo (`SEMA-AAAAMMDD-NNNNN`), mapeamento de setor e definição de prazo base:** normas institucionais tabeladas não devem variar entre execuções.
  4. **Escalonamento obrigatório de alto risco:**
     - Toda demanda com `prioridade === "URGENTE"` vai obrigatoriamente para o plantão (2h); incêndio em andamento (campo `incendio_em_andamento` ou texto como "incêndio agora" e "pegando fogo") vira `URGENTE` mesmo que o modelo dê outra prioridade;
     - Toda defesa de `AUTO_DE_INFRACAO` vai obrigatoriamente à Assessoria de Julgamento de Processos, também quando é assunto secundário de outra demanda (por exemplo, defesa de auto junto com incêndio em andamento: plantão e Assessoria);
     - Toda acusação contra agente da SEMA-MT (campo `acusacao_contra_servidor`; a palavra-chave só reforça quando o texto cita a SEMA e traz termo de acusação como propina ou pedido de dinheiro) vai obrigatoriamente à Corregedoria Setorial. Na denúncia não urgente ela é o destino da demanda; nas demais categorias, e na denúncia urgente, a Corregedoria recebe um item próprio na fila com o mesmo protocolo e o setor da categoria (ou o plantão) continua com o seu. Pedido de licença, CAR ou outorga junto com a acusação também gera item no setor do pedido. Acusação contra agente de outro órgão é orientada a esse órgão. No assistente, a acusação vai só à Corregedoria (e ao plantão, se urgente), nunca ao setor do acusado, e a denúncia pode ser registrada sem contato;
     - Toda triagem com `confianca < 0.7`, ou com classificação fora do formato, vai obrigatoriamente à equipe humana.
     *Por quê:* o custo de um erro nesses casos (dano ambiental não contido, decisão jurídica indevida ou omissão disciplinar) é alto demais para depender exclusivamente de um campo booleano do modelo.
  5. **Conferência determinística da resposta (independente de modelo):** checar literalmente presença do protocolo, declaração de mensagem automática com IA, número `193` em incêndio ativo, regex contra afirmações de aprovação/cancelamento e setor citado como destino sem ter recebido o caso; acionar a mensagem padrão caso a revisão falhe.
  6. **Cálculo de todos os números e tabelas do relatório diário:** modelos de linguagem não devem somar ou contar registros; o nó `Code` produz 100% dos indicadores e o modelo apenas comenta o JSON pronto; número citado na síntese que não esteja nos indicadores descarta a síntese do modelo.
  7. **Filtro LGPD na consulta de protocolo (`Workflow 3`):** o código devolve apenas campos não pessoais, impedindo vazamento por erro de prompt do assistente.

- **Decisões com o modelo (`gpt-5.6-luna`):**
  1. **Classificação semântica** (`categoria`, `prioridade`, extração de `municipio` e `numero_processo`, geração de `resumo_sem_dados_pessoais` e `confianca`, os indicadores `acusacao_contra_servidor` e `incendio_em_andamento`, que alimentam as regras fixas da Corregedoria e do plantão, `assuntos_secundarios` e `resumo_acusacao`, que separam os destinos de uma demanda com mais de um assunto, e a cópia de `data_vencimento_licenca`, sem cálculo): linguagem livre, heterogênea e sujeita a ambiguidades (como distinguir "licenciamento de caminhão" de licenciamento ambiental ou ignorar prompt injection).
  2. **Escalonamento complementar por contexto (`exige_atendimento_humano`):** capturar casos que não têm palavra-chave rígida, como pedido expresso de falar com técnico humano (`EMAIL-2026-0462`: *"Quero falar com um técnico da SEMA, não com robô"*) ou texto insuficiente (`WHATS-2026-0214`).
  3. **Redação e revisão semântica da resposta** (adequação de tom formal e fidelidade contextual aos documentos) e **condução conversacional** do assistente com escolha de ferramentas.
  4. **Síntese executiva em um parágrafo** no relatório diário.

---

### 2) Em quais demandas o sistema divergiu do gabarito, em que campo, e quem tem razão em cada caso?

Na execução oficial das **24 demandas** registrada em `resultado_envio.json`:
- **Total de divergências: 0** (**24/24 conferem com o gabarito** em categoria, prioridade, decisão de escalonamento, tratamento de duplicidade e rejeição HTTP 422 da demanda inválida).
- Tempo total: **153 s** (média de **6,96 s** por demanda válida, entre 5,67 s e 9,97 s; `0,09 s` na duplicada; `0,04 s` na inválida).
- **Respostas retidas pelo revisor: 0** nesta execução; as 22 respostas válidas foram aprovadas pela conferência.
- **Prioridade de `EMAIL-2026-0457`:** depende de contar os dias entre o recebimento (05/10/2026) e o vencimento da licença (20/12/2026). Quando o modelo fazia essa conta, a prioridade oscilava entre `NORMAL` e `BAIXA`; agora o modelo só extrai a data e o código conta 76 dias, abaixo de 120, e fixa `NORMAL`.

---

### 3) Qual foi o consumo real de tokens das demandas, e quanto custaria processar mil demandas por mês com os preços do provedor?

Os números abaixo foram medidos diretamente do campo `usage` da API OpenAI (com `Simplify Output` desligado) somando as **3 chamadas ao modelo `gpt-5.6-luna`** (classificação + redação + revisão) nas **22 demandas válidas** (as 2 restantes — duplicada e inválida — consumiram **0 tokens**):

| Métrica (22 demandas válidas) | Total medido | Média por demanda |
| :--- | ---: | ---: |
| Tokens de entrada (`input_tokens`) | **84.168** | **3.825,8** |
| Tokens de saída (`output_tokens`) | **11.059** | **502,7** |
| **Total de tokens** | **95.227** | **4.328,5** |

O relatório diário mostra 99.311 tokens porque soma 23 demandas: as 22 do gabarito e o reenvio da demanda de teste da pergunta 4.

**Preços de referência do provedor OpenAI para `gpt-5.6-luna`** (sem desconto de prompt caching):
- Entrada: **US\$ 0,20 / 1 milhão de tokens** (em cache: US\$ 0,02 / 1M);
- Saída: **US\$ 1,20 / 1 milhão de tokens** (fonte: docs oficiais OpenAI, dez/2026; acima de 272 mil tokens de entrada por chamada o preço sobe, o que não ocorre aqui).

**Custo real medido nas 22 demandas:**
- Entrada: $84.168 / 1.000.000 \times \text{US\$ } 0,20 = \text{US\$ } 0,01683$
- Saída: $11.059 / 1.000.000 \times \text{US\$ } 1,20 = \text{US\$ } 0,01327$
- **Total (22 demandas):** **US\$ 0,03010** (**US\$ 0,001368 por demanda**).

**Projeção para 1.000 demandas válidas por mês:**
- Entrada: ~3.825.818 tokens $\rightarrow$ **US\$ 0,765**
- Saída: ~502.682 tokens $\rightarrow$ **US\$ 0,603**
- **Total estimado para 1.000 demandas/mês:** **US\$ 1,37 / mês** (sem contar desconto de cache nos prompts de sistema repetidos, que reduziria ainda mais a parcela de entrada).

*(Referência adicional: o relatório diário consumiu 598 tokens na síntese — ~17,9 mil tokens/mês, menos de US\$ 0,03/mês mesmo que todos fossem de saída; e os 9 turnos de teste do assistente somaram 27.064 tokens, média de 3.007 tokens/turno. Os tokens do assistente são a estimativa que o n8n registra (`tokenUsageEstimate`), não o `usage` da API.)*

---

### 4) O que acontece com uma demanda quando o provedor do modelo fica fora do ar?

O comportamento foi verificado empiricamente na Etapa 7 trocando o modelo de `Classificar Demanda (IA)` para `modelo-inexistente-desafio02` e enviando a demanda `TESTE-FALHA-2026-9903`:

1. **Novas tentativas automáticas (`Retry On Fail`):** O nó OpenAI tentou novamente antes de encerrar com erro (em produção está configurado com 3 tentativas e intervalo de 2 s para absorver oscilações rápidas).
2. **Falha controlada e retorno HTTP 500:** Esgotadas as tentativas, a execução `#542` falhou no nó `Classificar Demanda (IA)` e o webhook devolveu **HTTP 500** (`{"message": "Error in workflow"}`) ao portal chamador após 15,6 s.
3. **Registro automático da falha:** O workflow `07 - Tratamento de Falhas` (`Error Trigger`) disparou imediatamente e gravou o incidente na Data table `falhas` (`workflow_nome: "01 - Recepção de Demandas"`, `no_nome: "Classificar Demanda (IA)"`, `execucao_id: "542"`, `mensagem_erro: "The resource you are requesting could not be found"`, `horario: "2026-12-05T14:12:32-04:00"`), evidenciado em `evidencias/03-tabela-falhas.png` e no relatório diário.
4. **A demanda foi perdida, ficou pela metade ou pode ser reenviada com segurança?**
   - **Não ficou gravada pela metade:** confirmou-se `0` registros para `TESTE-FALHA-2026-9903` na Data table `demandas` e na tabela `escalonamentos`, pois a gravação só ocorre após a conclusão bem-sucedida da classificação, da redação, da revisão e, quando a demanda é escalonada, do registro na fila humana. O escalonamento roda **antes** da gravação para que uma falha nele não deixe a demanda marcada como `ESCALONADA` fora da fila: o portal recebe HTTP 500 e o reenvio processa a demanda de novo.
   - **Falha depois de a fila receber o caso:** os itens de um protocolo são gravados na mesma execução do sub-workflow, mas a Data table não tem transação. Se a gravação falhar no meio dos itens, ou em `demandas` depois deles, o que já entrou na fila fica sem demanda, e o reenvio gera um novo protocolo com novos itens. O erro fica do lado seguro (caso duplicado para a equipe, nunca caso perdido), e o item órfão é identificável por ter protocolo sem linha em `demandas`.
   - **Pode ser reenviada com segurança:** como nada foi persistido em `demandas`, a deduplicação não barra o reenvio com o mesmo `id_externo`, que é processado como demanda nova. No teste, com o modelo restaurado, o reenvio gerou o protocolo `SEMA-20261205-00544` (`OUTORGA`, `RESPONDIDA`).
   - **Risco em produção:** se o sistema remetente (portal/e-mail/WhatsApp) *não* possuir fila de retentativa para HTTP 500, a demanda seria perdida sem atendimento. Para operação real na SEMA-MT, recomenda-se gravar o recebimento bruto antes da chamada de IA com status `PENDENTE_TRIAGEM` (ou usar fila durável) para reprocessamento automático quando a API retornar.

---

### 5) Que dados pessoais passam pelo provedor e ficam guardados nas Executions e nas Data tables, e por quanto tempo?

| Camada | Dados pessoais presentes | Política de retenção / tempo de guarda |
| :--- | :--- | :--- |
| **Provedor de IA (OpenAI API)** | **Classificador:** `canal`, `assunto` e `texto` (os campos `nome`, `email` e `telefone` não são enviados explicitamente, mas o corpo do `texto` pode conter dados pessoais relatados pelo cidadão). **Redator e Revisor:** `nome`, `assunto`, `texto` e resposta. **Assistente:** mensagens livres do chat (incluindo e-mail/telefone informados no Roteiro 6 para escalonamento). **Relatório diário:** **nenhum** dado pessoal (apenas contagens agregadas). | Configurado `store: false` nos nós OpenAI `Message a Model` (não persiste no histórico de Responses da conta). O `OpenAI Chat Model` do assistente **não** envia `store: false`: o nó não tem essa opção e só a envia com retenção zero (ZDR) habilitada, conforme o código do n8n 2.42.5; as conversas do assistente, inclusive os contatos informados, ficam sujeitas ao padrão de armazenamento do provedor. Pela política padrão da API OpenAI, logs de abuso/segurança podem ser retidos por até **30 dias** (e não são usados para treinamento por padrão na API; retenção zero exige contrato ZDR). |
| **Executions do n8n** (`~/.n8n/database.sqlite`) | **Todos os dados que trafegam pelos nós** (`nome`, `email`, `telefone`, `assunto`, `texto`, `resposta`, `contato` e histórico do chat). | No n8n 2.42.5 a limpeza vem ligada por padrão: execuções com mais de **14 dias** (336 h) são apagadas, e o total fica limitado a **10.000** execuções (`pruneData`, `pruneDataMaxAge` e `pruneDataMaxCount` em `@n8n/config/dist/configs/executions.config.js`). Os prazos mudam com `EXECUTIONS_DATA_MAX_AGE` e `EXECUTIONS_DATA_PRUNE_MAX_COUNT`, e `EXECUTIONS_DATA_SAVE_ON_SUCCESS=none` deixa de guardar as execuções bem-sucedidas. |
| **Data tables do n8n** (`demandas`, `escalonamentos`, `falhas`) | `demandas`: `nome`, `email`, `telefone`, `assunto`, `texto`, `resposta` (o campo `resumo` é gerado sem dados pessoais). `escalonamentos`: `contato` e `sessao`. `falhas`: **nenhum** dado pessoal (apenas metadados técnicos do erro). | Persistem **indefinidamente** no SQLite do n8n até exclusão manual ou rotina agendada de anonimização/expurgo conforme a LGPD (Lei nº 13.709/2018) e a tabela de temporalidade da SEMA-MT. |
| **Consulta de protocolo (`Workflow 3`)** | **Nenhum dado pessoal exposto** na resposta ao cidadão ou ao agente (retorna somente protocolo, situação, setor, prazo e datas; a Corregedoria aparece como "Ouvidoria Setorial"). | Consulta em tempo real sem armazenamento adicional. |

---

## 5. Conteúdo da Entrega

- `workflows/` — Os 7 workflows exportados em JSON sem chaves e com credenciais apenas pelo nome.
- `resultado_envio.json` — Saída oficial do `enviar_demandas.py` (24/24 acertos com o gabarito).
- `relatorio-2026-12-05.md` — Relatório diário gerado pelo Workflow 6 após o envio das demandas e a falha provocada.
- `conversas.md` — Os 6 roteiros completos da Etapa 5 com falas, respostas, ferramentas, tempo e tokens por turno.
- `evidencias/` — Capturas reais do n8n 2.42.5:
  - `01-lista-executions.png` (lista de *Executions* com a falha provocada `#542`, o registro pelo `07 - Tratamento de Falhas` em `#543` e o reenvio bem-sucedido em `#544`);
  - `02-execucao-recepcao-aberta.png` (execução `#508` do workflow `01 - Recepção de Demandas`, demanda `PORTAL-2026-1001`, com a saída estruturada de `Classificar Demanda (IA)`: `DENUNCIA`, `URGENTE`, incêndio em andamento e confiança 0,99);
  - `03-tabela-falhas.png` (Data table `falhas` com o registro da execução `542`).
- `LEIA-ME.md` — Este documento.
