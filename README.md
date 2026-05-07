# India Tech Market & Startup Ecosystem Analysis

This repository contains the final projects for the Python Data Analysis module. The analysis explores two key aspects of the Indian technology landscape: professional software salaries and the startup funding ecosystem from 2019 to 2021.

## Setup and Reproducibility
Please note that these notebooks were developed and submitted for an academic examination using **Google Colab**. 
* **Data Access**: The code includes cells to mount Google Drive and uses absolute paths specific to that environment.
* **Running the code**: To execute the notebooks elsewhere, you will need to comment out the Google Drive mounting cells and update the `pd.read_csv()` paths to point to the files located in the `/data` folder of this repository

## Project Structure

### Part 1: IT Professional Salaries Analysis
This section focuses on a dataset of over 20,000 software professionals in India to understand the correlation between company ratings, job roles, and compensation.
* **Key Features:**
    * **Automated Currency Conversion:** Integration with `ExchangeRate-API` to convert salaries from INR to USD.
    * **Data Cleaning:** Handling missing values and filtering specific job designations.
    * **Statistical Deep-dive:** Identification of salary outliers and analysis of company ratings vs. compensation.

### Part 2: Startup Funding Analysis (2019-2021)
An investigation into the funding trends of Indian startups over a three-year period.
* **Key Features:**
    * **Data Consolidation:** Utilizing `for` loops and Pandas to merge multiple annual datasets into a single master dataframe.
    * **Advanced Data Transformation:** Cleaning string-based financial data, formatting numeric types, and standardizing city names.
    * **Visualization:** Data distribution and correlation plots using `Seaborn` and `Matplotlib`.

## Tech Stack
* **Language:** Python 3.x
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Requests (for API calls)
* **Environment:** Jupyter Notebook / Google Colab
