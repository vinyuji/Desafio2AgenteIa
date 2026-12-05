# Relatório Diário — Central de Demandas Ambientais (SEMA-MT)

- **Data de referência:** 2026-12-05
- **Gerado em (America/Cuiaba):** 2026-12-05 04:43:46-04:00
- **Janela analisada:** últimas 24 horas

> Todos os números e tabelas deste relatório foram calculados deterministicamente pelo nó Code a partir das Data tables do n8n. Apenas a síntese executiva abaixo foi redigida com apoio de IA a partir desses indicadores.

## Síntese Executiva

Na data de referência informada, foram registradas 22 demandas, distribuídas em DENÚNCIA (7), LICENCIAMENTO (4), CAR (3), INFORMAÇÃO (3), OUTORGA (2), FORA_DE_COMPETÊNCIA (2) e AUTO_DE_INFRAÇÃO (1); quanto à prioridade, 11 foram classificadas como NORMAL, 7 como BAIXA e 4 como URGENTE; em relação à situação, 11 foram RESPONDIDAS, 8 ESCALONADAS e 3 RETIDAS_PARA_REVISÃO, com 9 escalonamentos, 3 retenções e 1 falha, além do processamento de 73.339 tokens, sendo 62.155 de entrada, 11.184 de saída e média de 3.334 tokens por demanda.

## Resumo Geral

| Indicador | Valor |
| --- | ---: |
| Total de demandas registradas | 22 |
| Casos encaminhados à equipe humana (escalonamentos) | 9 |
| Respostas retidas para revisão humana | 3 |
| Falhas registradas no período | 1 |
| Tokens de entrada (demandas) | 62155 |
| Tokens de saída (demandas) | 11184 |
| **Total de tokens (demandas)** | **73339** |
| **Média de tokens por demanda** | **3334** |
| Tokens gastos na síntese deste relatório | 681 |

## Demandas por Categoria

| Categoria | Quantidade |
| --- | ---: |
| DENUNCIA | 7 |
| LICENCIAMENTO | 4 |
| CAR | 3 |
| INFORMACAO | 3 |
| OUTORGA | 2 |
| FORA_DE_COMPETENCIA | 2 |
| AUTO_DE_INFRACAO | 1 |

## Demandas por Prioridade

| Prioridade | Quantidade |
| --- | ---: |
| NORMAL | 11 |
| BAIXA | 7 |
| URGENTE | 4 |

## Demandas por Situação

| Situação | Quantidade |
| --- | ---: |
| RESPONDIDA | 11 |
| ESCALONADA | 8 |
| RETIDA_PARA_REVISAO | 3 |

## Casos Encaminhados à Equipe Humana

| Protocolo | Origem | Prioridade | Setor | Situação | Motivo |
| --- | --- | --- | --- | --- | --- |
| SEMA-20261205-00037 | recepcao_portal | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00042 | recepcao_portal | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00044 | recepcao_email | NORMAL | Assessoria de Julgamento de Processos | AGUARDANDO ATENDIMENTO | Regra fixa: defesa/contestação de AUTO_DE_INFRACAO exige julgamento humano |
| SEMA-20261205-00055 | recepcao_portal | NORMAL | Assessoria de Julgamento de Processos | AGUARDANDO ATENDIMENTO | Regra fixa: denúncia envolvendo conduta de servidor/fiscal exige encaminhamento sigiloso à Corregedoria |
| SEMA-20261205-00057 | recepcao_email | NORMAL | Coordenadoria do Cadastro Ambiental Rural | AGUARDANDO ATENDIMENTO | Indicação do modelo: atendimento humano solicitado/necessário |
| SEMA-20261205-00060 | recepcao_portal | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00062 | recepcao_whatsapp | BAIXA | Equipe de Atendimento Humano - Central SEMA-MT | AGUARDANDO ATENDIMENTO | Regra fixa: baixa confiança na triagem (0.45) |
| SEMA-20261205-00064 | recepcao_email | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00081 | assistente | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | CAR suspenso e necessidade de orientação para regularização antes de prazo bancário |

## Respostas Retidas para Revisão Humana

| Protocolo | Categoria | Prioridade | Problemas apontados na revisão |
| --- | --- | --- | --- |
| SEMA-20261205-00039 | LICENCIAMENTO | NORMAL | A resposta atribui ao solicitante o nome "Geraldo Antunes Rocha", que não consta na demanda original nem nos fatos fixos, introduzindo informação não fornecida. |
| SEMA-20261205-00047 | CAR | BAIXA | A resposta atribui à solicitante o nome “Maria das Dores Arruda”, que não consta na demanda original nem nos fatos fixos, comprometendo a fidelidade aos fatos. |
| SEMA-20261205-00050 | OUTORGA | BAIXA | A resposta apresenta como fato o nome “Sebastião Correa Leite”, que não consta na demanda original nem nos fatos fixos. / A afirmação de que o uso é dispensado de outorga foi feita de forma categórica, embora não tenham sido informados a vazão ou outros parâmetros necessários para verificar se o uso se enquadra como insignificante; a orientação deveria ser condicionada à análise desses requisitos. |

## Falhas Registradas no Período

| Horário (Cuiabá) | Workflow | Nó | Execução | Mensagem |
| --- | --- | --- | --- | --- |
| 2026-12-05T04:41:37-04:00 | 01 - Recepção de Demandas | Classificar Demanda (IA) | 85 | The resource you are requesting could not be found |
