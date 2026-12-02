# Toyota Price Analysis | Kolesa.kz

## Project Overview

This project explores the Toyota automotive market in Kazakhstan using 10,020 vehicle listings collected from [Kolesa.kz](https://kolesa.kz/).

The primary objective is to identify the key factors associated with vehicle asking prices, analyze market patterns, evaluate the relative attractiveness of listings, and explore machine learning approaches to price prediction.

The project covers the complete data analytics workflow, from web scraping and data preprocessing to statistical analysis, predictive modeling, and interactive business intelligence visualization.

## Project Objectives

- Collect real-world automotive market data through web scraping.
- Clean, preprocess, and transform vehicle listing data.
- Identify relationships between vehicle characteristics and asking prices.
- Compare prices across Toyota models, age groups, and vehicle conditions.
- Develop custom features for evaluating market positioning.
- Apply statistical hypothesis testing and machine learning.
- Present analytical insights through an interactive Power BI dashboard and a research report.

## Dataset

The original dataset contains 10,020 Toyota listings with 10 attributes. After initial preprocessing and duplicate removal, the dataset contains 9,517 records.

| Feature | Description |
|---|---|
| title | Vehicle model and listing title |
| price | Asking price in KZT |
| year | Vehicle production year |
| body_type | Vehicle body type |
| volume | Engine displacement |
| fuel | Fuel type |
| gearbox | Transmission type |
| mileage | Vehicle mileage in kilometers |
| color | Exterior color |
| type | New or used vehicle |

The data represents advertised asking prices rather than confirmed transaction prices.

## Methodology

### 1. Data Collection

Vehicle listings were collected from Kolesa.kz using Python, Requests, and BeautifulSoup.

### 2. Data Cleaning and Preprocessing

- Missing value treatment
- Duplicate removal
- Data type conversion
- Numerical and categorical data transformation
- Data quality assessment

### 3. Feature Engineering

Additional analytical features were developed to capture vehicle usage, relative pricing, and market positioning.

| Feature | Purpose |
|---|---|
| Car Age | Vehicle age |
| Mileage per Year | Average annual mileage |
| Usage Intensity | Vehicle usage classification |
| Price Index | Price relative to comparable listings |
| Mileage Index | Mileage relative to comparable listings |
| Deal Score | Combined relative price and mileage assessment |
| Value Band | Listing attractiveness classification |
| Model Popularity | Model representation in the dataset |
| Price Retainer | Relative price positioning |

The Deal Score combines relative price and mileage to identify potentially attractive or overpriced listings. It is an exploratory indicator rather than a validated measure of vehicle quality.

### 4. Exploratory Data Analysis

The exploratory analysis focuses on:

- Price and mileage distributions
- Vehicle age and production year
- Model popularity
- Body type and fuel type comparisons
- Correlation analysis
- New versus used vehicle prices
- Market segmentation and relative listing value

### 5. Statistical Analysis

Welch's t-test was applied to investigate differences in mean log asking prices between new and used vehicles.

The results indicate a statistically significant difference between the two groups. However, differences in vehicle age and model composition should also be considered when interpreting the results.

### 6. Machine Learning

Random Forest and XGBoost regression models were explored for vehicle price prediction.

The research report additionally evaluates a Random Forest model using vehicle characteristics without directly price-derived predictors.

| Evaluation Metric | Random Forest Benchmark |
|---|---:|
| R² | 0.953 |
| MAE | 1.39 million KZT |
| RMSE | 2.12 million KZT |
| Test Sample | 1,877 listings |

These results represent the additional experiment documented in the research report. The original notebook contains price-derived features that introduce target leakage, so its reported model scores should not be interpreted as independent predictive performance.

## Key Findings

| Indicator | Result |
|---|---:|
| Original listings | 10,020 |
| Deduplicated listings | 9,517 |
| Listings with consistent vehicle fields | 9,359 |
| Median asking price | 7.60 million KZT |
| Mean asking price | 10.49 million KZT |
| Median new vehicle price | 25.19 million KZT |
| Median used vehicle price | 7.50 million KZT |

Vehicle age, mileage, and engine displacement are associated with differences in asking prices. Newer vehicles generally have higher prices, while higher mileage is associated with lower prices.

Comparisons within similar vehicle groups provide more meaningful pricing insights than a single market-wide average.

## Power BI Dashboard

The interactive Power BI dashboard provides an overview of the Toyota market and supports exploratory analysis through dynamic filtering.

Dashboard components include:

- Total vehicle listings
- Median asking price
- Average mileage
- Median price by model
- Vehicle distribution by body type
- Mileage and price comparisons
- Fuel type distribution
- Value band segmentation
- Interactive filters

The dashboard is available in the repository as a Power BI Desktop file.

## Research Report

The accompanying research report presents the analytical methodology, statistical findings, predictive modeling benchmark, data quality assessment, and research limitations.

[View Research Report (PDF)](Toyota_Kolesa.pdf)

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Web Scraping | Requests, BeautifulSoup |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistical Analysis | SciPy |
| Machine Learning | Scikit-learn, XGBoost |
| Business Intelligence | Microsoft Power BI |
| Development Environment | Jupyter Notebook |
| Research Documentation | LaTeX, Overleaf |

## Repository Structure

```text
toyota-price-analysis-kolesa-kz/
├── README.md
├── kolesa_toyota.csv
├── toyota-prices-analysis-kolesa-kz.ipynb
├── toyota-price-analysis-kolesa-kz_dashboard.pbix
└── Toyota_Kolesa.pdf
```

## Getting Started

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn xgboost requests beautifulsoup4 jupyter
```

Place the dataset and notebook in the same directory, then launch Jupyter Notebook:

```bash
jupyter notebook
```

Open the analysis notebook and run the relevant cells using the supplied dataset. The web scraping section demonstrates the collection approach and is not required to explore the existing data.

To explore the interactive dashboard, open the PBIX file using Microsoft Power BI Desktop.

## Limitations

- The dataset contains asking prices rather than actual sale prices.
- Some vehicle characteristics were affected by parsing errors and missing value imputation.
- Listing identifiers and publication dates are unavailable.
- The original predictive models contain target leakage.
- Production-year comparisons do not represent market changes over calendar time.
- The original dashboard aggregates mileage and price by model, which limits vehicle-level interpretation.

These limitations are discussed in greater detail in the research report.

## Conclusion

This project demonstrates the application of data analytics, statistical methods, machine learning, and business intelligence to a real-world automotive market.

The analysis provides insights into Toyota vehicle pricing in Kazakhstan and establishes a foundation for more advanced market segmentation, vehicle valuation, and predictive analytics.

## Data Source

[Kolesa.kz](https://kolesa.kz/) — Kazakhstan automotive marketplace.

This project was developed for educational, research, and portfolio purposes.
