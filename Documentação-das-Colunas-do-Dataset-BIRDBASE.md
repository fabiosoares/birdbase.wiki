O dataset **BIRDBASE** [1] é uma compilação global de traços aviários que abrange 78 características de todas as espécies de aves (11.589), gêneros, famílias e ordens, baseada nas taxonomias mais recentes. A documentação a seguir detalha as colunas solicitadas, com base na planilha "Legend" do arquivo original.

## 1. Informações Taxonômicas e Nomenclatura

As colunas de nomenclatura e taxonomia seguem uma hierarquia de precedência: **BirdLife International** > **IOC** > **Clements/eBird** > **AviList**.

| Coluna | Descrição | Possíveis Valores |
| :--- | :--- | :--- |
| **IOC 15.1** | ID da espécie conforme a lista do IOC World Bird List (v15.1). | Valores numéricos inteiros. |
| **English Name** | Nome comum da espécie, seguindo a taxonomia BirdLife International, com IOC, Clements e AviList como autoridades secundárias. | Nomes de espécies em inglês. |
| **Latin Name** | Nome científico (gênero e espécie), seguindo a taxonomia BirdLife International, com IOC, Clements e AviList como autoridades secundárias. | Nomes científicos em Latim. |
| **HBW/BirdLife International (v9.1)** | Nome da espécie conforme a taxonomia HBW/BirdLife International (v9.1). | Nomes de espécies. |
| **IOC World Bird List (v15.1)** | Nome da espécie conforme a taxonomia IOC World Bird List (v15.1). | Nomes de espécies. |
| **eBird/Clements (V2024b)** | Nome da espécie conforme a taxonomia eBird/Clements (V2024b). | Nomes de espécies. |
| **AviList v1 2025** | Nome da espécie conforme a taxonomia AviList v1 2025. | Nomes de espécies. |
| **Order** | Ordem taxonômica da espécie. | Nomes de ordens (ex: Passeriformes). |
| **Family IOC 15.1** | Família taxonômica conforme a lista IOC World Bird List (v15.1). | Nomes de famílias. |
| **Family Clements v2024b** | Família taxonômica conforme a lista eBird/Clements (V2024b). | Nomes de famílias. |
| **Family HBW/BirdLife v9.1 (2024)** | Família taxonômica conforme a lista HBW/BirdLife International (v9.1). | Nomes de famílias. |
| **Family AviList v1 2025** | Família taxonômica conforme a lista AviList v1 2025. | Nomes de famílias. |
| **Genus** | Gênero taxonômico da espécie. | Nomes de gêneros. |
| **Species** | Espécie taxonômica. | Nomes de espécies. |
| **Source** | Fonte principal de onde vieram os dados para a espécie. | Abreviações (ver planilha "Sources" no dataset original). |

## 2. Conservação e Biogeografia

As colunas a seguir detalham o status de conservação e a distribuição geográfica da espécie.

