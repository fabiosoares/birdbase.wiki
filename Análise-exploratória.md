# 🔍 EDA

## ❌ Valores Faltantes


![Valores Faltantes](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-valores-faltantes.png)

- As colunas iniciais, como ioc_15_1 e os nomes científicos/comuns, apresentam 0% de vacância. Isso indica que a base está bem estruturada no que diz respeito à identificação das espécies, servindo como uma "âncora" confiável para cruzamento de dados.

- Colunas como mig, alt, irreg, disp, dentreoutras,  são as mais problemáticas, com grandes percentuais de lacuna.

## 🔢 Estatística

![Estatística](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-estatistica.png)


Coluna | count | mean | std | min | 25% | 50% | 75% | max
-- | -- | -- | -- | -- | -- | -- | -- | --
ioc_15_1 | 11589.0 | 18464.51 | 6697.11 | 89.26 | 13641.08 | 18391.01 | 22818.03 | 27974.0
rr | 11010.0 | 0.1620 | 0.3684 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0
isl | 11589.0 | 0.2550 | 0.4359 | 0.0 | 0.0 | 0.0 | 1.0 | 1.0
lat | 11589.0 | 1.5271 | 0.7886 | 1.0 | 1.0 | 1.0 | 2.0 | 5.0
female_minmass | 5955.0 | 441.73 | 486.83 | 2.0 | 43.0 | 123.0 | 315.0 | 206464.0
female_maxmass | 4169.0 | 537.10 | 2084.95 | 2.64 | 49.0 | 155.0 | 445.0 | 110000.0
male_minmass | 5967.0 | 425.98 | 2337.19 | 2.0 | 37.0 | 111.0 | 316.5 | 115000.0
male_maxmass | 4550.0 | 588.46 | 2891.53 | 3.0 | 47.0 | 145.0 | 424.75 | 156000.0
unsexed_minmass | 8095.0 | 309.53 | 2451.91 | 2.0 | 22.0 | 67.0 | 178.0 | 105500.0
unsexed_maxmass | 6898.0 | 368.83 | 2683.75 | 3.0 | 28.0 | 86.0 | 229.0 | 145000.0
average_mass | 10582.0 | 28477.34 | 195868.1 | 209.0 | 1500.0 | 3579.0 | 12815.0 | 11450000.0
f | 8143.0 | 1.3608 | 0.9410 | 1.0 | 1.0 | 1.0 | 1.0 | 9.0
bm | 680.0 | 2.9588 | 1.0819 | 1.0 | 2.0 | 3.0 | 4.0 | 8.0
wd | 3483.0 | 2.2090 | 1.1610 | 1.0 | 1.0 | 2.0 | 3.0 | 8.0
sh | 5275.0 | 2.2923 | 1.0579 | 1.0 | 2.0 | 2.0 | 3.0 | 8.0
sv | 1168.0 | 2.7157 | 1.4751 | 1.0 | 2.0 | 2.0 | 3.0 | 8.0
g | 2148.0 | 2.3724 | 1.3663 | 1.0 | 1.0 | 2.0 | 3.0 | 8.0
pl | 373.0 | 2.5308 | 1.6419 | 1.0 | 1.0 | 2.0 | 3.0 | 9.0
r | 933.0 | 2.7256 | 1.4329 | 1.0 | 2.0 | 2.0 | 3.0 | 10.0
d | 346.0 | 3.0317 | 1.6477 | 1.0 | 2.0 | 3.0 | 4.0 | 11.0
a | 4183.0 | 3.4300 | 1.2544 | 1.0 | 2.0 | 3.0 | 4.0 | 9.0
rv | 2867.0 | 2.9093 | 1.2360 | 1.0 | 2.0 | 3.0 | 4.0 | 10.0
c | 1947.0 | 3.0832 | 1.5781 | 1.0 | 2.0 | 3.0 | 4.0 | 9.0
w | 1772.0 | 2.4768 | 1.5527 | 1.0 | 1.0 | 2.0 | 3.0 | 10.0
se | 280.0 | 1.2214 | 0.6885 | 1.0 | 1.0 | 1.0 | 1.0 | 6.0
o | 4.0 | 4.0 | 0.8164 | 3.0 | 3.75 | 4.0 | 4.25 | 5.0
hb | 11589.0 | 2.8994 | 1.5357 | 1.0 | 2.0 | 3.0 | 4.0 | 11.0
sum_wt | 11589.0 | 9.9767 | 0.4821 | 0.0 | 10.0 | 10.0 | 10.0 | 10.0
db | 11589.0 | 1.9746 | 1.0052 | 0.0 | 1.0 | 2.0 | 3.0 | 7.0
diet_lit | 11589.0 | 0.8586 | 0.3483 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0
esi | 11562.0 | 1359.04 | 351.65 | 201.0 | 1097.0 | 1398.0 | 1699.0 | 2000.0
mono | 3357.0 | 0.9040 | 0.2945 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0
poly | 3358.0 | 0.1751 | 0.3801 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0
coop | 1875.0 | 0.6069 | 1.0431 | 0.0 | 0.0 | 0.0 | 1.0 | 3.0
brd1 | 11882.0 | 1.2640 | 1.0575 | 1.0 | 1.0 | 1.0 | 1.0 | 25.0
brd2 | 1440.0 | 2.1763 | 2.1002 | 1.0 | 2.0 | 2.0 | 2.0 | 65.0
clutch_min | 8344.0 | 2.2974 | 1.4057 | 1.0 | 2.0 | 2.0 | 3.0 | 38.0
clutch_max | 8662.0 | 7.4119 | 57.1457 | 1.0 | 2.0 | 3.0 | 5.0 | 4095.0
incu | 14246.0 | 22.2882 | 32.4741 | 7.0 | 13.0 | 16.0 | 24.0 | 1305.0
incu2 | 3150.0 | 23.9653 | 50.2301 | 9.0 | 14.0 | 18.0 | 27.0 | 2669.0
fldg | 13706.0 | 30.3534 | 43.0746 | 0.0 | 14.0 | 20.0 | 35.0 | 1419.0
fldg2 | 2762.0 | 33.3211 | 43.7815 | 0.0 | 16.0 | 22.0 | 40.0 | 1541.0
para_1 | 2178.0 | 0.1152 | 0.3193 | 0.0 | 0.0 | 0.0 | 0.0 | 1.0
brs | 1774.0 | 151.07 | 467.78 | 0.0 | 31.0 | 50.0 | 75.0 | 6429.0
prod | 1421.0 | 55.7197 | 108.7492 | 0.0 | 4.0 | 16.0 | 56.0 | 917.0
mig | 2308.0 | 1.3158 | 0.4649 | 1.0 | 1.0 | 1.0 | 2.0 | 2.0
alt | 1501.0 | 1.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0
irreg | 2361.0 | 1.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0
disp | 587.0 | 1.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0
sed | 9174.0 | 1.0 | 0.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0

