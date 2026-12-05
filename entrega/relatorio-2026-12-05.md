# Relatório Diário — Central de Demandas Ambientais (SEMA-MT)

- **Data de referência:** 2026-12-05
- **Gerado em (America/Cuiaba):** 2026-12-05 14:14:40-04:00
- **Janela analisada:** últimas 24 horas

> Todos os números e tabelas deste relatório foram calculados deterministicamente pelo nó Code a partir das Data tables do n8n. Apenas a síntese executiva abaixo foi redigida com apoio de IA a partir desses indicadores.

## Síntese Executiva

Em 05/12/2026, foram registradas 23 demandas, distribuídas entre DENUNCIA (7), LICENCIAMENTO (4), AUTO_DE_INFRACAO (1), CAR (3), OUTORGA (3), INFORMACAO (3) e FORA_DE_COMPETENCIA (2); quanto à prioridade, 4 foram classificadas como URGENTE, 11 como NORMAL e 8 como BAIXA, enquanto a situação registrou 8 demandas ESCALONADA e 15 RESPONDIDA. Foram contabilizados 9 escalonamentos e 9 itens em fila, sem demandas retidas, além de 1 falha; o processamento totalizou 99.311 tokens, sendo 87.890 de entrada e 11.421 de saída, com média de 4.318 tokens por demanda.

## Resumo Geral

| Indicador | Valor |
| --- | ---: |
| Total de demandas registradas | 23 |
| Casos encaminhados à equipe humana (protocolos) | 9 |
| Itens na fila de escalonamento | 9 |
| Respostas retidas para revisão humana | 0 |
| Falhas registradas no período | 1 |
| Tokens de entrada (demandas) | 87890 |
| Tokens de saída (demandas) | 11421 |
| **Total de tokens (demandas)** | **99311** |
| **Média de tokens por demanda** | **4318** |
| Tokens gastos na síntese deste relatório | 598 |

## Demandas por Categoria

| Categoria | Quantidade |
| --- | ---: |
| DENUNCIA | 7 |
| LICENCIAMENTO | 4 |
| CAR | 3 |
| OUTORGA | 3 |
| INFORMACAO | 3 |
| FORA_DE_COMPETENCIA | 2 |
| AUTO_DE_INFRACAO | 1 |

## Demandas por Prioridade

| Prioridade | Quantidade |
| --- | ---: |
| NORMAL | 11 |
| BAIXA | 8 |
| URGENTE | 4 |

## Demandas por Situação

| Situação | Quantidade |
| --- | ---: |
| RESPONDIDA | 15 |
| ESCALONADA | 8 |

## Casos Encaminhados à Equipe Humana

| Protocolo | Origem | Prioridade | Setor | Situação | Motivo |
| --- | --- | --- | --- | --- | --- |
| SEMA-20261205-00508 | recepcao_portal | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00513 | recepcao_portal | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00515 | recepcao_email | NORMAL | Assessoria de Julgamento de Processos | AGUARDANDO ATENDIMENTO | Regra fixa: defesa/contestação de AUTO_DE_INFRACAO exige julgamento humano |
| SEMA-20261205-00526 | recepcao_portal | NORMAL | Corregedoria Setorial | AGUARDANDO ATENDIMENTO | Regra fixa: denúncia envolvendo conduta de servidor/fiscal exige encaminhamento sigiloso à Corregedoria |
| SEMA-20261205-00528 | recepcao_email | NORMAL | Coordenadoria do Cadastro Ambiental Rural | AGUARDANDO ATENDIMENTO | Indicação do modelo: O cidadão pediu expressamente para falar com um técnico da SEMA, e não com um robô. |
| SEMA-20261205-00531 | recepcao_portal | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00533 | recepcao_whatsapp | BAIXA | Ouvidoria Setorial | AGUARDANDO ATENDIMENTO | Indicação do modelo: A mensagem é vaga e insuficiente para identificar a demanda ou orientar com segurança. |
| SEMA-20261205-00535 | recepcao_email | URGENTE | Coordenadoria de Fiscalização (Plantão) | AGUARDANDO ATENDIMENTO | Regra fixa: demanda URGENTE com dano ambiental em andamento (encaminhamento imediato ao plantão) |
| SEMA-20261205-00556 | assistente | NORMAL | Coordenadoria do Cadastro Ambiental Rural | AGUARDANDO ATENDIMENTO | Solicitação de atendimento humano sobre retificação de CAR com sobreposição de área de imóvel vizinho em Sorriso-MT. |

## Respostas Retidas para Revisão Humana

Nenhuma resposta retida para revisão humana nas últimas 24 horas.

## Falhas Registradas no Período

| Horário (Cuiabá) | Workflow | Nó | Execução | Mensagem |
| --- | --- | --- | --- | --- |
| 2026-12-05T14:12:32-04:00 | 01 - Recepção de Demandas | Classificar Demanda (IA) | 542 | The resource you are requesting could not be found |
