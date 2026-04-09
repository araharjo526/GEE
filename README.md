#GEE Landsat Multi Spectral Index Extractor
A Google Earth Engine (GEE) application for automated annual extraction of spectral indices from Landsat imagery at user-defined field plot locations. Supports 64 spectral indices across vegetation, burn severity, soil, water, drought, and tasseled cap categories, derived from Landsat 5, 7, and 8 Collection 2 Surface Reflectance imagery (1987–2025).

#Developed to support the analysis in:
Raharjo, A.P., Volkova, L., Wagner, B., & Weston, C.J. (in review). Improving spectral differentiation of non-stand-replacing disturbances in temperate resprouter eucalypt forests using Landsat-derived Normalized Burn Ratio (NBR), burn, vegetation, soil, water and drought indices.

| Symbol | Landsat 8 Band          | Landsat 5/7 Band   | Wavelength   |
| ------ | ----------------------- | ------------------ | ------------ |
| B1     | SR_B1 (Coastal/Aerosol) | SR_B1 (Blue proxy) | 0.43-0.45 um |
| B      | SR_B2 (Blue)            | SR_B1 (Blue)       | 0.45-0.51 um |
| G      | SR_B3 (Green)           | SR_B2 (Green)      | 0.53-0.59 um |
| R      | SR_B4 (Red)             | SR_B3 (Red)        | 0.64-0.67 um |
| N      | SR_B5 (NIR)             | SR_B4 (NIR)        | 0.85-0.88 um |
| S1     | SR_B6 (SWIR1)           | SR_B5 (SWIR1)      | 1.57-1.65 um |
| S2     | SR_B7 (SWIR2)           | SR_B7 (SWIR2)      | 2.11-2.29 um |
| T1     | ST_B10 (Thermal)        | ST_B6 (Thermal)    | 10.6-11.2 um |

| Index | Full Name         | Formula                   | Note                         |
| ----- | ----------------- | ------------------------- | ---------------------------- |
| B1    | Coastal / Aerosol | SR_B1                     | L8 only; Blue proxy on L5/L7 |
| B2    | Blue              | SR_B2 (L8) / SR_B1 (L5/7) |                              |
| B3    | Green             | SR_B3 (L8) / SR_B2 (L5/7) |                              |
| B4    | Red               | SR_B4 (L8) / SR_B3 (L5/7) |                              |
| B5    | NIR               | SR_B5 (L8) / SR_B4 (L5/7) |                              |
| B6    | SWIR1             | SR_B6 (L8) / SR_B5 (L5/7) |                              |
| B7    | SWIR2             | SR_B7 (all sensors)       |                              |



| Index | Full Name                                       | Formula                                  | Reference                    |
| ----- | ----------------------------------------------- | ---------------------------------------- | ---------------------------- |
| NDVI  | Normalized Difference Vegetation Index          | (N - R) / (N + R)                        | Rouse et al. (1974)          |
| GNDVI | Green Normalized Difference Vegetation Index    | (N - G) / (N + G)                        | Gitelson et al. (1996)       |
| OSAVI | Optimized Soil-Adjusted Vegetation Index        | (N - R) / (N + R + 0.16)                 | Rondeaux et al. (1996)       |
| MSAVI | Modified Soil-Adjusted Vegetation Index         | 0.5 * (2N + 1 - sqrt((2N+1)^2 - 8(N-R))) | Qi et al. (1994)             |
| VARI  | Visible Atmospherically Resistant Index         | (G - R) / (G + R - B)                    | Gitelson et al. (2002)       |
| CIG   | Chlorophyll Index Green                         | (N / G) - 1                              | Gitelson et al. (2003)       |
| SLAVI | Specific Leaf Area Vegetation Index             | N / (R + S2)                             | Lymburner et al. (2000)      |
| ARVI  | Atmospherically Resistant Vegetation Index      | (N - 2R + B) / (N + 2R + B)              | Kaufman & Tanré (1992)       |
| EVI   | Enhanced Vegetation Index                       | 2.5 * (N - R) / (N + 6R - 7.5B + 1)      | Huete et al. (1997)          |
| SAVI  | Soil-Adjusted Vegetation Index                  | ((N - R) / (N + R + 0.5)) * 1.5          | Huete (1988)                 |
| RNDVI | Reversed Normalized Difference Vegetation Index | (R - N) / (R + N)                        | Themistocleous et al. (2020) |

