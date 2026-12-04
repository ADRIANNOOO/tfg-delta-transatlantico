# ¿Dónde volar el próximo avión?

**Asignación de capacidad en la red transatlántica de Delta Air Lines mediante modelos de demanda y aprendizaje automático**

Trabajo de Fin de Grado · Business Analytics · Universidad Francisco de Vitoria · Curso 2026/27
Autor: Adrián Quintero

## Datos

La carpeta `data/raw` contiene los archivos originales tal como se descargaron de las fuentes oficiales, sin ninguna modificación. La limpieza y transformación se hará con código en carpetas aparte.

| Carpeta | Fuente | Contenido | Periodo |
|---|---|---|---|
| `01_BTS_T100` | [Bureau of Transportation Statistics](https://www.transtats.bts.gov/DatabaseInfo.asp?QO_VQ=EEE) | T-100 International Segment: pasajeros, asientos y vuelos por ruta | 2015 – julio 2026 |
| `02_BTS_Form41` | [Bureau of Transportation Statistics](https://www.transtats.bts.gov/DatabaseInfo.asp?QO_VQ=EGI) | Form 41, P-5.2 y P-12(a): costes operativos y combustible | 1990 – 2026 |
| `03_BTS_Master_Coordinate` | [Bureau of Transportation Statistics](https://www.transtats.bts.gov/Tables.asp?QO_VQ=IMI) | Coordenadas de aeropuertos | Histórico |
| `04_Census_ACS` | [U.S. Census Bureau](https://data.census.gov) | ACS 1-year, B04006 (ascendencia) y B05006 (país de nacimiento) | 2025 |
| `05_Census_delimitacion` | [U.S. Census Bureau](https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html) | Condados que forman cada área metropolitana | 2023 |
| `06_BEA_CAGDP1` | [Bureau of Economic Analysis](https://apps.bea.gov/regional/downloadzip.cfm) | PIB por condado | 2001 – 2024 |
| `07_Eurostat` | Eurostat ([avia_paoa](https://doi.org/10.2908/AVIA_PAOA), [met_pjanaggr3](https://doi.org/10.2908/MET_PJANAGGR3), [met_10r_3gdp](https://doi.org/10.2908/MET_10R_3GDP)) | Pasajeros por aeropuerto, población y PIB metropolitano | 2015 – 2025 |

Los CSV de Eurostat están comprimidos en un zip para poder subirlos a GitHub; su contenido es el original.
