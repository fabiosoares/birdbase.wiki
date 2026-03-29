# 🕊️ Análise Comparativa de Modelos de Predição de Status de Conservação de Aves

## Introdução

Este documento apresenta uma análise comparativa de quatro modelos de classificação utilizados para prever o status de conservação de aves, com base em características físicas, geográficas e comportamentais. Os dados utilizados para o treinamento e avaliação dos modelos foram obtidos do BirdBase. O objetivo é resumir o desempenho de cada modelo, compará-los e identificar a melhor opção para a tarefa de predição.

# 📐 Preparação do Dataset

## 🧹 Remoção de linhas com `tp_categoria_conservacao` igual a 'NÃO ESPECIFICADO'

## 📐 Preparar Dados para Modelagem

Identificar a variável alvo (`tp_categoria_conservacao`) e as features preditoras (numéricas e categóricas). Realizar pré-processamento, como a codificação de variáveis categóricas usando One-Hot Encoding e tratamento de valores ausentes nas features numéricas, se necessário. Dividir o dataset em conjuntos de treino e teste.

Variável alvo identificada: tp_categoria_conservacao

Número de features numéricas: 11

Features numéricas: ['nr_ninhada_minima_anual', 'nr_ninhada_maxima_anual', 'nr_ovos_minimo_por_ninhada', 'nr_ovos_maximo_por_ninhada', 'nr_dias_incubacao_minima', 'nr_dias_incubacao_maxima', 'nr_dias_periodo_fledging_minimo', 'nr_dias_periodo_fledging_maximo', 'qtd_habitats_principais', 'nr_esi_indice_especializacao_ecologica', 'qtd_tp_alimentos_principais_consumidos']


Número de features categóricas: 26

Features categóricas: ['tp_ordem_latin', 'tp_ds_ordem', 'tp_comportamento_colonial', 'is_comportamento_forma_bando', 'is_comportamento_pares_grupos_familiares', 'tp_comportamento_solitario_pares', 'tp_comportamento_solitario', 'tp_comportamento_monogamia', 'tp_comportamento_poligamia', 'tp_comportamento_criacao_cooperativa', 'tp_sexo_incubacao', 'tp_parasita_ninho', 'tp_parasita_ninho_vitima', 'nm_reino_biogeografico', 'tp_alcance_restrito', 'tp_reproducao_restrita_ilhas', 'tp_faixa_latitudinal', 'ds_habitat_principal', 'tp_habitat_principal', 'tp_dieta_portugues', 'ds_voo', 'ds_migracao', 'tp_migracao_altitudinal_elevacional', 'tp_movimento_irregular', 'tp_dispersao_longa_distancia', 'tp_sedentario']

## 📐 Pré Processamento

* Tratar os valores numéricos ausentes preenchendo-os com a mediana
* Aplicar o One-Hot Encoding às variáveis categóricas
* Combinar as variáveis pré-processadas em um único DataFrame
* Divisão do conjunto de dados em conjuntos de treinamento e teste

# 🧠 Modelos

## 🌲 1. Random Forest Desbalanceado

**Acurácia do modelo:** 0.9348

**Relatório de Classificação:**

| Categoria           | Precision | Recall | F1-Score | Support |
| :------------------ | :-------- | :----- | :------- | :------ |
| AMEAÇADO            | 0.88      | 0.80   | 0.84     | 502     |
| EXTINTO             | 1.00      | 0.98   | 0.99     | 53      |
| EXTINTO NA NATUREZA | 1.00      | 1.00   | 1.00     | 2       |
| POUCO PREOCUPANTE   | 0.95      | 0.98   | 0.96     | 3367    |
| QUASE AMEAÇADO      | 0.85      | 0.66   | 0.74     | 356     |
| **accuracy**        |           |        | 0.93     | 4280    |
| **macro avg**       | 0.94      | 0.89   | 0.91     | 4280    |
| **weighted avg**    | 0.93      | 0.93   | 0.93     | 4280    |

**Resumo:**

