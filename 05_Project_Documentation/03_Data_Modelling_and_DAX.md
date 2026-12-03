# Data Modelling and DAX

## 1. Introduction

This document explains the organisation of the electoral datasets, the analytical data structure and the calculations supporting the Nigeria 2023 Presidential Election Analytics project.

The project uses Microsoft Power BI to analyse presidential election data across Lagos, Kaduna, Kano, Oyo, Enugu and Rivers States.

The data model supports individual state analysis and comparative analysis across all six states.

## 2. Data Model Structure

The project contains two main categories of datasets:

### 2.1 Individual State Datasets

Six individual CSV datasets are maintained for the selected states:

- Lagos dataset.csv
- Kaduna dataset.csv
- Kano dataset.csv
- Oyo dataset.csv
- Enugu dataset.csv
- Rivers dataset.csv

These datasets support state-level examination of electoral results, voter participation and polling-unit data quality.

### 2.2 Consolidated Six-State Dataset

The consolidated dataset combines electoral records from the six selected states into one dataset.

It supports comparative analysis across states and provides the underlying data for the five consolidated Power BI dashboards.

## 3. Data Fields and Analytical Categories

The dataset contains fields relating to the following categories:

| Category | Examples of fields |
|---|---|
| Geographic identification | State, LGA, Ward |
| Polling-unit identification | PU-Code, PU-Name |
| Voter registration | Registered_Voters |
| Voter accreditation | Accredited_Voters |
| Result availability | Results_Found, Transcription_Count |
| Result-sheet quality | Corrected, Invalid, Unclear and Unsigned indicators |
| Party performance | APC, LP, PDP and NNPP |
| Supporting evidence | Results_File |

These fields support the identification of polling units, examination of voter participation, comparison of party performance and assessment of result-sheet quality.

## 4. Analytical Measures

The dashboards present several key performance indicators and analytical measures.

### 4.1 Registered Voters

Represents the number of registered voters recorded in the selected dataset or filter context.

### 4.2 Accredited Voters

Represents the number of voters recorded as accredited across the selected polling units.

### 4.3 Known Valid Votes

Represents the combined valid votes recorded for the four political parties included in the analysis: APC, LP, PDP and NNPP.

### 4.4 Voter Turnout Rate

Measures voter accreditation relative to registered voters.

### 4.5 Polling Units Analysed

Represents the number of polling-unit records included in the selected analytical view.

### 4.6 High-Risk Polling Units

Highlights polling units identified through the project's electoral data-quality and anomaly assessment.

## 5. DAX and Calculation Logic

DAX (Data Analysis Expressions) is the formula language used in Power BI to create calculations and analytical measures.

The following are the logical calculation definitions relevant to the project's dashboard indicators. They describe the intended analytical relationships and should not be interpreted as a verified inventory of the exact DAX expressions implemented in the Power BI file.

| Measure | Calculation logic |
|---|---|
| Voter Turnout Rate | Accredited Voters / Registered Voters × 100 |
| Known Valid Votes | APC Votes + LP Votes + PDP Votes + NNPP Votes |
| Accreditation Gap | Registered Voters − Accredited Voters |
| Party Vote Share | Party Votes / Known Valid Votes × 100 |

The calculations should be evaluated within the relevant state, LGA, ward and polling-unit filter context.

## 6. Dashboard Filtering and Interactivity

The dashboards provide interactive filtering to support detailed electoral investigation.

The available analytical dimensions include:

- State
- Local Government Area (LGA)
- Winning political party
- Electoral anomaly category
- Zero known votes flag

These filters allow users to examine electoral patterns at different geographic levels and investigate specific data-quality concerns.

## 7. Application of the Data Model

The data organisation and analytical calculations support five consolidated dashboards:

1. National Party Performance.
2. Voter Turnout Analysis.
3. Electoral Data Quality.
4. State-Level Electoral Patterns.
5. Overall Election Analysis.

The same analytical approach supports the individual state dashboards.

## 8. Data Quality Considerations

The project distinguishes between recorded electoral outcomes and indicators requiring further review.

Particular attention is given to:

- Polling units with zero recorded known votes.
- Missing or incomplete result records.
- Unsigned result sheets.
- Corrected, invalid or unclear result sheets.
- Differences between registered and accredited voters.
- Polling units flagged for further investigation.

These indicators support analytical transparency and help users interpret the results with appropriate caution.

## 9. Limitations

The reliability of the calculations depends on the completeness and accuracy of the underlying electoral records.

The consolidated dataset represents the six selected states rather than the entire Nigerian presidential election dataset.

Additionally, indicators of electoral anomalies should be interpreted as data-quality signals and not automatic evidence of electoral misconduct.

## 10. Summary

The project's data structure and analytical calculations provide a foundation for examining electoral performance across six Nigerian states.

Through Power BI, the datasets support interactive comparisons of political party performance, voter participation, polling-unit records and electoral data quality.

The combination of individual state datasets and the consolidated dataset allows the project to present both state-specific and comparative electoral insights.
