# Análise de Desmatamento – Rondônia 1992-2020 (ArcGIS Pro)

Projeto desenvolvido durante o curso **GIS for Climate Action** (Esri). O objetivo é quantificar e visualizar a mudança da cobertura do solo no estado de Rondônia (Amazônia brasileira) entre 1992 e 2020, com foco na conversão de floresta para áreas de agricultura e urbanas.

## Cenário

Como analista GIS de uma organização sem fins lucrativos que mapeia o desmatamento na Amazônia, fui responsável por:
- Visualizar a mudança da cobertura do solo entre 1992 e 2020
- Calcular a área (km²) de cada classe de uso do solo
- Detectar quais áreas mudaram de floresta para outras classes (especialmente agricultura e urbano)

## Objetivos

- Processar dados do ESA Land Cover (resolução 300 m) para os anos 1992 e 2020
- Filtrar os dados temporalmente com definition queries
- Calcular a área em km² de cada classe de cobertura do solo (Calculate Field)
- Gerar um raster de mudança categórica (Compute Change Raster – Categorical Difference)
- Quantificar a transição floresta → agricultura/urbano

## Estrutura dos Dados

- **Fonte:** ESA Climate Change Initiative – Land Cover
- **Resolução espacial:** 300 m (cada pixel = 90.000 m²)
- **Projeção:** South America Albers Equal Area Conic (para cálculo de área preciso)
- **Recorte:** Estado de Rondônia, Brasil
- **Classes originais:** 36 tipos de cobertura do solo

## Metodologia

### 1. Preparação dos dados
- Adição das camadas `Rondonia_Land_Cover_1992` e `Rondonia_Land_Cover_2020` a partir do geodatabase do projeto
- Verificação da resolução do pixel (300 m) via metadados do Living Atlas
- Projeção para sistema de área igual (Albers)

### 2. Filtragem temporal (Definition Queries)
- Para 1992: `Start Date ≥ 01/01/1992 AND End Date ≤ 31/12/1992`
- Para 2020: `Start Date ≥ 01/01/2020 AND End Date ≤ 31/12/2020`
- Visualização comparativa com a ferramenta **Swipe** (antes/depois)

### 3. Cálculo de área por classe (Calculate Field)
- Campo criado: `Area_SqKM` (Float)
- Equação: `(!Count! * 90000) * 0.000001`
  - `!Count!` = número de pixels da classe
  - `90000` = área de cada pixel em m² (300 m × 300 m)
  - `0.000001` = conversão de m² para km²

### 4. Detecção de mudanças (Compute Change Raster)
- Ferramenta: **Compute Change Raster** (Image Analyst)
- Método: **Categorical Difference** – mostra todas as transições entre classes
- Filtro: **Changed Pixels Only** – apenas pixels que mudaram de categoria
- Raster de saída: `Rondonia_Land_ComputeChange`

### 5. Interpretação dos resultados
- Análise da tabela de atributos do raster de mudança
- Identificação das áreas que migraram de `Closed to Open Canopy Broadleaved Evergreen Tree Cover` (floresta) para `Rainfed Cropland` (agricultura) e outras classes antrópicas

## Resultados

| Classe | Área em 1992 (km²) | Área em 2020 (km²) | Variação |
|--------|--------------------|--------------------|----------|
| Floresta (Closed/Open Canopy) | ~183.474 | ~134.972 | **-48.502 km²** |
| Agricultura (Rainfed Cropland) | ~587 | ~987 | **+400 km²** |
| Mosaico de Agricultura | ~18.156 | ~56.615 | **+38.459 km²** |


**Conclusão:** Entre 1992 e 2020, Rondônia perdeu cerca de 48.500 km² de floresta, convertida principalmente para agricultura e pastagem. O raster de mudança categórica permitiu identificar exatamente quais áreas deixaram de ser floresta e para qual classe migraram.
<img width="1495" height="731" alt="Mapa de desmatamento 1992 " src="https://github.com/user-attachments/assets/bb4ae22b-d05d-4e46-8e55-b60f71ada495" />
Mapa Desmatamento 1992

<img width="1495" height="731" alt="Mapa de desmatamento 2020" src="https://github.com/user-attachments/assets/7ee91b6b-69b0-49cf-9312-e8ca6934e31c" />
Mapa Desmatamento 2020


## 🛠️ Ferramentas Utilizadas

- **ArcGIS Pro 3.6**
- **ArcGIS Image Analyst Extension** (Compute Change Raster)
- **ArcGIS Spatial Analyst Extension** (cálculos raster)
- **ArcGIS Living Atlas** (dados ESA Land Cover)

## Autora

**Camila Mariana Neri Rosa** – Graduação em Oceanografia (UERJ)  
[LinkedIn](https://www.linkedin.com/in/camila-neri-oceanografia) | [GitHub](https://github.com/camilamarianarosa)
