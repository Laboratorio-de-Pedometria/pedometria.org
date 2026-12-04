---
draft: false
# Documentation: https://wowchemy.com/docs/managing-content/

title: "MapBiomas Solo"
slug: mapbiomas
url: /mapbiomas/
summary: " "
authors:
  - admin
tags:
  - MapBiomas
categories:
  - Projeto
  - Pesquisa
  - Desenvolvimento
  - Extensão
date: 2024-05-13

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
# Focal points: Smart, Center, TopLeft, Top, TopRight, Left, Right, BottomLeft, Bottom, BottomRight.
image:
  caption: ""
  focal_point: ""
  preview_only: true

# Custom links (optional).
#   Uncomment and edit lines below to show custom links.
# links:
# - name: Follow
#   url: https://twitter.com
#   icon_pack: fab
#   icon: twitter
---

## MapBiomas Solo

O **MapBiomas** é uma rede colaborativa formada por ONGs, universidades e startups de tecnologia que produz mapas anuais de cobertura e uso da terra, além de monitorar mensalmente a superfície de água e as cicatrizes de fogo no Brasil desde 1985. Desde 2023, a iniciativa passou a mapear também as propriedades do solo em todo o território nacional com resolução espacial de 30 metros, frente liderada tecnicamente pelo Laboratório de Pedometria.

O objetivo do **MapBiomas Solo** é revelar a dinâmica espaço-temporal do carbono orgânico do solo (COS) e sua relação com as mudanças na cobertura e uso da terra, o clima e o manejo, além de fornecer mapas espaciais de referência para atributos físicos do solo brasileiro. Empregando dados de campo padronizados, sensoriamento remoto, computação em nuvem e algoritmos de aprendizado de máquina, o projeto disponibiliza séries temporais anuais e mapas estáticos de alta resolução espacial.

### Produtos gerados

Todos os mapas gerados pelo MapBiomas Solo possuem resolução espacial de 30 metros e cobrem a totalidade do território brasileiro:

| Propriedade do solo | Definição |
| :--- | :--- |
| **Estoque de carbono orgânico do solo (COS)** | Mapas de estoques de COS (0 a 255 t/ha) |
| **Distribuição do tamanho de partículas** | Mapas de teores (%) de areia, silte e argila |
| **Textura** | Mapas de classes texturais do solo |
| **Pedregosidade** | Mapas de profundidade até limiares de pedregosidade: dominante (volume > 50%) e extrema (volume > 90%) |

---

### Conceito

O MapBiomas Solo fundamenta-se nos princípios do **mapeamento digital de solos** para estimar propriedades edáficas no espaço e no tempo a partir de relações estatísticas entre amostras de campo e covariáveis ambientais espacialmente exaustivas que representam os fatores e processos de formação do solo.

O fluxo de trabalho integra dados padronizados e harmonizados de campo, variáveis preditoras estáticas e dinâmicas e algoritmos baseados em aprendizado de máquina. Após a predição espacial, os resultados passam por etapas de pós-processamento — garantindo coerência física e derivando produtos temáticos — e são submetidos à avaliação qualitativa e quantitativa.

---

### Amostras de treinamento