O modelo Random Forest Desbalanceado demonstrou uma **alta acurácia geral de 0.9348**, indicando que ele classifica corretamente a grande maioria das instâncias. As categorias 'EXTINTO' e 'EXTINTO NA NATUREZA' foram classificadas com **excelente desempenho (precision, recall e f1-score próximos ou iguais a 1.00)**, o que é crucial para classes com poucos exemplos e de alta importância. A categoria 'POUCO PREOCUPANTE', que representa a maioria dos dados, também obteve um desempenho muito bom. No entanto, a categoria 'QUASE AMEAÇADO' apresentou um **recall de 0.66**, o que significa que uma parcela significativa de aves que estão 
realmente 'QUASE AMEAÇADO' não foi identificada pelo modelo. Similarmente, a categoria 'AMEAÇADO' também mostrou um recall um pouco menor (0.80), sugerindo que algumas aves ameaçadas podem ser classificadas incorretamente em outras categorias. A alta precisão para 'AMEAÇADO' (0.88) indica que, quando o modelo prevê uma ave como ameaçada, ele está correto na maioria das vezes.

## 🌲 2. Random Forest Balanceado

**Acurácia do modelo:** 0.9301

**Relatório de Classificação:**

| Categoria           | Precision | Recall | F1-Score | Support |
| :------------------ | :-------- | :----- | :------- | :------ |
| AMEAÇADO            | 0.87      | 0.80   | 0.84     | 502     |
| EXTINTO             | 1.00      | 0.98   | 0.99     | 53      |
| EXTINTO NA NATUREZA | 1.00      | 1.00   | 1.00     | 2       |
| POUCO PREOCUPANTE   | 0.96      | 0.96   | 0.96     | 3367    |
| QUASE AMEAÇADO      | 0.72      | 0.78   | 0.75     | 356     |
| **accuracy**        |           |        | 0.93     | 4280    |
| **macro avg**       | 0.91      | 0.91   | 0.91     | 4280    |
| **weighted avg**    | 0.93      | 0.93   | 0.93     | 4280    |

**Resumo:**

O modelo Random Forest Balanceado apresenta uma **acurácia geral ligeiramente inferior (0.9301)** em comparação com a versão desbalanceada. As categorias de maior criticidade, como 'EXTINTO' e 'EXTINTO NA NATUREZA', mantêm um **excelente desempenho**, o que é um ponto forte. A categoria 'POUCO PREOCUPANTE' também continua com métricas elevadas. A principal diferença notada é na categoria 'QUASE AMEAÇADO', onde o **recall aumentou para 0.78** (comparado a 0.66 do modelo desbalanceado), indicando que o balanceamento dos pesos ajudou o modelo a identificar mais aves nessa categoria. No entanto, essa melhora no recall veio acompanhada de uma **redução na precisão para 0.72** (anteriormente 0.85), sugerindo que o modelo agora classifica mais aves como 'QUASE AMEAÇADO', mas com uma taxa maior de falsos positivos. A categoria 'AMEAÇADO' manteve o mesmo recall (0.80) e uma precisão ligeiramente menor (0.87).

## 💡 3. LightGBM

**Acurácia do modelo:** 0.8047

**Relatório de Classificação:**

| Categoria           | Precision | Recall | F1-Score | Support |
| :------------------ | :-------- | :----- | :------- | :------ |
| AMEAÇADO            | 0.55      | 0.71   | 0.62     | 502     |
| EXTINTO             | 1.00      | 0.98   | 0.99     | 53      |
| EXTINTO NA NATUREZA | 1.00      | 1.00   | 1.00     | 2       |
| POUCO PREOCUPANTE   | 0.95      | 0.83   | 0.89     | 3367    |
| QUASE AMEAÇADO      | 0.36      | 0.63   | 0.46     | 356     |
| **accuracy**        |           |        | 0.80     | 4280    |
| **macro avg**       | 0.77      | 0.83   | 0.79     | 4280    |
| **weighted avg**    | 0.85      | 0.80   | 0.82     | 4280    |

**Resumo:**

