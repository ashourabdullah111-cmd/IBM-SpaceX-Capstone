# IBM SpaceX Data Science Capstone Project

## Project Overview

This project analyzes historical SpaceX Falcon 9 launch records to investigate launch performance and identify factors associated with successful first-stage landings. It combines data collection, data wrangling, exploratory data analysis, SQL queries, interactive visualizations, and machine learning.

## Project Objectives

- Collect and prepare SpaceX Falcon 9 launch data.
- Explore launch patterns and landing outcomes.
- Analyze launch records using SQL.
- Visualize geographical relationships between launch sites and nearby infrastructure.
- Develop and evaluate a machine learning classification model to predict first-stage landing outcomes.

## Data Collection

Data was collected using two approaches:

- **SpaceX API:** Retrieved launch information, booster versions, and launch site details using Python Requests and API data processing.
- **Web Scraping:** Used Python Requests and BeautifulSoup to retrieve and parse Wikipedia launch records. Extracted the Falcon 9 launch table and converted it into a Pandas DataFrame using `pd.read_html()`.

## Data Analysis and Visualization

The project includes:

- Data wrangling and data quality assessment using Pandas.
- Exploratory Data Analysis (EDA) using Python.
- SQL analysis using SQLite to examine mission outcomes, booster versions, and launch sites.
- Interactive geographical maps using Folium to visualize launch sites and proximity to nearby infrastructure.
- An interactive dashboard built with Plotly Dash.

## Machine Learning

Developed and optimized a classification model using Scikit-learn to predict Falcon 9 first-stage landing outcomes.

Model optimization was performed using GridSearchCV, and performance was evaluated using cross-validation, test accuracy, and a confusion matrix.

**Key Result:** The optimized model achieved 94.44% test accuracy, correctly classifying 17 out of 18 test samples.

## Repository Structure

The repository contains the following seven project notebooks:

1. `Data_Collection.ipynb`
2. `Web_Scraping.ipynb`
3. `Data_Wrangling.ipynb`
4. `EDA_SQL.ipynb`
5. `EDA_Visualisation.ipynb`
6. `Folium_Maps.ipynb`
7. `Machine_Learning.ipynb`

## Technologies Used

- Python
- Pandas and NumPy
- Requests and BeautifulSoup
- SQLite and SQL
- Matplotlib and Seaborn
- Folium
- Plotly Dash
- Scikit-learn
- Jupyter Notebook

## Project Author

**Abdallah Mohamed Ashour Hassanin**

## Project Repository

[IBM SpaceX Data Science Capstone – GitHub](https://github.com/ashourabdullah111-cmd/IBM-SpaceX-Capstone)
