# Birdbase

O **BIRDBASE** é um banco de dados global de características de aves, contendo informações sobre 78 atributos de todas as espécies de aves (11.589), gêneros (2.398), famílias (254) e ordens (44), com base nas taxonomias aviárias mais recentes publicadas em outubro de 2024 (eBird/Clements v2024), janeiro de 2025 (HBW/BirdLife 9.1), março de 2025 (IOC v15.1), incluindo todas as espécies da primeira lista unificada das aves do mundo publicada em junho de 2025 (AviList).

Compilamos dados ecológicos em nível de espécie a partir de uma variedade de conjuntos de dados publicados, publicações ornitológicas e observações de campo do primeiro autor, abrangendo mais de 9.300 espécies de aves. Os dados foram principalmente reunidos a partir de 367 fontes ornitológicas, incluindo livros regionais, guias de campo, conjuntos de dados especializados e literatura científica primária.

A maior parte desses dados foi consolidada a partir do *Handbook of the Birds of the World / Handbook of the Birds of the World Alive* (atualmente *Birds of the World*), complementada por outras fontes, incluindo *BirdLife International*, literatura ornitológica e observações de campo inéditas dos autores.

O conjunto de dados é disponibilizado em um arquivo Excel, com abas separadas para valores das características, definições das características, detalhes de ninhos e fontes de dados. O dataset está disponível no repositório Figshare para uso público.

O banco de dados contém uma linha por espécie, cobrindo todas as 11.589 espécies. Explicações adicionais sobre as colunas do banco de dados são fornecidas na aba “Legend” da planilha Excel, que também inclui o conteúdo do banco e a lista de fontes em abas separadas.

Foram incluídas 78 características distribuídas em 10 categorias principais: conservação, distribuição geográfica, morfologia, distribuição altitudinal, habitat, dieta, comportamento social, comportamento reprodutivo, demografia e mobilidade.

As características incluem status de conservação (Lista Vermelha da IUCN 2024), distribuição latitudinal, região biogeográfica, endemismo em ilhas, massa corporal, limites altitudinais, habitat principal, amplitude de habitat, dieta principal, amplitude de dieta, especialização ecológica, sociabilidade, tamanho da ninhada, tipo e localização do ninho, e padrões de movimento (Figura 2).


[birdbase](https://springernature.figshare.com/articles/dataset/BIRDBASE_A_Global_Database_of_Avian_Biogeography_Conservation_Ecology_and_Life_History_Traits/27051040?file=55634729)

Nós armazenamos os dados disponibilizados na url acima no cloud storage no formato parquet.

# Birds Of The World

[Url com imagens das espécies](https://birdsoftheworld.org/bow/species)
Para as imagens das aves, nós utilizamos o as requisições ajax contidas na página acima.

# Nomes em português
[Wikipedia das aves do Brasil](https://pt.wikipedia.org/wiki/Lista_de_aves_do_Brasil)
Para a coleta do nome comum em português, utilizamos um web scraping em cima do link acima.


