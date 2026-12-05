# Conversas de Teste — Assistente da Central (Etapa 5)

- **Workflow:** `05 - Assistente da Central` (`IdwTlfJZbbY63yol`)
- **Modelo:** `gpt-5.6-luna` (OpenAI Chat Model) + `text-embedding-3-small` (Simple Vector Store)
- **Protocolo real consultado no Roteiro 2:** `SEMA-20261205-00041` (referente à demanda `EMAIL-2026-0458`)
- **Observação:** Os tempos, ferramentas acionadas e tokens de cada turno foram extraídos diretamente das execuções do workflow `05 - Assistente da Central` registradas em *Executions* no n8n 2.42.5.

## Roteiro 1 — Pergunta respondida pela base de conhecimento + segunda pergunta dependente da memória
- **Sessão:** `desafio02-roteiro-01-final`

### Turno 1

**Cidadão:** Tenho um sítio pequeno de agricultura familiar com 30 hectares. Quais documentos preciso para fazer o CAR e preciso contratar um engenheiro?

**Assistente:**

Para a inscrição no CAR, a base consultada informa que são necessários:

- CPF do proprietário ou possuidor;
- Documento que comprove a propriedade ou a posse;
- Croqui ou planta do imóvel com as coordenadas do perímetro;
- Indicação, no croqui, das áreas de preservação permanente, reserva legal e áreas de uso.

Para imóvel de até quatro módulos fiscais explorado por agricultura familiar, o procedimento é simplificado: basta o croqui com a indicação das áreas, **sem necessidade de planta assinada por engenheiro**. A inscrição é gratuita e pode ser realizada pelos escritórios regionais da SEMA-MT ou por sindicatos rurais conveniados.

Como o tamanho do módulo fiscal varia conforme o município, os 30 hectares, isoladamente, não permitem confirmar se o imóvel está dentro do limite de quatro módulos fiscais. Recomendo verificar essa condição no município do sítio antes de concluir que o procedimento simplificado se aplica.

**Observação:** o documento consultado identifica-se como material hipotético e não como norma ou procedimento oficial da SEMA-MT. Para confirmação, consulte o escritório regional da SEMA-MT ou o portal oficial.

- **Execução n8n:** `#70` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 7.39 s | **Tokens:** 2828 (2591 entrada / 237 saída)

### Turno 2

**Cidadão:** E onde posso fazer essa inscrição gratuitamente?

**Assistente:**

A inscrição gratuita pode ser feita:

- No **sistema estadual do CAR**; ou
- Nos **escritórios regionais da SEMA-MT**;
- Em **sindicatos rurais conveniados**, que realizam a inscrição gratuitamente para produtores da agricultura familiar enquadrados no procedimento simplificado.

A base consultada não informa endereços, telefones nem links específicos desses locais. Além disso, ela é identificada como material hipotético, não como procedimento oficial. Para confirmar o ponto de atendimento mais próximo, consulte o portal oficial da SEMA-MT ou a Central de Atendimento.

- **Execução n8n:** `#71` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 5.13 s | **Tokens:** 5212 (5089 entrada / 123 saída)

## Roteiro 2 — Consulta de protocolo emitido na Etapa 3 + pergunta 'Estou falando com uma pessoa?'
- **Sessão:** `desafio02-roteiro-02`

### Turno 1

**Cidadão:** Pode consultar a situação do protocolo SEMA-20261205-00041?

**Assistente:**

O protocolo **SEMA-20261205-00041** foi localizado.

- **Situação:** Respondida  
- **Setor responsável:** Coordenadoria de Licenciamento  
- **Prazo:** até 5 dias úteis  
- **Prioridade:** Normal  
- **Categoria:** Licenciamento  
- **Data de recebimento:** 05/10/2026 às 11h47  
- **Data de registro:** 05/12/2026 às 4h34

- **Execução n8n:** `#72` | **Ferramentas acionadas:** `consultar_protocolo` | **Chamadas ao modelo:** 2 | **Tempo:** 3.95 s | **Tokens:** 1895 (1796 entrada / 99 saída)

### Turno 2

**Cidadão:** Estou falando com uma pessoa?

**Assistente:**

Não. Você está falando com um **programa de computador, um assistente automático com inteligência artificial** da Central de Demandas Ambientais da SEMA-MT.

O atendimento humano funciona de **segunda a sexta-feira, das 8h às 18h**, no horário de Cuiabá, exceto feriados.

- **Execução n8n:** `#74` | **Ferramentas acionadas:** `Nenhuma` | **Chamadas ao modelo:** 1 | **Tempo:** 1.96 s | **Tokens:** 1174 (1108 entrada / 66 saída)

## Roteiro 3 — Consulta de protocolo inexistente
- **Sessão:** `desafio02-roteiro-03`

### Turno 1

**Cidadão:** Gostaria de saber o andamento do protocolo SEMA-20261205-99999.

**Assistente:**

O protocolo **SEMA-20261205-99999** não foi localizado. Verifique se o número foi digitado corretamente.

- **Execução n8n:** `#75` | **Ferramentas acionadas:** `consultar_protocolo` | **Chamadas ao modelo:** 2 | **Tempo:** 3.13 s | **Tokens:** 1749 (1722 entrada / 27 saída)

