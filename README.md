# food-prices-and-health-analysis


# The Impact of Food Prices on Health

### A Comparative Food Security Analysis of Nigeria, Benin, Cameroon, Chad and Niger

## Project Overview

This project examines the relationship between food prices, the
affordability of healthy diets and undernourishment across five West
African countries: **Nigeria, Benin, Cameroon, Chad and Niger**.

It combines food-security indicators with supporting evidence on
food-price anomalies, employment structure, agricultural production and
international food trade. The analysis uses Python for data preparation,
exploratory analysis, statistical comparison and visualisation.

The project was developed as an analytical case study to understand food
affordability and nutrition-related challenges across the selected
countries.

## Research Objectives

-   Assess the cost and affordability of healthy diets.
-   Examine undernourishment trends from 2017 to 2021.
-   Explore the association between diet affordability, healthy diet
    cost and undernourishment.
-   Examine food-price anomalies and employment structure as contextual
    indicators.
-   Explore selected agricultural production and food-trade patterns.
-   Present evidence-based observations and recommendations.

## Countries Covered

-   Benin
-   Cameroon
-   Chad
-   Niger
-   Nigeria

## Data and Study Periods

The project uses separate datasets for the different indicators. **The
datasets were not combined into one master dataset**, because their
indicators, reporting periods and levels of coverage differ. They were
analysed separately and compared where the country and time dimensions
made comparison appropriate.

  -----------------------------------------------------------------------
  Analytical area                     Period
  ----------------------------------- -----------------------------------
  Healthy diet cost                   2017--2021

  Population unable to afford a       2017--2021
  healthy diet                        

  Prevalence of undernourishment      2001--2021 dataset; principal
                                      comparison 2017--2021

  Food-price anomaly indicator        2010--2021

  Employment by economic sector       1991--2022

  Selected crop production            2017--2021

  Selected food imports and exports   2017--2021
  -----------------------------------------------------------------------

The analysis draws on FAO food-security indicators and FAOSTAT datasets
assembled for the study. Refer to the source information accompanying
each dataset when reusing the data.

## Tools and Technologies

-   **Python** --- data cleaning, analysis and visualisation
-   **Pandas** --- data manipulation and aggregation
-   **NumPy** --- numerical operations
-   **Matplotlib / Seaborn** --- charts and visual exploration
-   **Jupyter Notebook / Google Colab** --- analysis environment
-   **Microsoft Word** --- case study report
-   **Microsoft PowerPoint** --- presentation of findings

## Analytical Workflow

1.  Imported the individual datasets.
2.  Filtered records for the five selected countries and relevant
    periods.
3.  Standardised fields and prepared data for analysis.
4.  Checked missing values, duplicates and data coverage.
5.  Calculated descriptive statistics and country-level comparisons.
6.  Compared period endpoints and percentage or percentage-point
    changes.
7.  Calculated Pearson correlation coefficients for selected indicator
    pairs.
8.  Examined agricultural production and food-trade patterns.
9.  Created charts and interpreted the results in the context of the
    study objectives.

## Key Findings

### Healthy Diet Cost

