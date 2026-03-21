# EDA

## Valores Faltantes

![Valores Faltantes](https://github.com/fabiosoares/birdbase/blob/main/docs/img/exploratoria/eda-valores-faltantes.png)

- As colunas iniciais, como ioc_15_1 e os nomes científicos/comuns, apresentam 0% de vacância. Isso indica que a base está bem estruturada no que diz respeito à identificação das espécies, servindo como uma "âncora" confiável para cruzamento de dados.

- Colunas como mig, alt, irreg, disp, dentreoutras,  são as mais problemáticas, com grandes percentuais de lacuna.

## Estatística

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
Variáveis com valor constante: As colunas alt, irreg, disp e sed possuem desvio padrão 0, o que significa que todos os valores presentes nessas colunas são idênticos (neste caso, o valor 1).

### Outliers gritantes: Na coluna clutch_max (tamanho máximo da ninhada), o valor máximo é 4095, o que é biologicamente improvável para aves e sugere um erro de entrada de dados ou uma unidade de medida diferente.

### Massa Corporal: A média de average_mass é puxada para cima por valores extremos (máximo de 11.450.000), indicando uma distribuição fortemente assimétrica à direita. Outras possibilidades são erro de entrada de dados ou uma unidade de medida diferente.