### Destaques da Análise
**Variáveis com valor constante:** As colunas alt, irreg, disp e sed possuem desvio padrão 0, o que significa que todos os valores presentes nessas colunas são idênticos (neste caso, o valor 1).

**Outliers gritantes:** Na coluna clutch_max (tamanho máximo da ninhada), o valor máximo é 4095, o que é biologicamente improvável para aves e sugere um erro de entrada de dados ou uma unidade de medida diferente.

**Massa Corporal:** A média de average_mass é puxada para cima por valores extremos (máximo de 11.450.000), indicando uma distribuição fortemente assimétrica à direita. Outras possibilidades são erro de entrada de dados ou uma unidade de medida diferente.

## 🏷 Categóricos

Coluna | count | unique | top | freq
-- | -- | -- | -- | --
english_name_birdlife_ioc_clements_avilist | 11589 | 11588 | Rufous-headed Chachalaca | 2
latin_birdlife_ioc_clements_avilist | 11589 | 11589 | Tangara cyanomelas | 1
hbw_birdlife_international_v9_1 | 11195 | 11195 | Tangara cyanomelas | 1
ioc_world_bird_list_v15_1 | 11250 | 11250 | Tangara velia | 1
ebird_clements_v2024b | 11145 | 11145 | Tangara velia | 1
avilist_v1_2025 | 11131 | 11131 | Tangara velia | 1
order | 11589 | 40 | Passeriformes | 6964
family_ioc_15_1 | 11250 | 256 | Tyrannidae | 446
family_clements_v2024b | 11145 | 254 | Tyrannidae | 440
family_hbw_birdlife_v9_1_2024 | 11195 | 247 | Tyrannidae | 450
family_avilist_v1_2025 | 11131 | 252 | Tyrannidae | 441
genus | 11589 | 2399 | Zosterops | 115
species | 11589 | 6386 | affinis | 33
source | 11589 | 60 | BOTW | 6692
2024_iucn_red_list_category | 11195 | 10 | LC | 8741
rlm | 11589 | 89 | L | 3942
xmin | 1614 | 167 | 0 | 382
normmin | 11185 | 260 | 0 | 7081
elevational_range | 11116 | 5941 | 0-1000 | 1025
normmax | 11136 | 510 | 1000 | 931
xmax | 2907 | 287 | 2000 | 168
o_desc | 43 | 4 | Lava fields | 2
primary_habitat | 11589 | 14 | Forest | 6680
primary_diet | 11589 | 14 | Invertebrate | 6221
in_wt | 11589 | 66 | 10 | 3491
fr_wt | 11589 | 47 | 0 | 6853
ne_wt | 11589 | 18 | 0 | 9902
se_wt | 11589 | 35 | 0 | 7941
ve_wt | 11589 | 24 | 0 | 9512
fi_wt | 11589 | 19 | 0 | 10689
sc_wt | 11589 | 12 | 0 | 11003
pl_wt | 11589 | 26 | 0 | 9635
ms_wt | 11589 | 11 | 0 | 11107
desc | 354 | 85 | Eggs | 191
social_1 | 6650 | 30 | 5 | 659
social_2 | 6650 | 30 | 4 | 478
social_3 | 6650 | 30 | 3 | 860
social_4 | 6650 | 30 | 3 | 544
social_5 | 6650 | 30 | 5 | 399
social_6 | 6648 | 30 | 6 | 504
nest_type | 8074 | 17 | OCP | 2958
nest_sbs | 8260 | 37 | OT | 2555
incu_sex | 4132 | 7 | F | 2453
para_2 | 2175 | 4 | 1 | 1230
brs2 | 3701 | 43 | 80 | 17
prod2 | 225 | 10 | 9 | 319
flightlessness | 11589 | 3 | No | 11481

