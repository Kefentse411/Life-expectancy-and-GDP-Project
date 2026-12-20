# GDP and Life Expectancy Analysis (2000–2015)

## Project Overview

This project explores the relationship between economic development and public health by analysing GDP and life expectancy data across six selected countries between 2000 and 2015.

The analysis investigates whether countries with larger economies tend to have higher life expectancy rates, how GDP has changed over time, and which economic factors may have contributed to the observed economic trends.

The project uses Python for data preparation, exploratory data analysis and visualisation.

## Research Questions

The analysis aims to answer the following questions:

1. Is there a relationship between a country's GDP and its life expectancy?
2. What economic factors could potentially contribute to a country's GDP growth?
3. How has GDP changed across the six selected countries between 2000 and 2015?

## Countries Analysed

- Chile
- China
- Germany
- Mexico
- United States of America
- Zimbabwe

The dataset contains 96 observations, representing six countries across 16 years.

## Data Sources

The project combines data from two sources:

- **World Bank:** GDP and national economic data.
- **World Health Organization (WHO):** Life expectancy at birth.

The original datasets were combined into a single CSV file for analysis.

## Technologies and Libraries

The project was developed using Python and the following libraries:

| Library | Purpose |
|---|---|
| Pandas | Data manipulation and preparation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |

## Exploratory Data Analysis

The project includes the following visualisations:

- **Histogram:** Examines the distribution of life expectancy across the observations.
- **Line Graph:** Illustrates changes in GDP across the six countries over time.
- **Scatter Plot:** Explores the relationship between GDP and life expectancy.
- **Bar Graph:** Compares average GDP across the selected countries.

Logarithmic scaling is used in selected GDP visualisations to accommodate the substantial differences in economic size between countries.

## Key Areas of Investigation

The project also explores possible economic catalysts behind GDP changes:

- China's manufacturing expansion, industrialisation and international trade.
- Chile's copper exports and mining investment.
- Germany's manufacturing and international exports.
- Mexico's manufacturing sector and North American trade integration.
- United States technological innovation and business investment.
- Zimbabwe's economic recovery following dollarisation.

These factors are research hypotheses that require supporting evidence from credible economic publications.

## Key Findings

The exploratory analysis identifies several interesting patterns:

- Countries with larger economies generally exhibit higher life expectancy levels in the dataset.
- China experienced substantial GDP expansion during the observation period.
- Zimbabwe experienced an increase in both GDP and life expectancy.
- GDP trends differ considerably across the six countries.

These observations should not be interpreted as evidence of direct causation.

## Limitations

Several limitations should be considered when interpreting the results:

- The analysis covers only six countries and cannot represent global economic trends.
- The dataset contains 96 observations.
- Total GDP does not account for differences in population size.
- GDP measured in current US dollars can be influenced by inflation and exchange-rate fluctuations.
- Correlation does not establish causation.
- Additional economic indicators would be necessary to investigate the proposed GDP growth catalysts more rigorously.

## Project Structure

```text
GDP-Life-Expectancy-Analysis/
│
├── life_expectancy_gdp.ipynb
├── all_data.csv
└── README.md
```

## How to Run the Project

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate to the project directory:

   ```bash
   cd GDP-Life-Expectancy-Analysis
   ```

3. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `life_expectancy_gdp.ipynb` and execute the notebook cells.

Ensure that `all_data.csv` is located in the same directory as the notebook.

## Future Improvements

Potential extensions to this project include:

- Calculating annual GDP growth rates.
- Incorporating GDP per capita to account for population differences.
- Investigating Pearson and Spearman correlation coefficients.
- Incorporating foreign direct investment, exports, manufacturing and inflation indicators.
- Improving visualisations and statistical analysis.
- Investigating the relationship between economic growth and health outcomes using additional countries.

## Author

Developed as a Python-based exploratory data analysis project to investigate economic development and life expectancy.

**Skills demonstrated:** Python, Pandas, NumPy, Matplotlib, Seaborn, data cleaning, exploratory data analysis and data visualisation.
