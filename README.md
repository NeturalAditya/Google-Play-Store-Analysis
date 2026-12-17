# Google Play Store Analysis

## Project Overview

This project explores Google Play Store data to analyse app popularity, ratings, pricing, categories, and user sentiment. The analysis uses Python to clean, explore, and visualise app data and user reviews.

## Datasets

This project uses two datasets:

1. **Google Play Store Apps (`googleplaystore.csv`)**
   - Contains app information such as category, rating, reviews, installs, price, size, and last updated date.

2. **Google Play Store User Reviews (`googleplaystore_user_reviews.csv`)**
   - Contains user reviews, sentiment classifications, sentiment polarity, and subjectivity scores.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Analysis Performed

- **Data Cleaning:** Handled missing values, removed duplicate records, and corrected data types.
- **Exploratory Data Analysis (EDA):** Analysed app categories, ratings, installs, pricing, app sizes, and update patterns.
- **Data Visualisation:** Created histograms, bar charts, and scatter plots using Matplotlib and Pandas.
- **Sentiment Analysis:** Examined positive, negative, and neutral user reviews using sentiment polarity and subjectivity.
- **Cross-Dataset Analysis:** Combined app ratings and user sentiment to investigate their relationship.

## Key Findings

- FAMILY has the highest number of app listings, with 1,943 apps.
- GAME has the highest total reported installs, approximately 31.54 billion.
- Most apps have ratings concentrated between 4.0 and 4.7.
- Approximately 97% of paid apps are priced at $50 or less.
- Positive reviews account for approximately 64.1% of analysed reviews.
- App ratings and positive review percentages show a moderate positive correlation of approximately 0.438.
- Communication apps have the highest average reported installs per app.

## How to Run

1. Clone or download this repository.
2. Open the project folder in VS Code.
3. Create a virtual environment:

   ```powershell
   python -m venv .venv
   ```

4. Activate the virtual environment:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

5. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

6. Open and run `notebooks/google_play_store_analysis.ipynb`.

## Project Structure

```text
Google-Play-Store-Analysis/
│
├── data/
│   └── raw/
│       ├── googleplaystore.csv
│       ├── googleplaystore_user_reviews.csv
│       └── license.txt
│
├── notebooks/
│   └── google_play_store_analysis.ipynb
│
├── visuals/
│   ├── top_app_categories.png
│   ├── category_installs.png
│   ├── rating_distribution.png
│   ├── paid_app_price_distribution.png
│   ├── sentiment_distribution.png
│   ├── monthly_updates.png
│   └── rating_vs_sentiment.png
│
├── .gitignore
└── README.md
```