### Destaques da Análise

**Dominância Taxonômica:** A ordem Passeriformes representa a grande maioria do dataset (6.964 registros), e a família Tyrannidae é a mais frequente em todas as classificações listadas.

**Conservação:** A maioria das espécies (8.741) está classificada como LC (Least Concern) na lista vermelha da IUCN.

**Ecologia:** O habitat primário predominante é a Floresta (Forest) e a dieta principal é composta por Invertebrados.

**Capacidade de Voo:** Como esperado para uma base de aves, a imensa maioria (11.481) possui capacidade de voo ("No" para flightlessness).

## 📶 Exploração de Valores Únicos

![Exploração de Valores Únicos](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-exploracao-valores-unicos.png)

Criamos uma função para compreensão de campos numéricos e despadronização de valores, o que foi feito mais tarde no dbt.

### Destaques da Análise

**Inconsistência de Case:** Na coluna incu_sex, você tem 'F' e 'f'. Isso deve ser padronizado para um único valor.

Erros em para_2: Na coluna para_2, aparecem valores como '30-dez.' e '31-dez.'. O esperado seria 0 ou 1. O campo para_2 significa 	vítima de Parasitismo de Ninho (o ninho da espécie é parasitado).

**Padronização Numérica:** As colunas de peso (ne_wt, fi_wt, etc.) misturam strings ('T'), inteiros e decimais com vírgula.

## 📊 Histogramas

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-distribuicoes.png)

Há desbalanceamento nos dados.

## 🟥 Matriz de Correlação

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-matriz-de-correlacao.png)

Acabamos não nos aprofundando na análise.

# 🔍 EDA focado em Categorias de Conservação

## 🐦 Exploração da distribuição das categorias da coluna `tp_categoria_conservacao` para entender a proporção

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-contagem-especies-por-conservacao.png)


Categoria de Conservação | Contagem (n) | Percentual (%)
-- | -- | --
POUCO PREOCUPANTE | 8.741 | 75,42%
AMEAÇADO | 1.311 | 11,31%
QUASE AMEAÇADO | 935 | 8,07%
NÃO ESPECIFICADO | 432 | 3,73%
EXTINTO | 165 | 1,42%
EXTINTO NA NATUREZA | 5 | 0,04%
Total | 11.589 | 100,00%

### Destaques da Análise

**Dominância:** Mais de 3/4 das espécies (75,42%) estão na categoria "Pouco Preocupante", o que é um sinal positivo para a biodiversidade geral da base.

