# Madinah Al-Munawwarah — Flood Risk Analysis & Drainage Network

## Overview
A GIS-based spatial analysis project that identifies flood risk points across Madinah Al-Munawwarah by detecting intersections between the city's waterway network and road infrastructure. The project provides actionable recommendations for each risk point based on waterway type and severity.

## Objectives
- Map the drainage and waterway network of Madinah Al-Munawwarah
- Identify road-waterway intersections as flood risk points
- Classify risk levels and propose engineering solutions
- Visualize findings through interactive and static maps

## Data Sources
- **Geofabrik / OpenStreetMap** — Road and waterway shapefiles for Saudi Arabia
- **Amanat Al-Madinah Al-Munawwarah** — Rainwater drainage infrastructure statistics (2024)

## Key Findings
| Waterway Type | Risk Points | Risk Level |
|---------------|-------------|------------|
| River | 404 | 🔴 High |
| Drain | 174 | 🟠 Medium |
| Stream | 143 | 🟡 Low-Medium |
| **Total** | **721** | — |

## Top Waterways by Risk
| Waterway | Risk Points | Recommended Solution |
|----------|-------------|----------------------|
| شعيب بطحان | 55 | Construct reinforced culverts & flood barriers |
| وادي العقيق | 47 | Widen channel & install box culverts |
| وادي العاقول | 42 | Build retention basin & reinforced bridge |
| وادي ابو سدر | 22 | Install earthen barriers & deepen channel |
| شعيب المخروقة | 18 | Line channel with concrete & add drainage gates |

## Outputs
| File | Description |
|------|-------------|
| `madinah_waterways.png` | Static map of the waterway network |
| `madinah_roads_waterways.png` | Road and waterway overlay map |
| `madinah_flood_risk.html` | Interactive flood risk map |
| `madinah_final.html` | Final interactive map with recommendations |
| `risk_by_type.png` | Bar chart of risk points by waterway type |

## Tools & Technologies
- **Python** — Core programming language
- **GeoPandas** — Spatial data processing
- **Folium** — Interactive map visualization
- **Matplotlib / Seaborn** — Static charts and maps
- **Jupyter Notebook** — Analysis environment

## How to Run
```bash
pip install geopandas folium matplotlib seaborn pyogrio
jupyter notebook drainage_analysis.ipynb
```

## Author
Adel — GIS & Data Science Analyst  
Madinah Al-Munawwarah, Saudi Arabia  
2025