O modelo LightGBM apresentou uma **acurácia geral significativamente menor (0.8047)** em comparação com os modelos Random Forest. Embora as categorias críticas como 'EXTINTO' e 'EXTINTO NA NATUREZA' mantenham um desempenho excelente, as categorias 'AMEAÇADO' e 'QUASE AMEAÇADO' mostram uma **queda considerável nas métricas**. Para 'AMEAÇADO', a precisão é de 0.55 e o recall de 0.71, resultando em um f1-score de 0.62. Para 'QUASE AMEAÇADO', a situação é ainda mais crítica, com uma **precisão muito baixa de 0.36** e um f1-score de 0.46, indicando que o modelo tem dificuldade em classificar corretamente essas aves, gerando muitos falsos positivos. A categoria 'POUCO PREOCUPANTE' também teve uma redução no recall (0.83), o que impacta a acurácia geral. Este modelo parece ser **menos adequado para a tarefa**, especialmente para as classes de conservação mais sensíveis.

## 🚀 4. XGBoost

**Acurácia do modelo:** 0.8140

**Relatório de Classificação:**

| Categoria           | Precision | Recall | F1-Score | Support |
| :------------------ | :-------- | :----- | :------- | :------ |
| AMEAÇADO            | 0.58      | 0.70   | 0.63     | 502     |
| EXTINTO             | 1.00      | 0.98   | 0.99     | 53      |
| EXTINTO NA NATUREZA | 1.00      | 1.00   | 1.00     | 2       |
| POUCO PREOCUPANTE   | 0.95      | 0.84   | 0.90     | 3367    |
| QUASE AMEAÇADO      | 0.37      | 0.67   | 0.48     | 356     |
| **accuracy**        |           |        | 0.81     | 4280    |
| **macro avg**       | 0.78      | 0.84   | 0.80     | 4280    |
| **weighted avg**    | 0.86      | 0.81   | 0.83     | 4280    |

**Resumo:**

O modelo XGBoost apresentou uma **acurácia geral de 0.8140**, ligeiramente superior ao LightGBM, mas ainda **consideravelmente inferior aos modelos Random Forest**. Assim como o LightGBM, ele demonstra um **excelente desempenho nas categorias raras e críticas (
'EXTINTO' e 'EXTINTO NA NATUREZA')**. No entanto, para as categorias 'AMEAÇADO' e 'QUASE AMEAÇADO', o desempenho é fraco. A categoria 'AMEAÇADO' tem uma precisão de 0.58 e recall de 0.70, com um f1-score de 0.63. A categoria 'QUASE AMEAÇADO' é a mais desafiadora, com uma **precisão de 0.37** e um f1-score de 0.48, indicando que o modelo tem grande dificuldade em identificar corretamente essas aves sem gerar muitos falsos positivos. A categoria 'POUCO PREOCUPANTE' também teve uma redução no recall (0.84). Este modelo, embora um pouco melhor que o LightGBM, **não é a melhor escolha** para este problema de classificação, especialmente devido ao baixo desempenho nas classes de conservação mais vulneráveis.

## Análise Comparativa e Seleção do Melhor Modelo

Para facilitar a comparação, as principais métricas de desempenho de cada modelo são apresentadas na tabela a seguir:

| Modelo                      | Acurácia Geral | Precision (Ameaçado) | Recall (Ameaçado) | F1-Score (Ameaçado) | Precision (Quase Ameaçado) | Recall (Quase Ameaçado) | F1-Score (Quase Ameaçado) |
| :-------------------------- | :------------- | :------------------- | :---------------- | :------------------ | :------------------------- | :---------------------- | :------------------------ |
| Random Forest Desbalanceado | 0.9348         | 0.88                 | 0.80              | 0.84                | 0.85                       | 0.66                    | 0.74                      |
| Random Forest Balanceado    | 0.9301         | 0.87                 | 0.80              | 0.84                | 0.72                       | 0.78                    | 0.75                      |
| LightGBM                    | 0.8047         | 0.55                 | 0.71              | 0.62                | 0.36                       | 0.63                    | 0.46                      |
| XGBoost                     | 0.8140         | 0.58                 | 0.70              | 0.63                | 0.37                       | 0.67                    | 0.48                      |

**Observações Chave:**

*   **Modelos Random Forest vs. Modelos de Boosting (LightGBM e XGBoost):** Há uma clara distinção no desempenho geral. Os modelos Random Forest (tanto balanceado quanto desbalanceado) superam significativamente o LightGBM e o XGBoost em termos de acurácia geral e nas métricas para as classes mais críticas, como 'AMEAÇADO' e 'QUASE AMEAÇADO'. Isso sugere que, para este conjunto de dados e problema, os Random Forests são mais robustos.

