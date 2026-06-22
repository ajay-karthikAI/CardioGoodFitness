# Cardio Good Fitness Customer Analysis

This project analyzes customer purchase data for Cardio Good Fitness treadmill products. The goal is to understand who buys each treadmill model, identify customer segments, and recommend how each product should be positioned in marketing.

The analysis is delivered as a Jupyter notebook and an exported HTML report. It uses exploratory data analysis, summary statistics, and visualizations to compare customers across product type, gender, marital status, age, education, income, usage, self-reported fitness, and expected weekly miles.

## Project Files

| File | Description |
| --- | --- |
| `CardioGoodFitnessProject-Final.ipynb` | Main Jupyter notebook containing the full analysis, visualizations, customer profiles, insights, and recommendations. |
| `CardioGoodFitnessProject-Final.html` | HTML export of the final notebook for easy viewing without running Jupyter. |
| `CardioGoodFitness.csv` | Source dataset used for the analysis. |

## Dataset Overview

The dataset contains 180 customer records and 9 variables:

| Column | Description |
| --- | --- |
| `Product` | Treadmill model purchased: `TM195`, `TM498`, or `TM798`. |
| `Age` | Customer age. |
| `Gender` | Customer gender. |
| `Education` | Years of education completed. |
| `MaritalStatus` | Customer marital status. |
| `Usage` | Expected treadmill usage per week. |
| `Fitness` | Self-rated fitness level on a 1-5 scale. |
| `Income` | Customer income. |
| `Miles` | Expected miles run per week. |

## Analysis Goals

- Explore the distribution of customer demographics and treadmill purchases.
- Compare customer behavior across the three treadmill models.
- Identify which customer segments are most associated with each product.
- Build customer profiles for `TM195`, `TM498`, and `TM798`.
- Provide marketing recommendations based on observed patterns.

## Methods Used

- Data inspection and validation
- Univariate analysis
- Multivariate analysis
- Grouped summary statistics
- Correlation analysis
- Count plots, histograms, box plots, violin plots, line plots, and heatmaps
- Customer segmentation by treadmill model

## Key Findings

- `TM195` is the most popular treadmill model and has broad appeal across genders, age groups, and fitness levels.
- `TM498` performs similarly to `TM195`, but shows a notable opportunity among women, especially those looking for a practical fitness product.
- `TM798` has the smallest customer base, but attracts more dedicated users with higher expected usage, higher expected mileage, higher self-rated fitness, and higher income.
- Customers purchasing `TM798` are more likely to be younger, fit, high-income customers, especially men.
- Lower-income and average-fitness customers are more likely to purchase `TM195` or `TM498`.
- Partnered customers tend to show higher income and higher expected treadmill usage than single customers.

## Recommendations

- Market `TM195` as an accessible beginner-friendly treadmill for general fitness and weight management.
- Position `TM498` as a practical mid-range option, with targeted campaigns for women and customers seeking consistent home workouts.
- Brand `TM798` as a premium treadmill for athletes, fitness enthusiasts, and high-usage customers.
- Use income, expected usage, and fitness level as key segmentation variables when designing product-specific marketing campaigns.
- Expand messaging for older customers around maintaining long-term health and fitness, especially for the broadly appealing `TM195`.

## How to Run the Notebook

1. Clone or download this repository.
2. Install the required Python packages:

   ```bash
   pip install numpy pandas matplotlib seaborn jupyter
   ```

3. Open the notebook:

   ```bash
   jupyter notebook CardioGoodFitnessProject-Final.ipynb
   ```

4. Run the cells from top to bottom.

The notebook expects `CardioGoodFitness.csv` to be in the same folder as the notebook.

## Tools and Libraries

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Final Deliverables

- A complete exploratory data analysis notebook
- An HTML version of the analysis for easy sharing
- Customer profiles for all three treadmill products
- Data-driven marketing recommendations for Cardio Good Fitness