| Index  | Full Name                            | Formula                           | Reference             |
| ------ | ------------------------------------ | --------------------------------- | --------------------- |
| NDMI   | Normalized Difference Moisture Index | (N - S1) / (N + S1)               | Wilson & Sader (2002) |
| NDSWIR | Normalized Difference SWIR Index     | (N - S1) / (N + S1)               | Gerard et al. (2003)  |
| NMDI   | Normalized Multi-band Drought Index  | (N - (S1 - S2)) / (N + (S1 - S2)) | Wang & Qu (2007)      |

| Index   | Full Name                                                           | Formula                                                                                     | Reference              |
| ------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ---------------------- |
| BSI     | Bare Soil Index                                                     | ((S1 + R) - (N + B)) / ((S1 + R) + (N + B))                                                 | Rikimaru et al. (2002) |
| BITM    | Brightness Index (TM-based)                                         | sqrt((B^2 + G^2 + R^2) / 3)                                                                 | Mathieu et al. (1998)  |
| BaI     | Bareness Index                                                      | R + S1 - N                                                                                  | Lin et al. (2005)      |
| DBSI    | Dry Bareness Index                                                  | (S1 - G)/(S1 + G) - (N - R)/(N + R)                                                         | Rasul et al. (2018)    |
| EMBI    | Enhanced Modified Bare Soil Index                                   | (a - b - 0.5) / (a + b + 1.5); a = (S1 - S2 - N)/(S1 + S2 + N) + 0.5, b = (G - S1)/(G + S1) | Zhao & Zhu (2022)      |
| MBI     | Modified Bare Soil Index                                            | (S1 - S2 - N) / (S1 + S2 + N) + 0.5                                                         | Nguyen et al. (2021)   |
| NDLIOLI | Normalized Difference Bare Land Index for Landsat-OLI               | (R - T1) / (R + T1)                                                                         | Li et al. (2017)       |
| NDSoI   | Normalized Difference Soil Index                                    | (S2 - G) / (S2 + G)                                                                         | Deng et al. (2015)     |
| NSDS    | Normalized Shortwave Infrared Difference Soil-Moisture              | (S1 - S2) / (S1 + S2)                                                                       | Yue et al. (2019)      |
| NSDSI1  | Normalized Shortwave-Infrared Difference Bare Soil Moisture Index 1 | (S1 - S2) / S1                                                                              | Yue et al. (2019)      |
| NSDSI2  | Normalized Shortwave-Infrared Difference Bare Soil Moisture Index 2 | (S1 - S2) / S2                                                                              | Yue et al. (2019)      |
| NSDSI3  | Normalized Shortwave-Infrared Difference Bare Soil Moisture Index 3 | (S1 - S2) / (S1 + S2)                                                                       | Yue et al. (2019)      |

| Index     | Full Name                                   | Formula                                               | Reference                           |
| --------- | ------------------------------------------- | ----------------------------------------------------- | ----------------------------------- |
| ANDWI     | Augmented Normalized Difference Water Index | (B + G + R - N - S1 - S2) / (B + G + R + N + S1 + S2) | Rad et al. (2021)                   |
| MNDWI     | Modified Normalized Difference Water Index  | (G - S1) / (G + S1)                                   | Xu (2007)                           |
| NDVIMNDWI | NDVI-MNDWI Model                            | NDVI - MNDWI                                          | Zhou et al. (2015)                  |
| NDWI      | Normalized Difference Water Index           | (G - N) / (G + N)                                     | McFeeters (1996)                    |
| NWI       | New Water Index                             | (B - (N + S1 + S2)) / (B + (N + S1 + S2))             | Feng (2009)                         |
| WI1       | Water Index 1                               | (G - S2) / (G + S2)                                   | Viaña-Borja & Ortega-Sánchez (2019) |
| WI2       | Water Index 2                               | (B - S2) / (B + S2)                                   | Viaña-Borja & Ortega-Sánchez (2019) |
| WRI       | Water Ratio Index                           | (G + R) / (N + S1)                                    | Shen & Li (2010)                    |

