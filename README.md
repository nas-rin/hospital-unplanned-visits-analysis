# 🏥 Unplanned Hospital Visits & Readmission Analysis

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on
the **Unplanned Hospital Visits -- Hospital** dataset published by the
Centers for Medicare & Medicaid Services (CMS), USA.

The objective is to explore hospital-level healthcare measures, examine
patterns in unplanned hospital visits and readmissions, understand
variations across hospitals and states, and identify meaningful insights
through data analysis and visualization.

The entire analysis is carried out using Python and its data analysis
libraries in Jupyter Notebook.

## Objectives

-   Understand the structure and characteristics of the CMS healthcare
    dataset.
-   Identify and handle missing values, duplicate records, and data
    inconsistencies.
-   Perform data preprocessing and exploratory data analysis.
-   Examine hospital measures and national comparison categories.
-   Analyze patient counts and returned patient counts.
-   Explore relationships between numerical variables.
-   Create meaningful visualizations to communicate findings.
-   Generate insights and recommendations based on the analysis.

## Dataset Description

The project uses the **Unplanned Hospital Visits -- Hospital** dataset
from the Centers for Medicare & Medicaid Services (CMS).

-   **Domain:** Healthcare
-   **Publisher:** Centers for Medicare & Medicaid Services (CMS)
-   **Geographical Coverage:** United States
-   **Dataset Format:** CSV
-   **Data Level:** Hospital-level information

The dataset contains information related to hospitals, healthcare
measures, national comparisons, patient counts, performance scores,
estimates, footnotes, and reporting periods.

**Original Dataset Source:**\
https://data.cms.gov/provider-data/dataset/632h-zaca

## Tools and Technologies

  Tool / Library     Purpose
  ------------------ ----------------------------------------------------
  Python             Data processing and analysis
  Jupyter Notebook   Writing and executing the analysis
  Pandas             Data loading, cleaning, manipulation, and analysis
  NumPy              Numerical operations
  Matplotlib         Data visualization
  Seaborn            Statistical visualization
  Plotly             Interactive visualizations

## Project Workflow

### Phase 1: Data Loading and Initial Overview

-   Loading the original CMS dataset using Pandas.
-   Examining dataset dimensions and structure.
-   Inspecting column names and data types.
-   Understanding numerical and categorical variables.
-   Examining missing values and duplicate records.

### Phase 2: Data Preprocessing

-   Identifying missing values.
-   Examining duplicate records.
-   Checking data types and inconsistencies.
-   Inspecting unusual values and potential outliers.
-   Preparing the data for further analysis.

### Phase 3: Exploratory Data Analysis

The analysis includes:

-   Univariate analysis.
-   Bivariate analysis.
-   Multivariate analysis.
-   Statistical summaries.
-   Hospital distribution across states.
-   Analysis of different hospital measures.
-   National comparison categories.
-   Patient and returned-patient analysis.
-   State-wise comparisons.
-   Correlation analysis.

### Phase 4: Data Visualization

Different visualizations are used to explore and communicate patterns in
the dataset, including:

-   Bar charts
-   Histograms
-   Box plots
-   Scatter plots
-   Heatmaps
-   Interactive visualizations

### Phase 5: Insights and Recommendations

The project concludes with key findings, interpretations,
recommendations, and possible directions for future analysis.

## Key Findings

The exploratory analysis highlighted several patterns:

1.  The dataset contains 14 different hospital measures, with 4,787
    records for each measure.
2.  Approximately 79.4% of hospital records are classified as "Not
    Available" under national comparison.
3.  Approximately 46.17% of records have missing hospital scores.
4.  Among the three return-day measures, heart failure has the highest
    median number of returned patients (57), followed by pneumonia (43)
    and heart attack (39).
5.  A strong positive relationship exists between the number of patients
    and the number of patients returned, with a correlation coefficient
    of approximately 0.974 using log-transformed values.
6.  Lower and Higher Estimates show a very strong positive correlation
    of approximately 0.985.

These findings are exploratory and describe patterns in the available
hospital-level data. Correlation does not establish causation.

## Project Limitations

-   The analysis is limited to the information available in the selected
    CMS dataset.
-   The dataset contains hospital-level information rather than
    individual patient medical records.
-   Missing or unavailable values may affect certain comparisons.
-   The findings do not establish cause-and-effect relationships.
-   The project does not perform medical diagnosis or predict future
    hospital visits.

## Future Scope

Possible extensions include:

-   Time-based analysis using additional reporting periods.
-   More advanced statistical analysis.
-   Predictive analysis, subject to suitable data availability.
-   Integration of additional healthcare datasets.
-   Development of an interactive dashboard.

## Repository Contents

-   `README.md` -- Project documentation.
-   `SRS.pdf` -- Software Requirements Specification.
-   `original_dataset.csv` -- Original CMS dataset.
-   `Unplanned_Hospital_Visits_Analysis_LAST_FINAL.ipynb` -- Jupyter
    Notebook containing the complete analysis.

## Conclusion

This project demonstrates how Python-based data analytics can be used to
explore hospital-level healthcare data, understand variations in
healthcare measures, identify patterns, and communicate findings through
statistical analysis and visualizations.

The analysis provides an overview of unplanned hospital visits and
readmission-related measures across hospitals in the United States.

------------------------------------------------------------------------

**Dataset Source:** Centers for Medicare & Medicaid Services (CMS)\
**Project Type:** Healthcare Data Analytics\
**Primary Language:** Python