**Zona de Risco:** Se somarmos as categorias "Ameaçado" e "Quase Ameaçado", temos 19,38% das espécies (mais de 2.200 táxons) que exigem atenção ou esforços de conservação.

**Perdas Definitivas:** O dataset registra 170 espécies que já não existem mais no estado selvagem (Extinto + Extinto na Natureza).

**Lacuna de Dados:** Existem 432 espécies (3,73%) sem classificação especificada, o que pode representar uma oportunidade para enriquecimento da base de dados através da predição.

## 🐦 Distribuição das Categorias de Conservação
*Visualização* da distribuição das categorias em um gráfico de barras, usando o `conservation_counts` calculado anteriormente

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-distribuicao-categoria-estatus-conservacao.png)

Como previsto, o df/realidade é bem desbalanceado

## 🐦 Análise de Características Numéricas por Categoria de Conservação

Seleção de colunas numéricas chave e comparação de suas distribuições para as diferentes categorias de conservação, com foco em como essas características se apresentam nas espécies 'EXTINTO' em comparação com as outras categorias.

Estatísticas descritivas (média, mediana, desvio padrão) das colunas numéricas, agrupadas por `tp_categoria_conservacao`. Isso ajudará a entender a tendência central e a dispersão dessas características nas diferentes categorias de conservação.

### Análise Multivariada por Categoria de Conservação

#### **1. Quantidade de Habitats Principais**
Esta métrica indica a versatilidade ambiental das espécies.
| Categoria | count | mean | std | min | 50% (Mediana) | max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **POUCO PREOCUPANTE** | 8741.0 | **3.09** | 1.54 | 1.0 | 3.0 | 11.0 |
| **AMEAÇADO** | 1311.0 | **2.29** | 1.28 | 1.0 | 2.0 | 7.0 |
| **QUASE AMEAÇADO** | 935.0 | **2.31** | 1.26 | 1.0 | 2.0 | 8.0 |
| **NÃO ESPECIFICADO** | 432.0 | **2.66** | 1.74 | 1.0 | 2.0 | 10.0 |
| **EXTINTO** | 165.0 | **1.53** | 0.91 | 1.0 | 1.0 | 5.0 |
| **EXTINTO NA NATUREZA** | 5.0 | **2.60** | 1.14 | 1.0 | 3.0 | 4.0 |

---

#### **2. Índice de Especialização Ecológica (ESI)**
Valores mais altos geralmente indicam maior especialização (maior dependência de recursos específicos).
| Categoria | count | mean | std | min | 50% (Mediana) | max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **EXTINTO** | 139.0 | **1641.83** | 322.44 | 602.0 | 1699.0 | 2000.0 |
| **QUASE AMEAÇADO** | 935.0 | **1488.48** | 342.25 | 456.0 | 1523.0 | 2000.0 |
| **AMEAÇADO** | 1311.0 | **1453.20** | 339.94 | 456.0 | 1398.0 | 2000.0 |
| **NÃO ESPECIFICADO** | 431.0 | **1411.14** | 385.49 | 444.0 | 1398.0 | 2000.0 |
| **POUCO PREOCUPANTE** | 8741.0 | **1324.06** | 344.88 | 201.0 | 1301.0 | 2000.0 |
| **EXTINTO NA NATUREZA** | 5.0 | **1273.00** | 437.70 | 824.0 | 1222.0 | 2000.0 |

---

#### **3. Quantidade de Tipos de Alimentos Consumidos**
Indica a amplitude da dieta (Generalista vs. Especialista).
| Categoria | count | mean | std | min | 50% (Mediana) | max |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **EXTINTO NA NATUREZA** | 5.0 | **2.60** | 1.52 | 1.0 | 2.0 | 5.0 |
| **NÃO ESPECIFICADO** | 432.0 | **2.04** | 1.12 | 0.0 | 2.0 | 7.0 |
| **AMEAÇADO** | 1311.0 | **2.01** | 1.00 | 1.0 | 2.0 | 6.0 |
| **POUCO PREOCUPANTE** | 8741.0 | **1.99** | 1.00 | 1.0 | 2.0 | 7.0 |
| **QUASE AMEAÇADO** | 935.0 | **1.84** | 0.94 | 1.0 | 2.0 | 6.0 |
| **EXTINTO** | 165.0 | **1.61** | 1.13 | 0.0 | 2.0 | 5.0 |