As amostras de campo utilizadas no treinamento dos modelos provêm do **Repositório SoilData** ([soildata.mapbiomas.org](http://soildata.mapbiomas.org/)), que reúne levantamentos depositados por pesquisadores e coletas realizadas pela equipe do projeto e parceiros.

Os dados passam por verificações automáticas e manuais de consistência e qualidade (abrangendo coordenadas geográficas, datas, profundidades e resultados laboratoriais de carbono orgânico, granulometria, fragmentos grossos, densidade do solo, entre outras). Em seguida, registros sem georreferenciamento válido são descartados e aplicam-se correções guiadas por especialistas, interpolação vertical, modelos estatísticos para preenchimento de lacunas analíticas e transformações matemáticas adequadas às variáveis modeladas. O conjunto consolidado reúne milhares de pontos e camadas distribuídos pelo Brasil.

---

### Variáveis preditoras

As variáveis preditoras (covariáveis ambientais) são camadas espaciais obtidas de bases públicas abertas e da própria rede MapBiomas, sendo divididas em **estáticas** (fatores de longa duração que estruturam a variação espacial e vertical do solo) e **dinâmicas** (mudanças anuais e trajetórias temporais da paisagem):

| Fator ou vetor | Variável preditora | Tipo de variável |
| :--- | :--- | :--- |
| **Solo** | Probabilidade de ocorrência de classes de solo e ambientes pedológicos | Contínua e categórica; estática |
| **Clima** | Classificação climática, resumos climáticos decadais e presença/recorrência de lâmina d'água | Categórica e numérica; estática e dinâmica |
| **Organismos** | Regiões fitoecológicas (fitofisionomia) e domínios ambientais | Categórica; estática |
| **Cobertura e uso da terra** | Duração, persistência e trajetórias temporais de classes de uso; índices espectrais de vegetação ponderados no tempo (NDVI, EVI) | Contínua; dinâmica |
| **Degradação e fogo** | Proximidade a bordas de uso antrópico; recorrência acumulada de fogo e tempo desde o último evento | Contínua; dinâmica |
| **Relevo** | Variáveis morfométricas e hidrológicas do terreno (elevação, declividade, curvaturas, índice topográfico composto, altura acima da drenagem mais próxima) | Contínua; estática |
| **Geologia** | Províncias estruturais, subprovíncias e grupos litológicos de intemperismo | Categórica; estática |
| **Território e posição** | Biomas, zona costeira, domínios naturais, distância euclidiana a feições naturais (áreas arenosas, afloramentos rochosos, áreas úmidas) e posição espacial | Categórica e contínua; estática |

Para cada propriedade modelada, os subconjuntos finais de preditores e os hiperparâmetros dos modelos são definidos por critérios estatísticos.

---

### Modelagem e mapeamento

A partir do cruzamento das amostras de campo com as covariáveis ambientais, modelos de aprendizado de máquina baseados são ajustados de forma independente para cada propriedade primária.

Para o **estoque anual de COS** Adota-se uma abordagem de substituição espaço-tempo, associando as amostras de campo às covariáveis estáticas e dinâmicas do ano de amostragem para estimar o estoque até a profundidade alvo. O modelo treinado é então aplicado ano a ano, atualizando-se as covariáveis dinâmicas de cada período, seguido de checagem de consistência temporal e aplicação de máscaras.

No caso da **granulometria**, emprega-se predição espacial estática em camadas alvo modelando as proporções composicionais de areia, silte, argila e fração grossa, posteriormente retrotransformadas para a escala percentual. As frações de terra fina são agregadas nos intervalos de profundidade de interesse e classificadas em diferentes esquemas texturais, com aplicação de máscaras de água permanente e rocha.

<!-- Inserir imagem: triângulos_texturais_pt.png -->
<img src="/mapbiomas/triangulos_texturais_pt.png" alt="Triângulos texturais" class="img-responsive ls-is-cached lazyloaded">

Já para a **pedregosidade**, o conteúdo gravimétrico predito de fragmentos grossos ao longo do perfil é convertido para base volumétrica a partir das densidades da fração grossa e da terra fina, permitindo identificar verticalmente a profundidade em que o volume acumulado atinge os limiares de pedregosidade dominante (50%) e extrema (90%).

O pré-processamento e a modelagem dos dados pontuais são executados localmente em **R** e **Python**, enquanto o processamento das covariáveis e a predição espacial em escala nacional ocorrem em nuvem via **Google Earth Engine**.

---

### Acesso aos dados e códigos

* **Visualização e download dos mapas:** [Plataforma MapBiomas](https://plataforma.mapbiomas.org/) (módulo Solo)
* **Dados de treinamento:** [Repositório SoilData](http://soildata.mapbiomas.org/)
* **Códigos-fonte (licença aberta):** [GitHub — MapBiomas Brazil Soil](https://github.com/mapbiomas/brazil-soil)
* **Detalhamento metodológico completo:** [ATBD -- Documento de Base Téorica do Algoritmo](https://data.mapbiomas.org/dataverse/brazil-soil/?q=ATBD)
