# Automated Item Generation Coding Sheet Changelog

Nov 18, 2026 | Author: Aaron Wong, University of Minnesota | Contributor: Melanie Kurimchak, Learning Data Insights | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en)

The GenAI Evidence Hub is a structured literature review of evaluation methods and results from research using Generative AI in automated scoring, item generation, and formative feedback. The Hub includes a paper repository ([aievidencehub.org/lib](https://aievidencehub.org/lib)), research analysis (https://doi.org/10.5281/zenodo.25529719), and underlying coded dataset ([doi.org/10.5281/zenodo.25529319](https://doi.org/10.5281/zenodo.25529319)) and research materials ([doi.org/10.5281/zenodo.24168291](https://doi.org/10.5281/zenodo.24168291)). Feedback is welcome at [learningdatainsights.com/contact-us](https://www.learningdatainsights.com/contact-us).

This document records changes made to the automated item generation coding sheet during technical deep dive calls with the coding team from approximately March 31, 2026, through November 18, 2026.

## v1.0.1

### Changed

- Updated the GenAI definition to “Did the study use and evaluate a generative AI model?”
- Updated metric minimum and maximum definitions to refer to the worst and best values.
- Replaced Zero-shot Model with Base Model in the Baseline List examples.
- Metric Source converted to a multiselection field.
- Metric Analysis Type and Metric Category converted to multiselection fields for Metrics 2–10 to match Metric 1.
- Bias/Fairness Addressed data type updated to Selection to match its dropdown.
- Renamed the mislabeled Metric 1 notes column to Metric1 Additional Evaluation Notes.
- Corrected the Metric Min Baseline Significant dropdowns to use the Metric Comparison Significant list.
- Extended default N/A values to all rows of the coding sheet.
- Removed trailing spaces from the Other options in the Metric Category and Metric Assessment Tool lists.

## v1.0.0

### Added

- Questions (Categorical) option to the Metric Assessment Tool list.
- Pre-print at Time of Coding option to the Publication Type list.
- Kappa (Quadratic Weighted) option to the Metric Type list.

### Changed

- Renamed options in the Metric Truth list.
- Renamed Metric Evaluation Results columns to Metric Additional Evaluation Results.
- Renamed Metric Source columns to Metric Model.

### Removed

- Blog Post option from the Publication Type list.
- Human-Machine Distinction, ICC, Standardized Mean Difference, AUROC, Kappa (Randolph’s), Kappa (Fleiss’), Kappa (Matthews), Scott’s Pi, and Maximum Absolute Error options from the Metric Type list.
- Interview option from the Metric Assessment Tool list.
- Multimodal Inferences option from the Domain list.

## v0.0.8

### Added

- Medical and Reading options to the Education Topic list.

### Changed

- Renamed Bias/Fairness Conclusion to Bias/Fairness Addressed.
- Education Content converted to a multiselection field.

## v0.0.7

### Added

- Unknown option to the Prompting Technique list.
- Cronbach's Alpha option to the Metric Type list.

### Changed

- Renamed Fairness Acknowledged to Bias/Fairness Acknowledged.
- Renamed Bias/Fairness Evaluated to Bias/Fairness Type.
- Renamed Fairness Evaluation Method to Bias/Fairness Evaluation Method.
- Renamed Fairness Conclusion to Bias/Fairness Conclusion.
- Removed Not Evaluated option from the Bias/Fairness Acknowledged list.

## v0.0.6

### Added

- Education Topic column.

## v0.0.5

### Changed

- Renamed Text Comparisons to Comparisons in the Metric Analysis Type list.
- Combined Validity, Usability, and Quality into a single option in the Metric Category list.
- Renamed Item Quality Rating to Item Rating in the Metric Type list.

## v0.0.4

### Added

- Proportion of Total to the Metric Type list.

### Changed

- Analysis Type converted to a multiselection field.
- Analysis Category converted to a multiselection field.
- Combined Validity and Usability in the Analysis Category list.
- Renamed Human Review to Evaluative Review.
- Renamed Evaluative Decision to Evaluative Results.
- Reorganized the Metric Type list to prioritize more commonly used metrics.
- Updated Education Content list — removed Lesson Plans as it is not an assessment type.

### Removed

- Training Source and Testing Source columns.

## v0.0.3

### Added

- Analysis Category column to the metrics section.
- Metric Category column.
- Metric Assessment Tool column.
- Metric Evaluation Decision column.
- Additional options to Training Source, Testing Source, and Education Content lists.

### Changed

- Combined qualitative and quantitative sections.

## v0.0.2

### Added

- Qualitative section with three new columns.
- Additional options to the Metric Truth list.
- Additional options to the Metric Type list.

## v0.0.1

### Changed

- Added additional metrics to the Metric Type list.
- Updated options in the Education Content list.
