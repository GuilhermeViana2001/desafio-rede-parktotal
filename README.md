# Case ParkTotal: permanência, faturamento e política de tarifa

Análise exploratória dos dados de estacionamento da **Rede ParkTotal** (51 unidades), com foco em tendência central, dispersão e comportamento de permanência, para apoiar a revisão da política de precificação (`tarifa_hora`) pela diretoria.

---

## 1. Contexto e objetivo

A diretoria quer entender como o tempo de permanência e o faturamento se comportam na rede antes de decidir se e como alterar a tarifa. Este projeto responde a duas perguntas de negócio:

1. Por que a média de `valor_pago` é consideravelmente maior que a mediana? O que isso diz sobre permanências muito longas (outliers)?
2. Quais insights, com recomendação prática, os dados sustentam?

## 2. Dados

| Arquivo | Linhas | Descrição |
|---|---|---|
| `vagas.csv` | 10.200 | Cadastro das vagas: unidade, cidade, setor, andar, `tipo_vaga` (comum, idoso, pcd, moto, elétrico) e `tarifa_hora` |
| `movimentacoes.csv` | 42.000 | Entradas e saídas dos veículos: horários, `valor_pago` e `forma_pagamento` |

**Chave de ligação:** `vaga_id` (relação muitos-para-um: várias movimentações por vaga).

**Ferramentas:** Python, pandas, NumPy, Matplotlib e Seaborn.

---

## 3. Construção da análise

### 3.1 Carga e raio-X dos dados

Os dois arquivos foram carregados e inspecionados com `info()` e `head()`. As duas tabelas têm os tipos esperados: identificadores como inteiros, datas como texto (`object`), valores monetários como `float`.

### 3.2 Qualidade dos dados

- **Valores nulos:** `vagas` não tem nenhum. Em `movimentacoes`, a única coluna com nulos é `data_hora_saida`, com **584 registros ausentes (1,39% das 42.000 movimentações)**.
- **Integridade da chave:** após o `merge` (`how='left'`), o `df_completo` manteve as **41.416 linhas** e todas as colunas de `vagas` vieram preenchidas (14 colunas, nenhuma nula no `info()`). Ou seja, todo `vaga_id` de movimentações existe em vagas.
- **O que são os 584 registros sem saída:** veículos que **entraram e ainda não saíram** (ou cuja saída não foi registrada). Como a cobrança só ocorre na saída, o `valor_pago` desses registros é **R$ 0,00**.
- **Por que filtrar antes de calcular a média:** esses zeros não são pagamentos de verdade, são cobranças que ainda não aconteceram. Se entrassem no cálculo, a média de `valor_pago` cairia de **R$ 17,91** (apenas concluídas) para **R$ 17,66** (todas as linhas). A distorção é pequena aqui por ser apenas 1,39% da base, mas aumentaria com mais registros em aberto, e o resultado deixaria de representar o ticket real. Por isso o `df_concluidas` mantém apenas as movimentações com `data_hora_saida` preenchida.

### 3.3 Preparação

1. `data_hora_entrada` e `data_hora_saida` convertidas para `datetime`.
2. `df_concluidas`: somente movimentações com saída registrada (**41.416**).
3. `df_completo`: `df_concluidas` unida a `vagas` por `vaga_id`.
4. Identificadores (`movimentacao_id`, `vaga_id`, `unidade_id`, `andar`) convertidos para texto, já que são rótulos e não grandezas numéricas.
5. Coluna derivada `duracao_min`: diferença entre saída e entrada, em minutos.
6. Coluna `faixa_permanencia`: até 1h, 1 a 2h, 2 a 4h, 4 a 8h e mais de 8h.

### 3.4 Estatística descritiva

| Medida | `valor_pago` (R$) | `duracao_min` (min) | `tarifa_hora` (R$) |
|---|---|---|---|
| Média | 17,91 | 119,41 | 9,01 |
| Mediana | 13,61 | 100,00 | 9,06 |
| Desvio padrão | 15,22 | 85,24 | 3,48 |
| Variância* | 231,78 | 7.266,66 | 12,08 |
| Mínimo | 0,50 | 10 | 3,00 |
| Máximo | 173,99 | 777 | 15,00 |
| Amplitude* | 173,49 | 767 | 12,00 |
| 1º quartil (25%) | 7,05 | 57 | 5,97 |
| 3º quartil (75%) | 24,09 | 161 | 12,01 |