| Index | Full Name                              | Formula                       | Reference                  |
| ----- | -------------------------------------- | ----------------------------- | -------------------------- |
| NDYI  | Normalized Difference Yellowness Index | (G - B) / (G + B)             | Sulik & Long (2016)        |
| CI    | Coloration Index                       | (R - B) / R                   | Escafadal et al. (1994)    |
| RDI   | Ratio Drought Index                    | S2 / N                        | Dong et al. (2023)         |
| DSI   | Drought Stress Index                   | S1 / N                        | Pinder III & McLeod (1999) |
| DSWI1 | Disease-Water Stress Index 1           | N / S1                        | Apan et al. (2010)         |
| DSWI2 | Disease-Water Stress Index 2           | S1 / G                        | Apan et al. (2010)         |
| DSWI3 | Disease-Water Stress Index 3           | S1 / R                        | Apan et al. (2010)         |
| DSWI4 | Disease-Water Stress Index 4           | G / R                         | Apan et al. (2010)         |
| DSWI5 | Disease-Water Stress Index 5           | (N + G) / (S1 + R)            | Apan et al. (2010)         |
| NDDI  | Normalized Difference Drought Index    | (NDVI - NDWI) / (NDVI + NDWI) | Gu et al. (2007)           |

| Index  | Full Name                                     | Formula                                                | Reference          |
| ------ | --------------------------------------------- | ------------------------------------------------------ | ------------------ |
| TCB_sr | Tasseled Cap Brightness (Surface Reflectance) | 0.369B + 0.427G + 0.469R + 0.507N + 0.382S1 + 0.241S2  | Zhai et al. (2022) |
| TCG_sr | Tasseled Cap Greenness (Surface Reflectance)  | -0.287B - 0.269G - 0.409R + 0.815N + 0.064S1 - 0.105S2 | Zhai et al. (2022) |
| TCW_sr | Tasseled Cap Wetness (Surface Reflectance)    | 0.038B + 0.214G + 0.354R + 0.227N - 0.611S1 - 0.635S2  | Zhai et al. (2022) |
| TCA_sr | Tasseled Cap Angle (Surface Reflectance)      | atan2(TCB_sr, TCG_sr)                                  | Zhai et al. (2022) |
| TCT4   | Tasseled Cap Transformation Component 4       | -0.824B + 0.085G + 0.440R - 0.058N + 0.201S1 - 0.277S2 | Baig et al. (2014) |
| TCT5   | Tasseled Cap Transformation Component 5       | -0.329B + 0.056G + 0.106R + 0.186N - 0.435S1 + 0.809S2 | Baig et al. (2014) |
| TCT6   | Tasseled Cap Transformation Component 6       | 0.108B - 0.902G + 0.412R + 0.058N - 0.026S1 + 0.025S2  | Baig et al. (2014) |

| Index | Full Name         | Formula                   | Note                         |
| ----- | ----------------- | ------------------------- | ---------------------------- |
| B1    | Coastal / Aerosol | SR_B1                     | L8 only; Blue proxy on L5/L7 |
| B2    | Blue              | SR_B2 (L8) / SR_B1 (L5/7) |                              |
| B3    | Green             | SR_B3 (L8) / SR_B2 (L5/7) |                              |
| B4    | Red               | SR_B4 (L8) / SR_B3 (L5/7) |                              |
| B5    | NIR               | SR_B5 (L8) / SR_B4 (L5/7) |                              |
| B6    | SWIR1             | SR_B6 (L8) / SR_B5 (L5/7) |                              |
| B7    | SWIR2             | SR_B7 (all sensors)       |                              |
