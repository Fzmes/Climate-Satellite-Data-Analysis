# Climate and Satellite Data Analysis for Environmental Monitoring

## 📌 Project Overview
Analysis of climate variables (temperature, precipitation, NDVI) to identify trends, seasonal patterns, and anomalies. Supports environmental monitoring, agricultural planning, and climate resilience strategies.

## 🎯 Relevance to Industrial & Environmental Systems
Climate variability directly impacts:
- Agricultural productivity and food security
- Water resource availability for industrial operations
- Renewable energy generation (solar, wind, hydro)
- Environmental compliance and sustainability reporting
- Morocco's climate adaptation strategy (planned $40B investment by 2050)

## 📊 Dataset
- **Sources**: ERA5 climate reanalysis, MODIS NDVI, local weather stations
- **Variables**: Temperature, precipitation, vegetation index, soil moisture
- **Resolution**: Monthly, 1km-10km spatial resolution

## 🛠 Methodology
1. **Data Processing**: Spatial aggregation, time-series decomposition
2. **Analysis**:
   - Trend analysis using Mann-Kendall test
   - Seasonal decomposition (STL)
   - Change point detection
3. **Visualization**: Heatmaps, time-series plots, anomaly maps

## 📈 Key Findings
- **Temperature**: +1.2°C warming trend observed over 20 years (consistent with IPCC projections)
- **Precipitation**: Increased variability with more extreme events
- **Vegetation**: NDVI shows improving trends in irrigated areas, declining in rain-fed zones

## 🚀 How to Run
```bash
pip install -r requirements.txt
python climate_analysis.py --variable temperature
