# 📐 Preparação do Dataset

## 🧹 Remoção de linhas com `tp_categoria_conservacao` igual a 'NÃO ESPECIFICADO'

## 📐 Preparar Dados para Modelagem

Identificar a variável alvo (`tp_categoria_conservacao`) e as features preditoras (numéricas e categóricas). Realizar pré-processamento, como a codificação de variáveis categóricas usando One-Hot Encoding e tratamento de valores ausentes nas features numéricas, se necessário. Dividir o dataset em conjuntos de treino e teste.

Variável alvo identificada: tp_categoria_conservacao

Número de features numéricas: 11

Features numéricas: ['nr_ninhada_minima_anual', 'nr_ninhada_maxima_anual', 'nr_ovos_minimo_por_ninhada', 'nr_ovos_maximo_por_ninhada', 'nr_dias_incubacao_minima', 'nr_dias_incubacao_maxima', 'nr_dias_periodo_fledging_minimo', 'nr_dias_periodo_fledging_maximo', 'qtd_habitats_principais', 'nr_esi_indice_especializacao_ecologica', 'qtd_tp_alimentos_principais_consumidos']
Número de features categóricas: 37

Features categóricas: ['sgk_ordem', 'tp_ordem_latin', 'ds_ordem', 'tp_familia', 'tp_genero', 'tp_especie', 'nm_cientifico', 'nm_portugues', 'nm_popular', 'nm_cientifico_portugues', 'nm_gcp_path_image', 'tp_ds_ordem', 'tp_comportamento_colonial', 'is_comportamento_forma_bando', 'is_comportamento_pares_grupos_familiares', 'tp_comportamento_solitario_pares', 'tp_comportamento_solitario', 'tp_comportamento_monogamia', 'tp_comportamento_poligamia', 'tp_comportamento_criacao_cooperativa', 'tp_sexo_incubacao', 'tp_parasita_ninho', 'tp_parasita_ninho_vitima', 'nm_reino_biogeografico', 'tp_alcance_restrito', 'tp_reproducao_restrita_ilhas', 'tp_faixa_latitudinal', 'ds_habitat_principal', 'tp_habitat_principal', 'ds_dieta', 'tp_dieta_portugues', 'ds_voo', 'ds_migracao', 'tp_migracao_altitudinal_elevacional', 'tp_movimento_irregular', 'tp_dispersao_longa_distancia', 'tp_sedentario']

## 📐 Pré Processamento

* Tratar os valores numéricos ausentes preenchendo-os com a mediana
* Aplicar o One-Hot Encoding às variáveis categóricas
* Combinar as variáveis pré-processadas em um único DataFrame
* Divisão do conjunto de dados em conjuntos de treinamento e teste

# 🧠 Modelos

## 🌲 Random Forest

### Relatório de Classificação

Classe | Precisão | Recall (Revocação) | F1-Score | Suporte (n)
-- | -- | -- | -- | --
AMEAÇADO | 0,67 | 0,14 | 0,23 | 262
EXTINTO | 0,96 | 0,73 | 0,83 | 33
EXTINTO NA NATUREZA | 0,00 | 0,00 | 0,00 | 1
POUCO PREOCUPANTE | 0,81 | 1,00 | 0,90 | 1749
QUASE AMEAÇADO | 0,75 | 0,02 | 0,03 | 187
  |   |   |   |  
Média Ponderada | 0,79 | 0,81 | 0,74 | 2232
Acurácia Geral |   |   | 0,81 | 2232

