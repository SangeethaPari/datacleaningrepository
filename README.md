# Task 1: Data Cleaning and Preprocessing

## Objective
To clean and prepare the Netflix Movies and TV Shows dataset by handling missing values, removing duplicate records, standardizing text formats, converting date formats, renaming column headers, and checking data types.

## Dataset
Netflix Movies and TV Shows Dataset

## Tools Used
- Python
- Pandas
- Google Colab
- GitHub

## Data Cleaning Steps Performed
1. Loaded the dataset using Pandas.
2. Identified missing values using `isnull().sum()`.
3. Filled missing values in `director`, `cast`, `country`, `rating`, `duration`, and `date_added`.
4. Checked and removed duplicate rows using `drop_duplicates()`.
5. Standardized text values by removing extra spaces and ensuring consistent formatting.
6. Converted the `date_added` column to a proper date format (`dd-mm-yyyy`).
7. Renamed column headers to lowercase and replaced spaces with underscores.
8. Verified and corrected data types where necessary.
9. Saved the cleaned dataset as `cleaned_netflix_titles.csv`.

## Deliverables
- `netflix_titles.csv` – Original dataset
- `cleaned_netflix_titles.csv` – Cleaned dataset
- `Task1_Data_Cleaning.ipynb` – Google Colab notebook
- `README.md` – Project documentation

## Outcome
Successfully cleaned and preprocessed the dataset, making it ready for further analysis and visualization.
