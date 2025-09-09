# Insights into Netflix Shows and Movies Dataset

This repository contains an exploratory data analysis of a public Netflix dataset. The analysis, conducted in a Jupyter Notebook, aims to clean the data and derive insights into the content library, including release trends, content types, and specific title information.

## Overview

The `NETFLIX_Analysis.ipynb` notebook walks through the process of data analysis using Python, leveraging the `pandas` library for data manipulation and `seaborn` for visualization.

The key steps in the analysis include:
1.  **Data Loading and Inspection:** Loading the dataset and examining its structure, columns, and data types.
2.  **Data Cleaning:** Identifying and handling duplicate entries and missing values.
3.  **Exploratory Data Analysis:** Answering specific questions about the dataset to uncover patterns and insights.

## Analysis Walkthrough

### 1. Data Cleaning and Preparation

-   **Handling Duplicates:** The analysis begins by checking for and removing any duplicate rows to ensure the integrity of the dataset.
-   **Managing Null Values:** The presence of null values in columns such as `Director`, `Cast`, `Country`, `Release_Date`, and `Rating` is identified. A heatmap is generated to visualize the distribution of these missing values across the dataset.
-   **Date Conversion:** The `Release_Date` column is converted from an object to a datetime format to facilitate time-based analysis. A new `Year` column is created by extracting the year from the release date.

### 2. Key Questions and Insights

The analysis addresses several questions to understand the Netflix content library:

#### **Q1. For "House of Cards", what is the show ID and who is the director of this show?**
The dataset is filtered to find the entry for "House of Cards", revealing its Show ID and listed directors.

#### **Q2. In which year were the highest number of TV shows & Movies released?**
By counting the releases per year, the analysis finds that **2019** was the year with the highest number of new titles added to Netflix, followed closely by 2020. This trend is visualized using a bar chart.

#### **Q3. How many Movies & TV shows are in the dataset?**
The dataset is grouped by the `Category` column. The analysis shows there are **5,377 Movies** and **2,410 TV Shows**. This distribution is visualized with a count plot.

#### **Q4. Show all movies that were released in the year 2000.**
The notebook demonstrates the process of creating a `Year` column to enable filtering content based on its release year, such as finding all movies from the year 2000.

## How to Run the Analysis

To replicate this analysis, you will need:
-   Python 3.x
-   Jupyter Notebook or JupyterLab
-   The required Python libraries: `pandas` and `seaborn`.

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/302nikh/insights-into-netflix-shows-and-movies-dataset.git
    cd insights-into-netflix-shows-and-movies-dataset
    ```

2.  **Install dependencies:**
    ```sh
    pip install pandas seaborn jupyterlab
    ```

3.  **Download the dataset:**
    This analysis uses the "Netflix Movies and TV Shows" dataset. You will need to download `Netflix Dataset.csv` and place it in the project directory.

4.  **Launch Jupyter and open the notebook:**
    ```sh
    jupyter lab NETFLIX_Analysis.ipynb
    ```
    *Note: You may need to update the file path in the notebook to match the location of your `Netflix Dataset.csv` file.*