### Destaques da Análise

**A Regra da Especialização:** Existe uma correlação visível entre especialização e risco de extinção. Espécies **Extintas** possuem a menor média de habitats (**1.53**) e o maior índice de especialização ecológica (**1641.83**). Isso sugere que aves que dependem de poucos ambientes são muito mais vulneráveis.
**Generalistas sobrevivem melhor:** O grupo **Pouco Preocupante** tem a maior média de habitats (**3.09**) e o menor índice de especialização (**1324.06**), confirmando que a flexibilidade ecológica é uma vantagem evolutiva contra a extinção.
**Dieta:** Curiosamente, a amplitude da dieta não varia tão drasticamente entre os grupos vivos (médias próximas de 2.0), embora as espécies extintas também apresentem a dieta mais restrita (**1.61**).

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-boxsplot.png)

## 🐦 Análise de Características Categóricas por Categoria de Conservação

Analise das distribuições percentuais de características categóricas chave para cada categoria de conservação, identificando padrões de habitats, dietas e comportamentos.

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-distribuicao-percentual-habitat-conservacao.png)

### Habitat e Dieta vs. Conservação

#### 1. Distribuição de Habitats Principais (%)

A Floresta é o habitat dominante em todas as categorias, mas observe as variações críticas:

Categoria | Floresta | Área Úmida | Marinho | Arbustivo | Savana
-- | -- | -- | -- | -- | --
POUCO PREOCUPANTE | 55,68% | 5,18% | 1,30% | 11,13% | 2,52%
AMEAÇADO | 61,10% | 7,48% | 7,40% | 5,72% | 0,99%
QUASE AMEAÇADO | 67,59% | 5,56% | 2,67% | 6,84% | 0,53%
EXTINTO | 64,85% | 12,12% | 1,82% | 6,06% | 0,00%
EXTINTO NA NATUREZA | 80,00% | 0,00% | 0,00% | 0,00% | 0,00%

**Insight:** Espécies Extintas apresentam uma dependência altíssima de Áreas Úmidas (12,12%), o dobro da média das espécies pouco preocupantes. Já o habitat Marinho concentra um percentual alarmante de espécies Ameaçadas (7,40%).

#### 2. Perfil Dietético (%)

A base da alimentação revela vulnerabilidades específicas:

Categoria | Invertebrados | Frutas | Sementes | Peixes | Onívoro
-- | -- | -- | -- | -- | --
POUCO PREOCUPANTE | 54,47% | 11,11% | 8,02% | 1,99% | 9,70%
AMEAÇADO | 47,52% | 12,59% | 6,41% | 5,11% | 10,37%
QUASE AMEAÇADO | 54,12% | 14,76% | 4,17% | 2,99% | 7,81%
EXTINTO | 34,55% | 12,73% | 9,70% | 4,85% | 3,03%

**Insight:** Dietas baseadas em Peixes e Frutas aparecem com maior frequência em categorias de risco (Ameaçado/Quase Ameaçado) do que em espécies estáveis.

#### 3. Padrão de Migração (%)

Comportamento: Migração e Sedentarismo

Categoria | Migrante | Migrante Parcial | Não Informado
-- | -- | -- | --
POUCO PREOCUPANTE | 14,35% | 7,38% | 78,27%
AMEAÇADO | 14,49% | 2,67% | 82,84%
EXTINTO | 1,21% | 0,61% | 98,18%

**Nota:** A falta de informação sobre migração em espécies extintas (98%) é um reflexo óbvio da dificuldade de estudar comportamentos sazonais de animais que já desapareceram.

#### 4. Sedentarismo (%)

Categoria | Sedentário (SIM) | Não Informado
-- | -- | --
POUCO PREOCUPANTE | 80,49% | 19,51%
AMEAÇADO | 74,07% | 25,93%
EXTINTO | 42,42% | 57,58%

### Destaques da Análise
**Vulnerabilidade Florestal:** O fato de mais de 60% das espécies ameaçadas e extintas serem dependentes de florestas reforça que o desmatamento é o principal vetor de risco para este dataset.

**O Fator Especialista:** Espécies extintas mostram uma dieta menos diversificada (baixa taxa de onívoros - 3,03%) e alta dependência de habitats específicos como Áreas Úmidas.

