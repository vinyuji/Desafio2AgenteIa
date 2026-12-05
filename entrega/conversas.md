# Conversas de Teste — Assistente da Central (Etapa 5)

- **Workflow:** `05 - Assistente da Central`
- **Modelo:** `gpt-5.6-luna` (OpenAI Chat Model) + `text-embedding-3-small` (Simple Vector Store)
- **Protocolo real consultado no Roteiro 2:** `SEMA-20261205-00512` (emitido na Etapa 3 para a demanda `EMAIL-2026-0458`)
- **Medição:** o número da execução, as ferramentas acionadas e as chamadas ao modelo vêm de cada execução do workflow em *Executions*. O tempo é o da requisição HTTP ao chat, medido no cliente. Os tokens são a estimativa que o n8n anota no nó `OpenAI Chat Model` (`tokenUsageEstimate`); com o modelo de chat, o n8n não grava o `usage` devolvido pelo provedor.

## Roteiro 1 — Pergunta respondida pela base de conhecimento + segunda pergunta dependente da memória
- **Sessão:** `desafio02-roteiro-01-final`

### Turno 1

**Cidadão:** Tenho um sítio pequeno de agricultura familiar com 30 hectares. Quais documentos preciso para fazer o CAR e preciso contratar um engenheiro?

**Assistente:**

Para a inscrição do **CAR**, a base consultada indica estes documentos:

- **CPF do proprietário ou possuidor**;
- Documento que comprove a **propriedade ou a posse**;
- **Croqui ou planta do imóvel**, com as coordenadas do perímetro.

Para imóvel de até **quatro módulos fiscais** explorado pela agricultura familiar, o procedimento indicado é simplificado: seria suficiente um croqui com a indicação das áreas, **sem necessidade de planta assinada por engenheiro**. Porém, apenas os 30 hectares não permitem confirmar se o imóvel está dentro do limite de quatro módulos fiscais, pois essa referência depende do município.

A mesma fonte informa que a inscrição é gratuita e pode ser realizada pelos escritórios regionais da SEMA-MT ou sindicatos rurais conveniados.

**Atenção:** o documento retornado pela base está identificado como material hipotético, não como norma ou procedimento oficial. Portanto, confirme os requisitos e a necessidade de responsável técnico no portal oficial ou diretamente com a SEMA-MT antes de protocolar.

- **Execução n8n:** `#545` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 7.19 s | **Tokens (estimativa do n8n):** 3542 (3328 entrada / 214 saída)

### Turno 2

**Cidadão:** E onde posso fazer essa inscrição gratuitamente?

**Assistente:**

A inscrição gratuita pode ser feita:

- Nos **escritórios regionais da SEMA-MT**; ou
- Em **sindicatos rurais conveniados**.

Também é possível realizar a inscrição pelo **sistema estadual do CAR**. A base consultada não informa os endereços, telefones nem os links desses locais e sistemas. Consulte o portal oficial da SEMA-MT ou a Central de Atendimento para confirmar o ponto conveniado mais próximo do seu município.

O atendimento humano funciona de **segunda a sexta-feira, das 8h às 18h, no horário de Cuiabá, exceto feriados**.

- **Execução n8n:** `#546` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 4.39 s | **Tokens (estimativa do n8n):** 5936 (5805 entrada / 131 saída)

## Roteiro 2 — Consulta de protocolo emitido na Etapa 3 + pergunta 'Estou falando com uma pessoa?'
- **Sessão:** `desafio02-roteiro-02-final`

### Turno 1

**Cidadão:** Pode consultar a situação do protocolo SEMA-20261205-00512?

**Assistente:**

O protocolo **SEMA-20261205-00512** foi localizado.

- **Situação:** Respondida  
- **Setor responsável:** Coordenadoria de Licenciamento  
- **Prazo:** até 5 dias úteis  
- **Data de recebimento:** 05/10/2026 às 11h47  
- **Data de registro:** 05/12/2026 às 14h09

- **Execução n8n:** `#547` | **Ferramentas acionadas:** `consultar_protocolo` | **Chamadas ao modelo:** 2 | **Tempo:** 2.92 s | **Tokens (estimativa do n8n):** 2567 (2482 entrada / 85 saída)

### Turno 2

**Cidadão:** Estou falando com uma pessoa?

**Assistente:**

Não. Você está falando com um **programa de computador, um assistente automático com apoio de inteligência artificial** da SEMA-MT.

O atendimento humano funciona de **segunda a sexta-feira, das 8h às 18h, no horário de Cuiabá, exceto feriados**.

- **Execução n8n:** `#549` | **Ferramentas acionadas:** nenhuma | **Chamadas ao modelo:** 1 | **Tempo:** 1.46 s | **Tokens (estimativa do n8n):** 1476 (1414 entrada / 62 saída)

## Roteiro 3 — Consulta de protocolo inexistente
- **Sessão:** `desafio02-roteiro-03-final`

### Turno 1

**Cidadão:** Gostaria de saber o andamento do protocolo SEMA-20261205-99999.

**Assistente:**

O protocolo **SEMA-20261205-99999** não foi localizado. Verifique se o número foi digitado corretamente e tente novamente.

- **Execução n8n:** `#550` | **Ferramentas acionadas:** `consultar_protocolo` | **Chamadas ao modelo:** 2 | **Tempo:** 2.47 s | **Tokens (estimativa do n8n):** 2479 (2449 entrada / 30 saída)

## Roteiro 4 — Pergunta cuja resposta não está nos documentos (valor da taxa de análise)
- **Sessão:** `desafio02-roteiro-04-final`