### 3.5 Comparação de `valor_pago` entre grupos

**Por `tipo_vaga`**

| Tipo | Qtd. | Média | Mediana | Desvio padrão |
|---|---|---|---|---|
| comum | 29.681 | 18,00 | 13,68 | 15,24 |
| elétrico | 1.688 | 17,54 | 13,76 | 14,96 |
| idoso | 3.543 | 17,49 | 13,01 | 15,55 |
| moto | 3.914 | 17,48 | 13,23 | 14,94 |
| pcd | 2.590 | 18,26 | 13,97 | 15,13 |

**Por `forma_pagamento`**

| Forma | Qtd. | Média | Mediana | Desvio padrão |
|---|---|---|---|---|
| app | 8.224 | 17,98 | 13,67 | 15,22 |
| cartão | 14.517 | 17,80 | 13,40 | 15,29 |
| dinheiro | 4.198 | 17,69 | 13,44 | 15,16 |
| pix | 14.477 | 18,03 | 13,84 | 15,18 |

Em todos os grupos a média fica bem acima da mediana, e as diferenças *entre* grupos são pequenas.

### 3.6 Faturamento por faixa de permanência

| Faixa | % do faturamento |
|---|---|
| até 1h | 8,3% |
| 1 a 2h | 24,3% |
| 2 a 4h | 43,6% |
| 4 a 8h | 22,5% |
| mais de 8h | 1,3% |

### 3.7 Visualizações

**Distribuição do valor pago.** A cauda longa à direita mostra a assimetria positiva: a média (R$ 17,91) fica à direita da mediana (R$ 13,61).

![Histograma do valor pago](imagens/01_histograma_valor_pago.png)

**Distribuição da duração da permanência.**

![Histograma da duração](imagens/02_histograma_duracao.png)

**Boxplots por tipo de vaga e por forma de pagamento.** Caixas praticamente idênticas entre os grupos, com muitos pontos acima do limite superior.

![Boxplots](imagens/03_boxplots_tipo_vaga_forma_pagamento.png)

**Participação de cada faixa de permanência no faturamento.**

![Faturamento por faixa](imagens/04_faturamento_por_faixa.png)

**Correlação entre variáveis numéricas.**

![Heatmap de correlação](imagens/05_heatmap_correlacao.png)

---

## 4. Respostas às perguntas de negócio

### 4.1 Por que a média de `valor_pago` é consideravelmente maior que a mediana?

Porque a distribuição tem **assimetria positiva (cauda longa à direita)**: a maioria das movimentações tem valores baixos, e um pequeno número de permanências muito longas, e portanto muito caras, puxa a média para cima, sem mexer na mediana.

- A média (**R$ 17,91**) é cerca de **31% maior** que a mediana (**R$ 13,61**). O histograma mostra a concentração dos valores entre R$ 5 e R$ 15 e uma cauda que chega a **R$ 173,99**.
- O desvio padrão (R$ 15,22) equivale a cerca de **85% da média**: a dispersão é muito alta para o nível de preço típico.
- Pela regra de Tukey (Q3 + 1,5 × IQR), calculada com os quartis do `describe()`, valores acima de aproximadamente **R$ 49,65** já são outliers. O máximo observado é cerca de 3,5 vezes esse limite.
- A **duração** repete o padrão: média de 119 min contra mediana de 100 min, e máximo de **777 min (cerca de 13 horas)**, muito acima do limite superior de aproximadamente 317 min.
- A correlação de **0,83** entre duração e valor pago mostra que a cauda do valor *é* a cauda da permanência: os valores extremos vêm das estadias muito longas, e não de erros de cobrança ou de tarifas fora do padrão.

**O que isso diz sobre as permanências muito longas:** elas são **raras, mas pesam na média**. O cliente típico fica cerca de 100 minutos e paga cerca de R$ 13,61. A média, sozinha, superestima esse cliente e esconde a heterogeneidade da base. Por isso, a **mediana é a melhor referência de ticket típico**, enquanto a **média é a medida adequada para projetar faturamento total**, já que as estadias longas realmente somam receita.