![Random Forest](https://github.com/fabiosoares/birdbase/blob/main/docs/img/modelos/rf-matrix-confusao.png)

### 🔍 Diagnóstico do Modelo

Embora a acurácia de 0.81 pareça alta, o modelo sofre do clássico problema de desequilíbrio de classes, mesmo com o uso de pesos balanceados:

**Viés da Classe Majoritária:** O modelo é excelente para identificar aves Pouco Preocupantes (Recall de 1.00). Ou seja, ele praticamente não erra quando diz que uma ave está segura, mas tende a classificar quase tudo nessa categoria.

O "Ponto Cego" das Ameaçadas: O Recall de 0.14 para a categoria Ameaçado é preocupante. Isso significa que o modelo só consegue detectar 14% das espécies que estão realmente em perigo; as outras 86% estão sendo "ignoradas" ou classificadas erroneamente como seguras.

**Sucesso com Extintos:** Surpreendentemente, o modelo performou muito bem para a categoria Extinto (F1-Score 0.83). Isso sugere que as características das espécies extintas (provavelmente a baixa diversidade de habitat e alto índice de especialização que vimos antes) são muito distintas e fáceis de identificar matematicamente.

**Extinto na Natureza:** Com apenas 1 exemplo no suporte, o modelo não teve dados suficientes para aprender os padrões desta classe (Resultado 0.00).



### 🏆 Top 10 Features: Importância do Modelo

Ranking | Variável (Feature) | Importância | Categoria
-- | -- | -- | --
1º | tp_alcance_restrito_NÃO | 0.029065 | Geográfica
2º | tp_alcance_restrito_SIM | 0.028186 | Geográfica
3º | nr_esi_indice_especializacao_ecologica | 0.012047 | Ecológica
4º | qtd_habitats_principais | 0.011886 | Ecológica
5º | nr_ovos_maximo_por_ninhada | 0.009243 | Reprodutiva
6º | tp_reproducao_restrita_ilhas_SIM | 0.008879 | Geográfica
7º | tp_alcance_restrito_NÃO INFORMADO | 0.008687 | Dados/Qualidade
8º | qtd_tp_alimentos_principais_consumidos | 0.007766 | Ecológica
9º | nr_dias_periodo_fledging_minimo | 0.007480 | Reprodutiva
10º | nr_dias_incubacao_minima | 0.007262 | Reprodutiva

#### O que esses números nos dizem?
**Geografia é o Fator Chave:** As três variáveis de topo referem-se ao alcance restrito e à reprodução em ilhas. Isso faz total sentido biológico: espécies que vivem apenas em um lugar pequeno (como uma ilha ou um vale específico) não têm para onde fugir em caso de degradação ambiental, tornando-as alvos fáceis para a extinção.

**Especialização vs. Resiliência:** O ESI (Índice de Especialização) e a qtd_habitats_principais aparecem logo em seguida. Como vimos nas estatísticas anteriores, quanto mais "especialista" é a ave, mais o modelo a associa a categorias de risco.

**Investimento Reprodutivo:** Variáveis como o número máximo de ovos e o tempo de incubação/fledging (tempo para o filhote sair do ninho) mostram que a estratégia de vida da ave influencia seu risco. Aves que levam muito tempo para criar poucos filhotes demoram mais para recuperar suas populações após desastres.

**O Peso da Ignorância:** A presença de tp_alcance_restrito_NÃO INFORMADO como a 7ª feature mais importante é curiosa. Isso sugere que a ausência de informação sobre o alcance de uma ave é, por si só, um forte indicativo de que ela pode estar em uma categoria de risco (possivelmente porque espécies raras são mais difíceis de estudar).

## 🌲 Random Forest Balanceado

class_weight='balanced'. Isso faz com que o modelo ajuste automaticamente os pesos das classes inversamente proporcionais à sua frequência, dando mais importância às classes minoritárias durante o treinamento e potencialmente melhorando seu desempenho nessas classes.

### Relatório de Classificação

Classe | Precisão | Recall | F1-Score | Suporte (n)
-- | -- | -- | -- | --
AMEAÇADO | 0,67 | 0,11 | 0,20 | 262
EXTINTO | 1,00 | 0,73 | 0,84 | 33
EXTINTO NA NATUREZA | 0,00 | 0,00 | 0,00 | 1
POUCO PREOCUPANTE | 0,81 | 1,00 | 0,89 | 1749
QUASE AMEAÇADO | 1,00 | 0,01 | 0,02 | 187
  |   |   |   |  
Acurácia Geral |   |   | 0,81 | 2232
Média Ponderada | 0,81 | 0,81 | 0,74 | 2232

![Randon Forest Balanceado](https://github.com/fabiosoares/birdbase/blob/main/docs/img/modelos/rf-balenceado-matrix-confusao.png)

### 🔍 Diagnóstico do Modelo

Ao comparar este resultado com o anterior, notamos um fenômeno clássico de ajuste de conservadorismo do modelo:

**Aumento Crítico na Precisão:**

Para a classe QUASE AMEAÇADO, a precisão saltou de 0.75 para 1.00. Isso significa que agora, quando o modelo diz que uma ave está nesta categoria, ele está 100% certo.

O mesmo ocorreu com a classe EXTINTO (subiu para 1.00).

**Queda no Recall (Sensibilidade):**

Embora a precisão tenha subido, o Recall caiu (de 0.14 para 0.11 em "Ameaçado" e de 0.02 para 0.01 em "Quase Ameaçado").

Tradução: O modelo tornou-se extremamente "exigente". Ele só classifica uma ave como ameaçada se tiver certeza absoluta, deixando passar ainda mais casos reais (falsos negativos).

**Dominância da Classe Majoritária:**

O modelo continua rotulando quase tudo como POUCO PREOCUPANTE (Recall 1.00). Para fins práticos de conservação, isso é perigoso, pois o modelo falha em sinalizar a maioria das espécies que realmente precisam de atenção.

## 💡 LightGBM

### Relatório de Classificação
A nova versão com o LightGBM trouxe uma mudança drástica e, do ponto de vista de conservação ambiental, muito mais útil. Embora a acurácia global tenha caído de 0.81 para 0.74, o modelo agora é muito mais sensível às espécies em risco.

O LightGBM conseguiu quebrar a "inércia" da classe majoritária, apresentando um equilíbrio melhor entre precisão e sensibilidade (recall).

Classe | Precisão | Recall (Sensibilidade) | F1-Score | Suporte (n)
-- | -- | -- | -- | --
AMEAÇADO | 0,41 | 0,51 | 0,45 | 262
EXTINTO | 0,88 | 0,88 | 0,88 | 33
EXTINTO NA NATUREZA | 0,00 | 0,00 | 0,00 | 1
POUCO PREOCUPANTE | 0,92 | 0,82 | 0,87 | 1749
QUASE AMEAÇADO | 0,20 | 0,35 | 0,26 | 187
  |   |   |   |  
Acurácia Geral |   |   | 0,74 | 2232
Média Ponderada | 0,80 | 0,74 | 0,77 | 2232

![LightGBM](https://github.com/fabiosoares/birdbase/blob/main/docs/img/modelos/lgbm-matriz-confusao.png)

### 🔍 Diagnóstico do Modelo

Por que este modelo é "melhor" apesar da acurácia menor?
Em modelos de conservação ou saúde, a Acurácia pode ser enganosa. O que realmente importa aqui é o salto no Recall:

**Detecção de Ameaçados:** O Recall para AMEAÇADO subiu de 0.11 para 0.51. Isso significa que o modelo agora identifica corretamente metade das espécies em perigo (antes ele ignorava quase 90%).

**Identificação de Quase Ameaçados:** O Recall subiu de 0.01 para 0.35. O modelo começou a aprender os padrões sutis que diferenciam uma ave segura de uma que está começando a entrar em risco.

**Excelente performance em Extintos:** Com 0.88 de F1-Score, o modelo está quase impecável em separar as espécies extintas das demais, o que valida as características biológicas (especialização e habitat) como fortes preditores.

**O Trade-off (Troca):** Para conseguir capturar mais espécies em risco, a Precisão caiu. Agora, quando o modelo diz que uma ave está "Ameaçada", ele acerta em 41% das vezes. Na prática, isso gera alguns "falsos alarmes", mas para a biologia de conservação, é melhor investigar uma espécie segura do que ignorar uma que está sumindo.

O LightGBM com pesos balanceados provou ser a melhor arquitetura  para este problema de classes desbalanceadas. Ele parou de simplesmente "chutar" que tudo é Pouco Preocupante e passou a arriscar classificações nas categorias críticas.

## 🚀 XGBoost

### Relatório de Classificação

Acurácia Global: 0.7451 (74,5%)

O XGBoost demonstrou uma capacidade superior em capturar padrões de risco, sendo o modelo mais "protetor" (com maior detecção de ameaças) testado até o momento.

Classe | Precisão | Recall (Sensibilidade) | F1-Score | Suporte (n)
-- | -- | -- | -- | --
AMEAÇADO | 0,42 | 0,58 | 0,49 | 262
EXTINTO | 0,88 | 0,88 | 0,88 | 33
EXTINTO NA NATUREZA | 0,00 | 0,00 | 0,00 | 1
POUCO PREOCUPANTE | 0,93 | 0,81 | 0,87 | 1749
QUASE AMEAÇADO | 0,20 | 0,33 | 0,25 | 187
  |   |   |   |  
Acurácia Geral |   |   | 0,75 | 2232
Média Ponderada | 0,81 | 0,75 | 0,77 | 2232

![XGBoost](https://github.com/fabiosoares/birdbase/blob/main/docs/img/modelos/xgb-matriz-confusao.png)

### 🔍 Diagnóstico do Modelo

Por que o XGBoost se destacou?

**Recorde de Recall em "AMEAÇADO":** O valor de 0.58 é o mais alto até agora. Isso significa que o XGBoost consegue identificar corretamente quase 6 em cada 10 espécies ameaçadas. Comparado ao primeiro modelo (que identificava apenas 1 em 10), este é um avanço gigantesco para a utilidade prática do projeto.

**Consistência em "EXTINTO":** Mantém um F1-Score altíssimo de 0.88, provando que as características de extinção no seu dataset são muito robustas e bem capturadas por algoritmos de gradient boosting.

**Precisão em "POUCO PREOCUPANTE":** Com 0.93 de precisão, quando o modelo diz que uma ave está segura, a chance de ele estar certo é altíssima. Isso reduz o risco de deixar uma ave ameaçada passar por "segura" (falsos negativos perigosos).

**O Desafio "QUASE AMEAÇADO":** Esta continua sendo a classe mais difícil (F1 de 0.25). Biologicamente, isso faz sentido, pois espécies "quase ameaçadas" compartilham muitas características com as "pouco preocupantes", tornando a fronteira de decisão muito sutil para o algoritmo.

# 🔨 Veredito Técnico
Entre o LightGBM (Recall 0.51) e o XGBoost (Recall 0.58), o XGBoost é o vencedor para este problema específico de conservação. Ele sacrifica um pouco da classe majoritária para garantir que mais espécies em perigo sejam sinalizadas.