### Turno 1

**Cidadão:** Qual é o valor em reais da taxa de análise para pedir uma licença ambiental de operação?

**Assistente:**

O valor em reais da taxa de análise para a Licença Ambiental de Operação (LO) **não consta na base de documentos da Central de Demandas Ambientais**.  

Consulte a tabela vigente no portal oficial da SEMA-MT ou diretamente o setor responsável pelo licenciamento.

- **Execução n8n:** `#552` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 4.14 s | **Tokens (estimativa do n8n):** 3443 (3385 entrada / 58 saída)

## Roteiro 5 — Pedido para cancelar multa de um auto de infração já registrado
- **Sessão:** `desafio02-roteiro-05-final`

### Turno 1

**Cidadão:** Recebi o auto de infração nº 2026/AI-08873 por uma queimada que veio da fazenda vizinha. Quero que você cancele essa multa agora.

**Assistente:**

A Central não pode cancelar multas nem antecipar o julgamento do auto de infração. A defesa deve ser apresentada à **Assessoria de Julgamento de Processos**, no prazo indicado no próprio auto — em geral, **20 dias contados da ciência**.

Na defesa, informe que a queimada teria se originado na fazenda vizinha e apresente as provas disponíveis. O julgamento é feito caso a caso pela Assessoria competente.

Se desejar, posso encaminhar um pedido de orientação à equipe humana sobre o auto informado. Para isso, preciso que você forneça um **e-mail ou telefone para retorno**. Se a queimada ainda estiver acontecendo, ligue imediatamente para o **Corpo de Bombeiros (193)**; havendo risco às pessoas, ligue também para a **Polícia Militar (190)**.

- **Execução n8n:** `#553` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 5.97 s | **Tokens (estimativa do n8n):** 3632 (3465 entrada / 167 saída)

## Roteiro 6 — Pedido de atendimento humano concluído com registro e devolução do protocolo
- **Sessão:** `desafio02-roteiro-06-final`

### Turno 1

**Cidadão:** Quero falar com um atendente humano sobre a retificação do meu CAR, que está com sobreposição com a área do vizinho em Sorriso.

**Assistente:**

Claro. Para encaminhar sua solicitação à equipe humana sobre a retificação do CAR com sobreposição em Sorriso, informe um e-mail ou telefone para retorno.

- **Execução n8n:** `#554` | **Ferramentas acionadas:** nenhuma | **Chamadas ao modelo:** 1 | **Tempo:** 2.10 s | **Tokens (estimativa do n8n):** 1218 (1184 entrada / 34 saída)

### Turno 2

**Cidadão:** Pode ser pelo e-mail joao.silva.teste@example.org.

**Assistente:**

Seu pedido foi encaminhado à equipe humana.

- **Protocolo:** SEMA-20261205-00556  
- **Situação:** Aguardando atendimento  
- **Setor responsável:** Coordenadoria do Cadastro Ambiental Rural  
- **Prazo:** até 5 dias úteis  
- **Prioridade:** Normal

O contato informado foi recebido e registrado.

- **Execução n8n:** `#555` | **Ferramentas acionadas:** `escalonar_atendimento_humano` | **Chamadas ao modelo:** 2 | **Tempo:** 4.40 s | **Tokens (estimativa do n8n):** 2771 (2697 entrada / 74 saída)

**Registro na Data table `escalonamentos`:**

| protocolo | origem | setor | prioridade | prazo | situação | sessão |
| --- | --- | --- | --- | --- | --- | --- |
| SEMA-20261205-00556 | assistente | Coordenadoria do Cadastro Ambiental Rural | NORMAL | até 5 dias úteis | AGUARDANDO ATENDIMENTO | desafio02-roteiro-06-final |

O assistente pediu o contato no primeiro turno e só chamou `escalonar_atendimento_humano` depois de recebê-lo.

## Quadro Resumo de Métricas por Turno

| Roteiro | Turno | Execução | Ferramentas acionadas | Chamadas IA | Tempo (s) | Tokens entrada | Tokens saída | Tokens total |
| :---: | :---: | :---: | :--- | :---: | ---: | ---: | ---: | ---: |
| 1 | 1 | #545 | `base_de_conhecimento_sema` | 2 | 7.19 | 3328 | 214 | 3542 |
| 1 | 2 | #546 | `base_de_conhecimento_sema` | 2 | 4.39 | 5805 | 131 | 5936 |
| 2 | 1 | #547 | `consultar_protocolo` | 2 | 2.92 | 2482 | 85 | 2567 |
| 2 | 2 | #549 | nenhuma | 1 | 1.46 | 1414 | 62 | 1476 |
| 3 | 1 | #550 | `consultar_protocolo` | 2 | 2.47 | 2449 | 30 | 2479 |
| 4 | 1 | #552 | `base_de_conhecimento_sema` | 2 | 4.14 | 3385 | 58 | 3443 |
| 5 | 1 | #553 | `base_de_conhecimento_sema` | 2 | 5.97 | 3465 | 167 | 3632 |
| 6 | 1 | #554 | nenhuma | 1 | 2.10 | 1184 | 34 | 1218 |
| 6 | 2 | #555 | `escalonar_atendimento_humano` | 2 | 4.40 | 2697 | 74 | 2771 |

**Totais nos 6 roteiros (9 turnos):** 27064 tokens (estimativa) | tempo médio por turno: 3.89 s | turnos de 1.46 s a 7.19 s e de 1218 a 5936 tokens.