| Coluna | Descrição | Possíveis Valores |
| :--- | :--- | :--- |
| **2024 IUCN Red List category** | Categoria da Lista Vermelha da IUCN (2024). | **EX** (Extinct), **EW** (Extinct in the Wild), **CR** (Critically Endangered), **CR (PEW)** (Possibly Extinct in the Wild), **EN** (Endangered), **VU** (Vulnerable), **NT** (Near-threatened), **LC** (Least Concern), **DD** (Data Deficient). |
| **[RR](https://github.com/fabiosoares/birdbase/wiki/Coluna-RR)** | Espécie de **alcance restrito** (tamanho do alcance global < 50.000 km²). | **1** (Alcance Restrito), **0** (Não Restrito). |
| **ISL** | Indica se a reprodução da espécie é restrita a ilhas. | **1** (Restrito a ilhas), **0** (Não restrito a ilhas). |
| **RLM** | **Reino Biogeográfico** da espécie. | **A** (Australiano), **C** (Cosmopolita), **E** (Hemisfério Oriental), **F** (Afrotropical), **I** (Indomalaio), **L** (Neotropical), **M** (Madagascar & ilhas), **N** (Neártico), **O** (Oceania), **P** (Paleártico), **S** (Polo Sul), **W** (Wallacea), **Z** (Nova Zelândia & ilhas). |
| **[LAT](https://github.com/fabiosoares/birdbase/wiki/Coluna-LAT)** | **Faixa Latitudinal** da espécie, baseada nos trópicos e círculos polares. | **1** (Tropical), **2** (Tropical-Temperado), **3** (Temperado), **4** (Temperado-Polar), **5** (Polar). |

## 3. Morfologia e Distribuição Elevacional

As colunas de massa corporal são dadas em gramas (g).

| Coluna | Descrição | Unidade |
| :--- | :--- | :--- |
| **Female MinMass** | Valor mínimo de massa listado para fêmeas da espécie. | Gramas (g) |
| **Female MaxMass** | Valor máximo de massa listado para fêmeas da espécie. | Gramas (g) |
| **Male MinMass** | Valor mínimo de massa listado para machos da espécie. | Gramas (g) |
| **Male MaxMass** | Valor máximo de massa listado para machos da espécie. | Gramas (g) |
| **Unsexed MinMass** | Valor mínimo de massa listado para indivíduos não sexados. | Gramas (g) |
| **Unsexed MaxMass** | Valor máximo de massa listado para indivíduos não sexados. | Gramas (g) |
| **Average Mass** | Valor médio de massa entre machos, fêmeas e indivíduos não sexados. | Gramas (g) |
| **Xmin** | Elevação mais baixa onde a espécie foi observada. | Metros (m) |
| **NormMin** | Limite elevacional normal mais baixo da espécie. | Metros (m) |
| **Elevational Range** | A diferença entre as extensões elevacionais normal mais baixa e mais alta da espécie. | Metros (m) |
| **NormMax** | Limite elevacional normal mais alto da espécie. | Metros (m) |
| **Xmax** | Elevação mais alta onde a espécie foi observada. | Metros (m) |

## 4. Habitat e Dieta

### Habitat

As colunas de habitat são binárias (1 = presente, 0 = ausente) ou representam a ordem de preferência.

| Coluna | Descrição | Possíveis Valores |
| :--- | :--- | :--- |
| **[F](https://github.com/fabiosoares/birdbase/wiki/Coluna-F)** | **Floresta** (inclui floresta secundária, pântano, taiga, etc.). | 1 (Sim) / 0 (Não) |
| **BM** | **Bambu**. | 1 (Sim) / 0 (Não) |
| **WD** | **Bosque** (inclui savana arborizada, floresta decídua/seca, etc.). | 1 (Sim) / 0 (Não) |
| **SH** | **Arbustos** (inclui matagal, cerrado, caatinga, etc.). | 1 (Sim) / 0 (Não) |
| **SV** | **Savana** (inclui planícies áridas, pastagens arborizadas, pampas, campos). | 1 (Sim) / 0 (Não) |
| **G** | **Pastagens** (inclui tundra, estepe, páramo, etc.). | 1 (Sim) / 0 (Não) |
| **PL** | **Planícies** (inclui áreas secas e abertas, semi-deserto, estepe, tundra). | 1 (Sim) / 0 (Não) |
| **R** | **Áreas Rochosas** (inclui falésias, afloramentos, inselbergs). | 1 (Sim) / 0 (Não) |
| **D** | **Deserto** (inclui dunas de areia não costeiras). | 1 (Sim) / 0 (Não) |
| **A** | **Artificial** (inclui áreas agrícolas, plantações, suburbanas, pedreiras). | 1 (Sim) / 0 (Não) |
| **RV** | **Ripária** (inclui floresta de galeria, riachos, água corrente). | 1 (Sim) / 0 (Não) |
| **C** | **Costa Marítima** (inclui mangue, estuário, baías, dunas costeiras). | 1 (Sim) / 0 (Não) |
| **W** | **Zonas Úmidas** (inclui lagos, pântanos, juncais). | 1 (Sim) / 0 (Não) |
| **SE** | **Mar Aberto** (pelágico). | 1 (Sim) / 0 (Não) |
| **O** | **Outros** habitats. | 1 (Sim) / 0 (Não) |
| **O- DESC** | Descrição do habitat "Outros". | Texto livre. |
| **Primary Habitat** | O principal tipo de habitat utilizado pela espécie. | Nomes dos habitats (ex: Forest). |
| **HB** | **Amplitude de Habitat** (Habitat Breadth), o número de habitats principais utilizados. | Valores numéricos inteiros. |

### Dieta

As colunas de dieta ponderada (Wt) representam a importância relativa de cada tipo de alimento, somando 10 ou 0 (se a dieta for desconhecida).

| Coluna | Descrição | Possíveis Valores |
| :--- | :--- | :--- |
| **Primary Diet** | O principal tipo de dieta. Atribuído se uma categoria ponderada for $\ge 6$. Caso contrário, é classificado como Carnívoro, Herbívoro ou Onívoro. | Nomes de dietas (ex: Invertebrate, Frugivore, Carnivore, Omnivore). |
| **[IN-Wt](https://github.com/fabiosoares/birdbase/wiki/Coluna-In%E2%80%90Wt)** | Peso da dieta de **Invertebrados** (artrópodes, insetos, moluscos, etc.). | 0 a 10 |
| **FR-Wt** | Peso da dieta de **Frutas** (inclui drupas). | 0 a 10 |
| **NE-Wt** | Peso da dieta de **Néctar**. | 0 a 10 |
| **SE-Wt** | Peso da dieta de **Sementes** (inclui milho, nozes, grãos). | 0 a 10 |
| **VE-Wt** | Peso da dieta de **Vertebrados Terrestres** (répteis, mamíferos, aves). | 0 a 10 |
| **FI-Wt** | Peso da dieta de **Peixes**. | 0 a 10 |
| **SC-Wt** | Peso da dieta de **Carniceiros** (carcaças, lixo, vísceras). | 0 a 10 |
| **PL-Wt** | Peso da dieta de **Material Vegetal Não Reprodutivo** (vegetação, algas, grama, raízes). | 0 a 10 |
| **MS-Wt** | Peso da dieta **Diversa** (inclui ovos, cera de abelha). | 0 a 10 |
| **SUM-Wt** | Soma das dietas ponderadas. | 10 ou 0 |
| **Desc** | Descrição de itens alimentares diversos. | Texto livre. |
| **DB** | **Amplitude de Dieta** (Diet Breadth), o número de tipos de alimentos principais consumidos. | Valores numéricos inteiros. |
| **Diet_Lit** | Indica se a informação de dieta é publicada em uma fonte (1) ou interpolada (0). | **1** (Publicada), **0** (Interpolada). |
| **[ESI](https://github.com/fabiosoares/birdbase/wiki/Coluna-ESI)** | **Índice de Especialização Ecológica** ($\log_{10} (100 / [\text{amplitude dietética} \times \text{amplitude de habitat}])$). | Valores numéricos (máximo de 2 para espécies mais especializadas). |

## 5. Comportamento Social e Reprodutivo

### Comportamento Social

| Coluna | Descrição | Possíveis Valores |
| :--- | :--- | :--- |
| **Social_1** | Comportamento **Colonial**. | **1** (Sim), **0** (Não). |
| **Social_2** | Comportamento **Social** (grandes bandos, bandos mistos, etc.). | **1** (Sim), **0** (Não). |
| **Social_3** | Comportamento em **Pares e Grupos Familiares**. | **1** (Sim), **0** (Não). |
| **Social_4** | Comportamento **Solitário e em Pares**. | **1** (Sim), **0** (Não). |
| **Social_5** | Comportamento **Solitário**. | **1** (Sim), **0** (Não). |
| **Social_6** | Comportamento de **Lekking** (exibição de cortejo em grupo). | **1** (Sim), **0** (Não). |
| **Mono** | **Monogamia**. | **1** (Monogâmico), **0** (Não Monogâmico). |
| **Poly** | **Poliginia**. | **1** (Poligínico), **0** (Não Poligínico). |
| **Coop** | **Criação Cooperativa**. | **0** (Não coopera), **1** (Coopera), **2** (Ajudante familiar), **3** (Ajuda ocasional). |

### Reprodução

| Coluna | Descrição | Unidade |
| :--- | :--- | :--- |
| **Nest_Type** | Tipo de ninho principal. | Abreviações (ex: **CP**=cup, **DM**=dome, **SC**=scrape). |
| **Nest_SBS** | Substrato do ninho (onde o ninho é colocado). | Abreviações (ex: **G**=Ground, **T**=Tree, **R**=Rock). |
| **Brd1, Brd2** | Mínimo e máximo (respectivamente) de ninhadas por ano. | Número de ninhadas |
| **Clutch_Min, Clutch_Max** | Limites inferior e superior do número de ovos postos (excluindo tamanhos raros). | Número de ovos |
| **Incu_Sex** | Sexo da ave que incuba os ovos/ninho. | **F** (Fêmea), **M** (Macho), **B** (Ambos). |
| **Incu1, Incu2** | Limites inferior e superior do período de incubação. | Dias |
| **Fldg1, Fldg2** | Limites inferior e superior do período de voo (fledging). | Dias |
| **Para.1** | **Parasita de Ninho** (a espécie parasita outros ninhos). | **1** (Sim), **0** (Não). |
| **Para.2** | **Vítima de Parasitismo de Ninho** (o ninho da espécie é parasitado). | **1** (Sim), **0** (Não). |
| **BrS1, BrS2** | Limites inferior e superior do sucesso reprodutivo (% de ninhos que produzem filhotes). | Porcentagem (%) |
| **Prod1, Prod2** | Produtividade anual por par (número de filhotes criados até o voo). | Número de filhotes |

## 6. Movimento

| Coluna | Descrição | Possíveis Valores |
| :--- | :--- | :--- |
| **Flightlessness** | Capacidade de voo. | **Yes** (Não voa), **No** (Voa), **Partial** (Voo parcial/subespécies não voadoras). |
| **Mig** | **Migração** (movimento anual, regular, sazonal, de longa distância). | **1** (Migrante), **2** (Migrante parcial), **0** (Não Migrante). |
| **Alt** | **Migração Altitudinal/Elevacional** (movimentos regulares de altitude). | **1** (Sim), **0** (Não). |
| **Irreg** | **Movimento Irregular** (nomádico, errático, irruptivo, movimentos sazonais não estruturados). | **1** (Sim), **0** (Não). |
| **Disp** | **Dispersão** de longa distância (geralmente uma vez na vida, após deixar o ninho). | **1** (Sim), **0** (Não). |
| **Sed** | **Sedentário** (espécie residente, que não migra em grande parte). | **1** (Sim), **0** (Não). |

## Referências

[1] Şekercioğlu, Ç. H. et al. (2025). BIRDBASE: A Global Dataset of Avian Biogeography, Conservation, Ecology and Life History Traits. *Scientific Data*, 12, 1558. [https://www.nature.com/articles/s41597-025-05615-3](https://www.nature.com/articles/s41597-025-05615-3)