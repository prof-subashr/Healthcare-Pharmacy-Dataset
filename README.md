# Healthcare-Pharmacy-Dataset
# Healthcare Data Governance and Cleaning

## Project Overview

This project focuses on healthcare data governance, privacy-aware data classification, data quality assessment, and data cleaning using Python and Pandas.

The work uses a synthetic, de-identified healthcare patient dataset supplied for an internship task. The objective is to assess the dataset's structure and quality, document its fields, apply safe cleaning procedures, and produce a reproducible validation process.

## Objectives

- Explore and understand the healthcare dataset.
- Create a data dictionary with field descriptions and privacy classifications.
- Identify missing values, duplicate patient IDs, invalid formats, and unexpected values.
- Apply safe and reproducible data cleaning rules.
- Generate a quality report, exception log, and cleaning summary.
- Preserve the original dataset and avoid inventing missing clinical information.

## Tools and Technologies

- Python
- Pandas
- Google Colab
- GitHub

## Dataset Description

The supplied dataset contains 10 patient records and 10 columns.

The fields include:

- PatientID
- Age
- Gender
- Diagnosis
- PrimaryMedication
- DosageMg
- TreatmentDurationDays
- Readmitted
- BloodPressure
- CholesterolLevel

The dataset is described in the internship guide as synthetic and de-identified training data.

## Privacy and Data Governance

A data dictionary was created to document each field's data type, description, example, privacy classification, and reason for classification.

The dataset does not contain direct identifiers such as patient names, phone numbers, email addresses, residential addresses, or exact dates of birth.

PatientID is treated as a pseudonymous identifier. Removing direct identifiers does not automatically guarantee complete anonymity, because combinations of demographic and health information may still be sensitive.

Health-related fields were classified as sensitive health information, while demographic and healthcare-history fields were classified according to their purpose.

## Data Quality Assessment

The dataset was assessed using the following checks:

1. Missing-value detection.
2. Duplicate PatientID detection.
3. Data type inspection.
4. Numeric value checks.
5. Blood pressure format validation.
6. Gender category validation.
7. Readmission category validation.

The numeric limits and category lists used in this project are structural validation rules for this sample. They are not medical diagnostic thresholds or universal healthcare standards.

## Data Cleaning Methodology

The original dataset was preserved, and a separate working copy was created.

The cleaning process included:

- Removing leading and trailing whitespace from text fields.
- Standardizing recognized case variations in Gender and Readmitted.
- Applying a reusable Python validation function.
- Recording detected issues in an exception log.
- Preserving original values when an issue required investigation rather than automatically changing them.

No clinical values were invented or filled in.

## Results

The supplied sample was found to contain:

| Metric | Result |
|---|---:|
| Original records | 10 |
| Cleaned records | 10 |
| Columns | 10 |
| Missing values | 0 |
| Duplicate patient IDs | 0 |
| Validation exceptions | 0 |
| Records removed | 0 |

Since the supplied data already passed the checks, no record removal or clinical-value correction was necessary.

## Project Files

| File | Description |
|---|---|
| `Healthcare_Data_Governance.ipynb` | Complete Google Colab/Python notebook |
| `healthcare_patients_sample.csv` | Original supplied dataset |
| `data_dictionary.csv` | Field descriptions and privacy classifications |
| `quality_report.csv` | Initial data quality assessment |
| `quality_exception_log.csv` | Logged validation exceptions |
| `cleaned_healthcare_data.csv` | Cleaned dataset |
| `cleaning_summary.csv` | Summary of cleaning results |
| `README.md` | Project documentation |

## How to Reproduce the Work

1. Download or clone this repository.
2. Open `Healthcare_Data_Governance.ipynb` in Google Colab.
3. Upload `healthcare_patients_sample.csv` when prompted, or place it in the notebook's working directory.
4. Run the notebook cells in order.
5. Review the generated data dictionary, quality reports, cleaned dataset, exception log, and cleaning summary.

## Limitations

- The dataset is a small synthetic sample and does not represent a real patient population.
- No clinical reference ranges or formal medical coding vocabulary were supplied.
- Validation rules are intended for this internship exercise and should not be treated as universal healthcare standards.
- The project demonstrates data quality and privacy documentation practices; it is not a clinical decision-support system.

## Conclusion

This project demonstrates a basic healthcare data governance and cleaning workflow using Python and Pandas. It combines privacy-aware field classification, structured data quality checks, reproducible validation, exception logging, and documentation while preserving the original data.

**Project Track:** Healthcare / Pharmacy Data Analytics  
**Task:** Healthcare Data Governance and Cleaning
