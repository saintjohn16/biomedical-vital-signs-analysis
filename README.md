# Biomedical Vital Signs Analysis

## Project Overview

A spreadsheet-based biomedical engineering project analysing 100 synthetic patient records to demonstrate statistical analysis, data quality validation, physiological measurement screening and dashboard visualisation.

## Tools and Techniques

- Google Sheets
- Microsoft Excel (.xlsx) export
- Descriptive statistics
- Conditional formatting
- COUNTIF, COUNTIFS and SUMPRODUCT functions
- Data quality validation
- Dashboard development and data visualisation

## Dataset

The dataset contains 100 synthetic patient records with the following variables:

- Patient ID
- Age
- Sex
- Heart rate
- Systolic blood pressure
- Diastolic blood pressure
- Oxygen saturation (SpO2)
- Body temperature
- Respiratory rate

## Data Quality Assessment

| Quality Check | Result |
|---|---:|
| Total patient records | 100 |
| Unique patient IDs | 100 |
| Duplicate patient IDs | 0 |
| Missing data values | 0 |
| Data completeness | 100% |

## Statistical Analysis

| Measurement | Mean | Minimum | Maximum | Standard Deviation |
|---|---:|---:|---:|---:|
| Heart Rate (BPM) | 84.32 | 55 | 110 | 16.63 |
| Systolic BP (mmHg) | 124.28 | 95 | 154 | 16.38 |
| Diastolic BP (mmHg) | 75.91 | 60 | 95 | 9.93 |
| SpO2 (%) | 96.20 | 92 | 100 | 2.65 |
| Temperature (°C) | 37.20 | 35.80 | 38.50 | 0.77 |
| Respiratory Rate (breaths/min) | 17.18 | 10 | 25 | 4.89 |

## Vital Sign Threshold Analysis

| Screening Condition | Patient Count | Percentage |
|---|---:|---:|
| Low heart rate | 6 | 6% |
| High heart rate | 25 | 25% |
| Low oxygen saturation | 32 | 32% |
| Elevated temperature | 22 | 22% |
| Low respiratory rate | 21 | 21% |
| High respiratory rate | 36 | 36% |

Multiple-condition analysis identified 10 synthetic patient records with both elevated heart rate and low oxygen saturation.

## Dashboard

![Biomedical Vital Signs Dashboard](dashboard.png)

The dashboard presents six key indicators and a visual comparison of vital sign screening results.

## Engineering Skills Demonstrated

- Biomedical data analysis
- Quantitative problem-solving
- Statistical interpretation
- Data quality assessment
- Spreadsheet formula development
- Technical documentation
- Dashboard design

## Project Files

- [Biomedical Vital Signs Analysis Workbook](Biomedical_Vital_Signs_Analysis.xlsx)
- [Dashboard Visualisation](dashboard.png)

## Limitations

The dataset is artificially generated and does not represent real patients. Independently generated measurements may not reflect realistic physiological relationships. Screening thresholds are illustrative and are not intended for clinical diagnosis.

The workbook was developed and tested in Google Sheets and exported to Excel format. Native Microsoft Excel recalculation has not been independently verified.

## Author

Second-year Biomedical Engineering student

University of British Columbia
