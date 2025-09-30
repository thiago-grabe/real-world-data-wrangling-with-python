# Real-World Data Wrangling with Python

A comprehensive data wrangling project that analyzes the relationship between pre-existing health/economic conditions and COVID-19 pandemic outcomes across countries.

## Project Overview

This project explores how socioeconomic and health system factors relate to COVID-19 pandemic outcomes. By combining COVID-19 case/death data with World Bank health and economic indicators, we analyze whether countries with better baseline conditions experienced different pandemic trajectories.

## Datasets

1. **COVID-19 Global Data** (Our World in Data)
   - Method: Programmatic CSV download
   - Source: https://github.com/owid/covid-19-data
   - Contains: Cases, deaths, testing data across countries

2. **World Bank Health & Economic Indicators**
   - Method: API access with JSON parsing
   - Source: World Bank Open Data API
   - Contains: Life expectancy, GDP per capita, health expenditure, population

## Setup Instructions

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Installation

1. Clone or download this repository

2. Create a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required packages:
```bash
pip install -r requirements.txt
```

4. Launch Jupyter Notebook:
```bash
jupyter notebook
```

5. Open `Data_Wrangling_Project_Starter.ipynb` and run the cells

## Project Structure

```
real-world-data-wrangling-with-python/
│
├── Data_Wrangling_Project_Starter.ipynb  # Main project notebook
├── requirements.txt                       # Python dependencies
├── README.md                              # This file
│
└── data/                                  # Created when notebook runs
    ├── raw/                               # Raw downloaded data
    └── cleaned/                           # Cleaned and processed data
```

## Data Wrangling Steps

1. **Gather Data**: Download COVID-19 data (CSV) and fetch World Bank indicators (API)
2. **Assess Data**: Identify quality and tidiness issues
3. **Clean Data**: Address inconsistencies, missing values, and structural problems
4. **Store Data**: Save cleaned data with proper versioning
5. **Analyze**: Create visualizations and answer research questions

## Key Skills Demonstrated

- Two different data gathering methods (CSV download + API access)
- Handling missing values and data inconsistencies
- Tidying messy data structures
- Merging datasets from different sources
- Exploratory data analysis with visualizations
- Documentation and reproducible research

## Requirements

See `requirements.txt` for all dependencies. Key packages:
- pandas (data manipulation)
- numpy (numerical operations)
- requests (API calls)
- matplotlib & seaborn (visualization)
- ipykernel & jupyter (notebook support)