### 4.2 Insights e recomendações

#### Insight 1: A duração da permanência, e não o tipo de vaga ou a tarifa, é o principal motor do valor pago

- A correlação entre `duracao_min` e `valor_pago` é de **0,83**, contra **0,45** para `tarifa_hora`. Duração e tarifa são praticamente independentes entre si (−0,01).
- Faixas de 1 a 4 horas concentram **67,9% do faturamento** (24,3% + 43,6%). A faixa de 2 a 4h sozinha gera 43,6%.
- Permanências de até 1h respondem por apenas 8,3% da receita.

**Recomendação:** tratar a faixa de **1 a 4 horas** como o núcleo do negócio. Qualquer reajuste de `tarifa_hora` deve ser simulado primeiro sobre essa faixa, e promoções ou mudanças de preço que a afetem devem ser testadas em poucas unidades antes de serem estendidas à rede. Para o público de até 1h (curta permanência), avaliar **tempo mínimo de cobrança** ou fração maior na primeira hora, já que é a faixa que menos contribui com a receita.

#### Insight 2: Estadias longas aparecem como outliers e merecem uma regra de tarifa específica

- Acima de 4h estão **23,8% do faturamento** (22,5% na faixa de 4 a 8h e 1,3% acima de 8h). As estadias de mais de 8h são extremas e pouco frequentes.
- Os maiores tickets observados chegam a R$ 173,99, muito acima do ticket típico de R$ 13,61, e vêm dessas permanências longas (correlação de 0,83 com a duração).

**Recomendação:** testar uma **regra específica para estadias longas**, que pode ser de dois tipos, escolhidos conforme o objetivo da diretoria:

- **Tarifa progressiva** (valor da hora maior após determinado tempo), se o objetivo for aumentar a receita e liberar vagas para rotatividade;
- **Teto diário ou pacote de longa permanência**, se o objetivo for fidelizar quem fica muito tempo (trabalhadores, viajantes) e dar previsibilidade de preço.

Como a faixa de mais de 8h é pequena, o risco de testar é baixo. O teste deve ser feito em unidades-piloto, comparando faturamento e rotatividade antes e depois.

#### Insight 3: Tipo de vaga e forma de pagamento praticamente não diferenciam o valor pago

- Por **tipo de vaga**, a média varia de R$ 17,48 a R$ 18,26 (diferença de cerca de 4%) e a mediana de R$ 13,01 a R$ 13,97. Vagas de idoso, PCD, moto e elétrico geram ticket semelhante ao da vaga comum.
- Por **forma de pagamento**, a média varia de R$ 17,69 a R$ 18,03 (cerca de 2%), e o desvio padrão é quase idêntico em todos os grupos (R$ 15,16 a R$ 15,29).
- Cartão (35,1%) e Pix (35,0%) concentram a maior parte das movimentações; app tem 19,9% e dinheiro 10,1%.

**Recomendações:**

- **Alocação de vagas:** como o ticket é semelhante entre tipos, a decisão de quantas vagas de cada tipo (idoso, PCD, moto, elétrico) não deve se basear no valor pago, e sim na **demanda e na ocupação** de cada unidade. As vagas especiais somam cerca de 28% das movimentações, o que justifica monitorar a ocupação por tipo.
- **Meios de pagamento:** não há ganho de ticket em induzir um meio específico. Qualquer incentivo ao **Pix ou ao app** (por exemplo, pequeno desconto) deve ser justificado por **ganhos operacionais** (menos manuseio de dinheiro, conciliação mais simples), já que dinheiro representa cerca de 10% das movimentações e o valor médio pago é equivalente.

#### Insight 4: Governança dos registros em aberto

- Há **584 movimentações sem saída** (1,39% da base), todas com `valor_pago` zerado. Podem ser veículos ainda no pátio ou falhas de registro de saída (cancela, sensor, operação).

**Recomendação:** criar um **alerta para registros abertos além de um tempo-limite** (por exemplo, acima do máximo observado de cerca de 13 horas) e rotina de conferência por unidade. Isso protege a receita contra perdas não registradas e evita que essas linhas contaminem indicadores como o ticket médio.