*   **Impacto do Balanceamento no Random Forest:** O balanceamento dos pesos no Random Forest resultou em uma ligeira queda na acurácia geral (de 0.9348 para 0.9301). No entanto, houve uma melhora notável no **recall da classe 'QUASE AMEAÇADO' (de 0.66 para 0.78)**. Essa melhora é crucial em problemas de conservação, onde identificar corretamente as espécies em risco é mais importante do que ter uma precisão perfeita (evitar falsos positivos). A contrapartida foi uma redução na precisão para essa mesma classe (de 0.85 para 0.72), indicando que o modelo balanceado pode gerar mais falsos positivos para 'QUASE AMEAÇADO', mas falha menos em identificar os verdadeiros casos.

*   **Desempenho em Classes Críticas (Extinto e Extinto na Natureza):** Todos os modelos apresentaram um desempenho quase perfeito para as classes 'EXTINTO' e 'EXTINTO NA NATUREZA'. Isso é esperado, dado o número muito pequeno de exemplos nessas classes (53 e 2, respectivamente), o que pode levar a uma superestimação do desempenho para essas categorias específicas, ou indica que essas classes são muito distintas das demais.

*   **Desempenho em Classes de Risco (Ameaçado e Quase Ameaçado):** Os modelos LightGBM e XGBoost tiveram um desempenho muito inferior nas classes 'AMEAÇADO' e 'QUASE AMEAÇADO', com baixos valores de precision, recall e f1-score. Isso os torna menos adequados para um cenário onde a identificação precisa de espécies em risco é fundamental.

# 🔨 Veredito Técnico

Considerando a importância de identificar corretamente as aves em status de conservação crítico ('AMEAÇADO' e 'QUASE AMEAÇADO'), o **Random Forest Balanceado** emerge como a melhor opção. Embora sua acurácia geral seja marginalmente menor que a versão desbalanceada, o **aumento significativo no recall para a classe 'QUASE AMEAÇADO' (de 0.66 para 0.78)** é um fator decisivo. Em contextos de conservação, é preferível ter um modelo que identifique mais espécies em risco (maior recall), mesmo que isso signifique um número ligeiramente maior de falsos positivos (menor precisão), do que um modelo que falhe em identificar espécies que realmente precisam de atenção. A capacidade de detectar um maior número de aves 'QUASE AMEAÇADO' permite intervenções preventivas mais eficazes.

Os modelos LightGBM e XGBoost, apesar de serem algoritmos poderosos, não demonstraram a mesma eficácia para este problema específico, especialmente nas classes de maior interesse para a conservação. Portanto, a recomendação é utilizar o **Random Forest Balanceado** para a predição do status de conservação de aves.

#  Aqui estão as 20 features mais relevantes:

Feature | Importance
-- | --
tp_alcance_restrito_NÃO INFORMADO | 0.071375
nr_esi_indice_especializacao_ecologica | 0.055337
tp_alcance_restrito_NÃO | 0.053136
qtd_habitats_principais | 0.041845
tp_alcance_restrito_SIM | 0.040300
nr_ovos_maximo_por_ninhada | 0.036633
nr_dias_incubacao_minima | 0.035145
qtd_tp_alimentos_principais_consumidos | 0.031327
tp_sexo_incubacao_FEMEA | 0.029745
nr_dias_periodo_fledging_minimo | 0.029414
tp_reproducao_restrita_ilhas_NÃO | 0.021596
nr_ovos_minimo_por_ninhada | 0.020205
tp_reproducao_restrita_ilhas_SIM | 0.019013
tp_sexo_incubacao_NÃO INFORMADO | 0.016701
nm_reino_biogeografico_L - Neotropical | 0.016134
nm_reino_biogeografico_O - Oceania | 0.015799
nm_reino_biogeografico_I - Indomalaio | 0.013888
nr_dias_incubacao_maxima | 0.013858
tp_dieta_portugues_Frutas | 0.013122
tp_dieta_portugues_Invertebrados | 0.013122

