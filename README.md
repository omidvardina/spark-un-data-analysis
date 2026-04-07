# UN Data Analysis with PySpark

## Overview
This project analyzes the relationship between economic growth, quality of life, and environmental impact across countries using PySpark.

The analysis focuses on three key indicators:
- GDP per capita (economic performance)
- Life expectancy (quality of life)
- CO₂ emissions (environmental impact)

## Tech Stack
- PySpark
- Python
- Google Colab
- Data Visualization (Matplotlib)

## Dataset
Data was sourced from:
- United Nations datasets
- World Bank (World Development Indicators)

The datasets include:
- ~190 countries
- Time range: 1990–2023
- Multiple socio-economic and environmental indicators

## Data Processing
- Converted data from wide → long format using Spark transformations
- Removed null and invalid values
- Standardized data types (year, numeric values)
- Filtered valid countries using ISO codes
- Aligned datasets by common countries and years
- Joined datasets using (country_code, year)

## Key Insights

### 1. GDP Growth Trends
- Countries show different growth patterns
- China shows rapid growth
- India shows gradual growth
- Developed countries (e.g., Canada) remain stable

### 2. GDP vs Life Expectancy
- Strong positive relationship
- Higher income → higher life expectancy
- Diminishing returns at higher GDP levels

### 3. GDP vs CO₂ Emissions
- Positive relationship between GDP and emissions
- Significant variation across countries
- Some countries achieve high GDP with lower emissions

### 4. Country Comparison
- High GDP countries: high life expectancy but high emissions
- Low GDP countries: lower life expectancy and emissions

### 5. Efficiency Analysis
- Measured CO₂ per unit of GDP
- Some countries show more sustainable growth patterns

## How to Run

1. Open the notebook in Google Colab or Jupyter
2. Install PySpark if needed:
```bash
pip install pyspark
```
3. Run all cells