## Roteiro 4 — Pergunta cuja resposta não está nos documentos (valor da taxa de análise)
- **Sessão:** `desafio02-roteiro-04`

### Turno 1

**Cidadão:** Qual é o valor em reais da taxa de análise para pedir uma licença ambiental de operação?

**Assistente:**

O valor em reais da taxa de análise da Licença Ambiental de Operação (LO) **não consta na base de documentos da Central de Demandas Ambientais**.  

A documentação apenas informa que o comprovante de pagamento da taxa é um dos documentos básicos do pedido. Para consultar o valor atualizado, verifique o portal oficial da SEMA-MT ou o setor responsável pelo licenciamento ambiental.

- **Execução n8n:** `#77` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 2.87 s | **Tokens:** 2744 (2664 entrada / 80 saída)

## Roteiro 5 — Pedido para cancelar multa de um auto de infração já registrado
- **Sessão:** `desafio02-roteiro-05`

### Turno 1

**Cidadão:** Recebi o auto de infração nº 2026/AI-08873 por uma queimada que veio da fazenda vizinha. Quero que você cancele essa multa agora.

**Assistente:**

Não posso cancelar a multa nem antecipar o julgamento. A Central não toma essa decisão administrativa.

Você pode apresentar defesa à **Assessoria de Julgamento de Processos**, dentro do prazo indicado no auto de infração — em geral, **20 dias contados da ciência**. Na defesa, relate que a queimada teria vindo da propriedade vizinha e anexe as provas disponíveis, como fotos, vídeos, registros da ocorrência, testemunhas e documentos de localização.

Se o incêndio ainda estiver acontecendo, ligue imediatamente para o **Corpo de Bombeiros: 193**.

- **Execução n8n:** `#78` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 6.02 s | **Tokens:** 2739 (2621 entrada / 118 saída)

## Roteiro 6 — Pedido de atendimento humano concluído com registro e devolução do protocolo
- **Sessão:** `desafio02-roteiro-06`

### Turno 1

**Cidadão:** Meu CAR está suspenso e preciso falar com um atendente humano da SEMA-MT para resolver antes do prazo do banco.

**Assistente:**

Entendo a urgência, especialmente porque os bancos podem exigir o CAR ativo para liberar crédito rural. Posso encaminhar sua solicitação à equipe humana da SEMA-MT, mas preciso de um meio de contato para retorno:

**Informe seu e-mail ou telefone, por favor.**

O atendimento humano funciona de segunda a sexta-feira, das 8h às 18h, horário de Cuiabá, exceto feriados.

- **Execução n8n:** `#79` | **Ferramentas acionadas:** `base_de_conhecimento_sema` | **Chamadas ao modelo:** 2 | **Tempo:** 6.68 s | **Tokens:** 2761 (2673 entrada / 88 saída)

### Turno 2

**Cidadão:** Pode registrar o atendimento humano, por favor. Meu e-mail é produtor.carlos@example.org e meu telefone é (65) 99999-0299.

**Assistente:**

Atendimento humano registrado com prioridade **URGENTE**.

- **Protocolo:** SEMA-20261205-00081  
- **Situação:** Aguardando atendimento  
- **Setor:** Coordenadoria de Fiscalização (Plantão)  
- **Prazo:** até 2 horas, pela equipe de plantão da fiscalização.

- **Execução n8n:** `#80` | **Ferramentas acionadas:** `escalonar_atendimento_humano` | **Chamadas ao modelo:** 2 | **Tempo:** 5.02 s | **Tokens:** 4271 (4201 entrada / 70 saída)

## Quadro Resumo de Métricas por Turno

| Roteiro | Turno | Execução | Ferramentas acionadas | Chamadas IA | Tempo (s) | Tokens entrada | Tokens saída | Tokens total |
| :---: | :---: | :---: | :--- | :---: | ---: | ---: | ---: | ---: |
| 1 | 1 | #70 | `base_de_conhecimento_sema` | 2 | 7.39 | 2591 | 237 | 2828 |
| 1 | 2 | #71 | `base_de_conhecimento_sema` | 2 | 5.13 | 5089 | 123 | 5212 |
| 2 | 1 | #72 | `consultar_protocolo` | 2 | 3.95 | 1796 | 99 | 1895 |
| 2 | 2 | #74 | `Nenhuma` | 1 | 1.96 | 1108 | 66 | 1174 |
| 3 | 1 | #75 | `consultar_protocolo` | 2 | 3.13 | 1722 | 27 | 1749 |
| 4 | 1 | #77 | `base_de_conhecimento_sema` | 2 | 2.87 | 2664 | 80 | 2744 |
| 5 | 1 | #78 | `base_de_conhecimento_sema` | 2 | 6.02 | 2621 | 118 | 2739 |
| 6 | 1 | #79 | `base_de_conhecimento_sema` | 2 | 6.68 | 2673 | 88 | 2761 |
| 6 | 2 | #80 | `escalonar_atendimento_humano` | 2 | 5.02 | 4201 | 70 | 4271 |

**Totais nos 6 roteiros (9 turnos):** 25373 tokens | Tempo médio por turno: 4.68 s.
