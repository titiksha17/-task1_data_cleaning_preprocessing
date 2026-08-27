# Task 1 - Data Cleaning and Preprocessing

- Internship: Data Analyst Internship (Elevate Labs)
- Dataset used: Customer Personality Analysis (from Kaggle)
- Tools: Python, Pandas, Google Colab

## What's in this repo
- marketing_campaign.csv - the original raw dataset
- task1_data_cleaning_preprocessing.ipynb - my cleaning code
- cleaned_marketing_campaign.csv - the cleaned dataset
- README.md - this file

## What I did

I started by loading the dataset and checking it for common issues - missing values, duplicates, inconsistent text, wrong data types, and outliers.

1. Cleaned up the column names - made everything lowercase and removed extra spaces so they're easier to work with.

2. Found 24 missing values in the income column. Filled them in using the median income instead of the mean, since there was a big outlier that would have skewed the average.

3. Checked for duplicate rows - didn't find any in this dataset.

4. The marital_status column had some junk values like "Absurd" and "YOLO" that clearly weren't real answers, so I removed those rows. I also merged "Alone" into "Single" since they mean the same thing.

5. The dt_customer column was stored as plain text instead of an actual date, so I converted it to a proper datetime format.

6. Found a couple of outliers - one customer's birth year was 1893 (which would make them over 130 years old), and one income value was 666,666 which was way higher than everyone else. Removed those rows.

7. Double checked that all the numeric columns had the right data type after cleaning.

Started with 2,240 rows and ended with 2,232 after removing the outliers and junk entries. No missing values left in the final dataset.