-   Average healthy diet cost was highest in Nigeria (3.900 in the
    dataset's reported units).
-   Healthy diet costs increased between 2017 and 2021 in all five
    countries.
-   Nigeria recorded the largest increase over the period (+21.32%).

**Data note:** The cost unit/currency was not independently confirmed in
the working dataset. Values are therefore presented in the dataset's
original units.

### Affordability of Healthy Diets

In 2021, the estimated share of the population unable to afford a
healthy diet was: - Nigeria: **93.6%** - Niger: **92.0%** - Chad:
**83.1%** - Benin: **82.6%** - Cameroon: **60.5%**

These results indicate that healthy diet affordability remained a
substantial challenge across the five countries.

### Undernourishment

-   Undernourishment increased in all five countries between 2017 and
    2021.
-   Chad recorded the highest prevalence in 2021 (31.4%).
-   Nigeria recorded the largest increase over the period (+5.8
    percentage points).

### Correlation Analysis

-   Diet unaffordability and undernourishment: **Pearson r = +0.31**.
-   Healthy diet cost and undernourishment: **Pearson r = -0.197**.

These are weak pooled associations. Country-level patterns differed, and
the correlations do not establish causation.

### Food Prices, Employment, Agriculture and Trade

-   The food-price anomaly indicator was positive in 2021 for all four
    countries with available data; Chad had no observations for this
    indicator.
-   Agriculture accounted for a high average share of employment in Chad
    (76.71%) and Niger (76.46%) over the available period.
-   Agricultural production trends varied by country and crop. Nigeria
    recorded increases in maize, millet and rice production between 2017
    and 2021.
-   Nigeria recorded approximately 27.61 million tonnes of wheat imports
    across the available records, valued at approximately US\$7.27
    billion.

These supporting indicators provide context on food systems and
potential supply exposure. They do not, by themselves, explain retail
food prices or prove that imports caused domestic price increases.

## Visualisations

The report includes seven charts: 1. Healthy diet cost comparison 2.
Healthy diet unaffordability 3. Undernourishment trends 4. Diet
unaffordability and undernourishment relationship 5. Food-price
anomalies 6. Agricultural production changes 7. Nigeria wheat imports

## Repository Structure

A suggested repository layout is:

``` text
food-prices-and-health-analysis/
│
├── data/
│   ├── raw/
│   │   ├── healthy_diet_cost.csv
│   │   ├── diet_affordability.csv
│   │   ├── undernourishment.csv
│   │   ├── food_price_anomalies.csv
│   │   ├── employment_by_sector.csv
│   │   ├── agricultural_production.csv
│   │   └── food_trade.csv
│   │
│   └── cleaned/
│
├── notebooks/
│   └── food_security_analysis.ipynb
│
├── visualizations/
│   ├── healthy_diet_cost.png
│   ├── diet_affordability.png
│   ├── undernourishment.png
│   ├── affordability_vs_undernourishment.png
│   ├── food_price_anomalies.png
│   ├── agricultural_production_changes.png
│   └── nigeria_wheat_imports.png
│
├── reports/
│   └── Food_Prices_and_Health_Case_Study_Report_with_Charts.docx
│
├── presentation/
│   └── Food_Prices_and_Health_Case_Study_Presentation.pptx
│
└── README.md
```

Update filenames in this structure to match the files actually committed
to the repository. Do not create empty folders or include files that are
not part of the published project.

## How to Explore the Project

1.  Open the notebook in the `notebooks/` folder using Jupyter Notebook
    or Google Colab.
2.  Review the data preparation and analysis steps.
3.  Explore the charts in `visualizations/`.
4.  Read the full case study report in `reports/`.
5.  Review the presentation in `presentation/` for a concise summary of
    the research.

If running the notebook, use the dataset files and file paths specified
in its data-loading cells. Install any missing Python packages in the
notebook environment before execution.

## Limitations

-   The main country comparisons for diet cost, affordability and
    undernourishment cover five countries and a relatively short period.
-   Country-level correlations use only five annual observations and
    should be interpreted cautiously.
-   Correlation does not establish a causal relationship.
-   The healthy diet cost unit/currency was not independently verified.
-   Chad had no available observations for the selected food-price
    anomaly comparison.
-   Agricultural production does not directly measure food availability,
    household purchasing power or retail prices.
-   Export data coverage was incomplete, so a complete net-trade balance
    was not calculated.
-   The available health indicators did not include specific measures
    such as child stunting, wasting or diet-related diseases.

## Recommendations

The analysis points to the importance of: - Improving access to
affordable nutritious foods. - Strengthening targeted social protection
for vulnerable households. - Supporting resilient agricultural
production and productivity. - Reducing post-harvest losses through
better storage and transport. - Improving food-price and market
monitoring. - Maintaining reliable food-trade channels. - Strengthening
nutrition programmes and food-security data collection.

## Sadiq Kabiru Samuel

**Prepared as a food security and data analytics case study.**
for the research. Findings are descriptive and exploratory; they should
not be interpreted as proof of causation or as official policy
conclusionjjkb