**Qualidade dos Dados:** Existe um "vazio de conhecimento" em espécies extintas e ameaçadas (altas taxas de "Não Informado"), o que pode dificultar modelos preditivos de conservação que dependam de variáveis comportamentais.

![alt](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-.distribuicao-habitat-categoria-conservacao.png)

# 🐦 Potenciais Fatores de Extinção

Sintese dos principais fatores ou características que parecem estar associados a espécies com o status de conservação 'EXTINTO', buscando padrões e diferenças significativas.

A análise das características numéricas e categóricas das espécies classificadas como 'EXTINTO' e 'EXTINTO NA NATUREZA' revela padrões importantes quando comparadas a outras categorias de conservação, especialmente 'POUCO PREOCUPANTE'.

**Características Numéricas:**
*   **Número de Habitats Principais (`qtd_habitats_principais`)**: Espécies extintas (média de ~1.5) demonstraram uma dependência significativamente menor de habitats principais em comparação com espécies pouco preocupantes (média de ~3.1). Isso sugere uma menor adaptabilidade a diferentes ambientes.
*   **Índice de Especialização Ecológica (`nr_esi_indice_especializacao_ecologica`)**: Espécies 'EXTINTO' apresentaram um ESI médio notavelmente mais alto (~1642) do que as espécies 'POUCO PREOCUPANTE' (~1324). Um ESI mais elevado indica uma maior especialização ecológica, tornando essas espécies mais vulneráveis a perturbações em seus nichos específicos.
*   **Quantidade de Tipos de Alimentos Consumidos (`qtd_tp_alimentos_principais_consumidos`)**: Houve uma ligeira tendência de espécies extintas consumirem menos tipos de alimentos principais (média de ~1.6) em comparação com as pouco preocupantes (média de ~1.99), indicando uma possível especialização alimentar, embora menos acentuada que os outros fatores numéricos.

**Características Categóricas:**
*   **Habitat Principal (`tp_habitat_principal`)**: Espécies extintas exibiram uma alta concentração em 'Floresta' e 'Área Úmida', com proporções menores em 'Bosque' e 'Arbustivo' em comparação com espécies pouco preocupantes. Isso reforça a ideia de uma dependência de poucos tipos de habitat.
*   **Dieta (`tp_dieta_portugues`)**: Embora 'Invertebrados' seja uma dieta comum, espécies extintas tiveram uma porcentagem menor nessa categoria e porcentagens comparáveis ou ligeiramente maiores em 'Frutas' e 'Sementes'. Um fator relevante foi a alta proporção de 'Sem Informação' para dietas de espécies extintas, o que pode indicar dados escassos devido à sua raridade pré-extinção ou uma especialização não documentada.
*   **Padrões de Movimento (`ds_migracao` e `tp_sedentario`)**: Ambas as colunas apresentaram uma porcentagem muito alta de 'NÃO INFORMADO' para espécies extintas. Isso dificulta conclusões firmes, mas a baixa ocorrência de comportamento migratório ('MIGRANTE') e a menor proporção de espécies conhecidas como sedentárias ('SIM') em comparação com as pouco preocupantes, juntamente com a falta de dados, podem sugerir populações mais isoladas e menos capacidade de escapar de ameaças localizadas, ou simplesmente uma lacuna de dados.

**Sumário de Potenciais Fatores de Extinção:**

As espécies que atingiram o status de 'EXTINTO' ou 'EXTINTO NA NATUREZA' parecem ter sido particularmente suscetíveis devido a uma combinação de **restrição de habitat e alta especialização ecológica**. A dependência de um número limitado de tipos de habitat, como florestas e áreas úmidas, as tornava extremamente vulneráveis a mudanças ambientais e perda de habitat. A elevada especialização ecológica, refletida no alto índice ESI, indica uma dependência de nichos ecológicos muito específicos, o que amplifica a sensibilidade a qualquer alteração nesses nichos. Além disso, uma possível especialização alimentar, embora menos proeminente, pode ter contribuído para a vulnerabilidade. A escassez de informações sobre seus padrões de migração e sedentarismo sugere que esses comportamentos podem ter sido menos estudados ou que a falta de dados por si só é um indicador da raridade e isolamento dessas espécies antes de sua extinção. Em suma, a incapacidade de se adaptar a uma gama diversificada de ambientes e recursos, combinada com uma alta dependência de condições ecológicas específicas, emergem como fatores cruciais para a extinção dessas aves.
