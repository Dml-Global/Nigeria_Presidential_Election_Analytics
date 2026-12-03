
# Data Preparation and Methodology

## 1. Introduction

This document explains the datasets, data organisation process and analytical methodology used in the Nigeria Presidential Election Analytics project.

The project uses polling-unit-level data relating to Nigeria's 2023 Presidential Election across six states: Lagos, Kaduna, Kano, Oyo, Enugu and Rivers.

The datasets were organised into individual state files and a consolidated six-state dataset to support both state-specific and comparative analysis using Microsoft Power BI.

## 2. Dataset Structure

The project contains two principal categories of datasets.

### 2.1 Individual State Datasets

Six individual CSV datasets were maintained for the selected states:

| No. | Dataset |
|---|---|
| 1 | Lagos dataset.csv |
| 2 | Kaduna dataset.csv |
| 3 | Kano dataset.csv |
| 4 | Oyo dataset.csv |
| 5 | Enugu dataset.csv |
| 6 | Rivers dataset.csv |

Each dataset contains polling-unit-level electoral records associated with its respective state.

### 2.2 Consolidated Six-State Dataset

A consolidated dataset was created by combining the six individual state datasets.

The consolidated file is stored in:

`03_Datasets/02_Consolidated_Dataset/`

**Filename:** `consolidated six-state election dataset.csv`

The purpose of this dataset is to facilitate comparative analysis across the six selected states using a common data structure.

## 3. Dataset Variables and Fields

The consolidated CSV file contains several fields used to organise electoral information and support the dashboard analysis.

The principal fields include:

| Variable | Description |
|---|---|
| State | Identifies the state associated with a polling-unit record |
| LGA | Local Government Area |
| Ward | Electoral ward |
| PU-Code | Unique polling-unit code recorded in the dataset |
| PU-Name | Name or description of the polling unit |
| Accredited_Voters | Recorded number of accredited voters |
| Registered_Voters | Recorded number of registered voters |
| Results_Found | Indicates whether a result record was found |
| Transcription_Count | Recorded transcription count |
| Result sheet indicators | Fields relating to stamped, corrected, invalid, unclear and unsigned result sheets |
| APC | Recorded votes for the All Progressives Congress |
| LP | Recorded votes for the Labour Party |
| PDP | Recorded votes for the People's Democratic Party |
| NNPP | Recorded votes for the New Nigeria Peoples Party |
| Results_File | Reference or link to the associated result file |

These variables provide the foundation for examining electoral performance, voter participation and polling-unit result-quality indicators.

## 4. Data Organisation and Preparation

The preparation process involved organising the electoral information into structured datasets suitable for analysis and visualisation.

The principal preparation activities included the following.

### 4.1 State-Level Organisation

The electoral records were organised into six separate state datasets. This arrangement supports individual state investigations and makes it easier to examine differences between geographical areas.

### 4.2 Consolidation of Datasets

The six individual state datasets were brought together into a consolidated dataset to support comparative analysis.

The consolidated structure enables the examination of electoral patterns across the selected states within a common analytical framework.

### 4.3 Review of Polling-Unit Records

Polling-unit records were examined using the available electoral fields.

Particular attention was given to registered voters, accredited voters, recorded party votes and result-sheet indicators.

This provided the basis for investigating variations in polling-unit participation and result reporting.

### 4.4 Data-Quality Assessment

The project incorporates several indicators to identify polling-unit records requiring further examination.

These include:

- Polling units with zero known votes.
- Records with unsigned result sheets.
- Corrected result sheets.
- Invalid result sheets.
- Unclear result sheets.
- Records with votes exceeding accredited voters.
- Polling units with missing or incomplete result information.

These indicators support analytical identification of potential data-quality concerns. Their presence does not independently establish electoral malpractice.

## 5. Analytical Methodology

The project adopts a descriptive and comparative data analytics approach.

Rather than relying on a single measure of electoral performance, the analysis considers several dimensions of the available polling-unit records.

### 5.1 Political Party Performance

Recorded votes for APC, LP, PDP and NNPP are examined to understand party performance and distribution across the selected states.

The analysis considers both individual state outcomes and the comparative distribution of party votes.

### 5.2 Voter Participation Analysis

Voter participation is examined using registered voters, accredited voters and known valid votes.

Turnout indicators are used to explore differences in participation across the selected states and their polling units.

### 5.3 Polling-Unit Result Analysis

The polling-unit records provide the underlying level of analysis.

This allows electoral patterns and result-quality indicators to be examined beyond aggregated state-level figures.

### 5.4 Anomaly and Result-Quality Analysis

The available result-sheet indicators and voter-related fields are used to identify records requiring additional scrutiny.

The purpose is to provide a structured view of data-quality concerns and highlight areas where the available records may require further verification.

### 5.5 Comparative Six-State Analysis

The consolidated dataset supports comparisons between Lagos, Kaduna, Kano, Oyo, Enugu and Rivers.

This allows differences in party performance, voter participation and recorded result-quality indicators to be explored within one analytical environment.

## 6. Preparation for Power BI

Microsoft Power BI was used as the principal business intelligence and visualisation platform.

The organised datasets provided the information required to develop interactive dashboard views.

The dashboard development process involved presenting electoral information through:

- Summary performance indicators.
- Party vote distribution charts.
- Party vote-share visualisations.
- Voter participation indicators.
- Polling-unit result-quality charts.
- State and Local Government Area comparisons.
- Interactive filtering features.

The dashboards were structured to support both individual state analysis and consolidated six-state comparisons.

## 7. Data Presentation and Interpretation

The analytical outputs were presented through five dashboard views for each individual state and five consolidated dashboard views.

The visualisations were designed to make electoral patterns easier to explore and interpret.

However, the interpretation of the results remains dependent on the completeness, consistency and reliability of the underlying polling-unit records.

Where records are missing, incomplete or inconsistent, the resulting indicators should be interpreted with appropriate caution.

## 8. Methodological Limitations

Several limitations should be considered when interpreting the findings.

**Dataset coverage:** The analysis is restricted to the six selected states and does not represent a complete national analysis of all Nigerian states.

**Record completeness:** Missing or incomplete polling-unit records may affect some calculations and comparisons.

**Data quality:** Errors or inconsistencies in the available source records may influence the analytical outputs.

**Interpretation of anomalies:** Data-quality flags identify records requiring attention but do not independently prove electoral fraud or deliberate manipulation.

**Comparability:** Differences in the completeness of records between states may affect direct comparisons.

## 9. Methodological Summary

The project follows a structured analytical process:

1. Organisation of six individual state datasets.
2. Consolidation of the state datasets.
3. Review of polling-unit electoral records.
4. Examination of voter participation and party performance variables.
5. Identification of potential data-quality concerns.
6. Preparation of the datasets for Power BI analysis.
7. Development of individual and consolidated dashboards.
8. Interpretation of electoral patterns and comparative findings.

This approach provides a consistent framework for exploring the 2023 Presidential Election data across the six selected states.

---

*This documentation describes the analytical approach used in the Nigeria Presidential Election Analytics project. Findings should be interpreted within the scope and limitations of the available datasets.*
