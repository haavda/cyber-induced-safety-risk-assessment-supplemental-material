# Supplementary Material: Cyber-Induced Safety Risk Assessment

[![DOI](https://zenodo.org/badge/DOI/YOUR-DOI.svg)](https://doi.org/10.5281/zenodo.25634423)  

## 1. Overview

This repository contains the supplementary material accompanying a systematic literature review (SLR) investigating risk assessment methods and complementary techniques for analysing cyber-induced safety risks in Safety Instrumented Systems (SIS) and related industrial control environments.

The supplementary material documents the study selection, data extraction, analytical classification, and evidence synthesis processes. It provides a traceable basis for examining the findings presented in the associated manuscript and supports research transparency and reproducibility.

## 2. Repository Structure

The supplementary dataset is provided as a Microsoft Excel workbook.

- `data/`
  - `SLR_Cyber_Induced_Safety_Risk_Assessment.xlsx`
- `README.md`

The workbook is available [here](data/SLR_Cyber_Induced_Safety_Risk_Assessment.xlsx).

## 3. Dataset Overview

The workbook contains:

- 108 included primary studies.
- 16 data extraction fields per primary study.
- 1,728 data extraction entries.
- 540 analytical coding decisions.
- Study screening decisions and exclusion justifications.
- Bibliographic metadata for the included studies.
- Classification definitions and coding rules.
- Study-level and aggregated results.

## 4. Workbook Structure

The Excel workbook consists of eight interconnected worksheets.

| Worksheet | Description |
| --- | --- |
| `Filtering` | Documents the literature screening process, including title-only, title-and-abstract, and full-text screening decisions, exclusion justifications, and bibliographic metadata. |
| `Corpus` | Contains the 108 included primary studies and their associated bibliographic information, study identifiers, search sources, and screening references. |
| `Raw_Extraction` | Contains the structured data extracted for each primary study across the 16 predefined extraction fields (D01–D16). |
| `Study_Analysis` | Presents study-level analytical classifications and structured findings derived from the extracted data. |
| `Section4_Summary` | Provides aggregated results, category distributions, supporting study identifiers, and counting rules associated with the results section of the manuscript. |
| `Coding_Evidence` | Documents the evidence, decision rules, and study-specific qualifications supporting the analytical classifications. |
| `Codebook` | Defines the analytical categories, extraction fields, classification criteria, missing-data conventions, and counting rules. |
| `Category_Membership` | Records study-level membership in the analytical categories used to calculate the aggregated results. |

## 5. Data Extraction Framework

Each included primary study is represented by 16 predefined data extraction fields.

| ID | Data extraction field |
| --- | --- |
| D01 | Application and SIS relevance |
| D02 | Method and contribution |
| D03 | Assessment coverage and analysis mode |
| D04 | Main inputs and provenance |
| D05 | Assessment procedure |
| D06 | Cyber-safety connection |
| D07 | Likelihood, consequence, and risk treatment |
| D08 | Material assumptions and uncertainty |
| D09 | Outputs and supported decisions |
| D10 | Evaluation design |
| D11 | Main evaluation findings |
| D12 | Standards, frameworks, and guidance |
| D13 | Author-reported limitations and challenges |
| D14 | Author-reported research needs |
| D15 | Reviewer interpretation for synthesis |
| D16 | Researcher follow-up |

Fields D01–D14 capture information extracted from the included studies. D15 contains reviewer interpretations used to support the synthesis. D16 contains researcher follow-up information and is excluded from the evidence synthesis.

## 6. Analytical Classification

The study-level analysis distinguishes between the following analytical dimensions:

- SIS applicability.
- Primary analytical contribution.
- Evaluation setting.
- Evaluation purpose.
- Assessment coverage and analysis mode.
- Named risk assessment methods and complementary techniques.

The classification definitions and decision rules are documented in the `Codebook` worksheet. The supporting evidence and study-specific qualifications are recorded in the `Coding_Evidence` worksheet.

SIS applicability and primary analytical contribution are represented using mutually exclusive categories. Evaluation setting and evaluation purpose permit multiple classifications per study. Consequently, percentages for these dimensions may sum to more than 100%.

## 7. Study Identification and Traceability

Each included primary study is assigned a unique study identifier (`Study_ID`), ranging from `PS01` to `PS108`.

These identifiers provide a consistent reference across the workbook and allow individual studies to be traced between:

- Bibliographic metadata.
- Screening decisions.
- Extracted findings.
- Analytical classifications.
- Supporting coding evidence.
- Aggregated results.

The `Corpus` worksheet connects each primary study identifier to its bibliographic information and original screening identifier.

## 8. Data Interpretation

The following conventions apply when interpreting the dataset:

- `NR`: Not reported or not recoverable from the source.
- `NA`: Not applicable.
- `Unclear`: The available evidence does not support an unambiguous interpretation.

Missing or unreported information should not be interpreted as evidence that a particular activity, method, or evaluation was absent.

The analytical classifications represent reviewer assessments based on the extracted study information. They should be interpreted alongside the corresponding extraction entries, coding rules, and study-specific qualifications.

Study counts represent included study records and do not necessarily represent independent datasets, methods, or industrial case systems.

## 9. Reproducibility and Intended Use

The supplementary material is intended to support:

- Examination of study selection and exclusion decisions.
- Traceability of findings to individual primary studies.
- Examination of analytical classifications and coding decisions.
- Reproduction of reported descriptive statistics and category distributions.
- Comparison of cyber-safety risk assessment methods and complementary techniques.
- Identification of methodological limitations and research gaps.
- Future research on integrated cybersecurity and functional safety risk assessment.

The dataset should be interpreted in conjunction with the methodology, results, and limitations described in the associated manuscript.

## 10. Associated Publication

Publication details and the DOI of the associated manuscript will be added when available.

## 11. Citation

If you use this supplementary material in your research,
please cite the associated publication and reference this
repository.

A permanent citation will be provided when the supplementary
dataset is formally archived.
