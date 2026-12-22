# Formative Feedback Coding Sheet Changelog

Nov 18, 2026 | Author: Aaron Wong, University of Minnesota | Contributor: Melanie Kurimchak, Learning Data Insights | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en)

The GenAI Evidence Hub is a structured literature review of evaluation methods and results from research using Generative AI in automated scoring, item generation, and formative feedback. The Hub includes a paper repository ([aievidencehub.org/lib](https://aievidencehub.org/lib)), research analysis (https://doi.org/10.5281/zenodo.25529719), and underlying coded dataset ([doi.org/10.5281/zenodo.25529319](https://doi.org/10.5281/zenodo.25529319)) and research materials ([doi.org/10.5281/zenodo.24168291](https://doi.org/10.5281/zenodo.24168291)). Feedback is welcome at [learningdatainsights.com/contact-us](https://www.learningdatainsights.com/contact-us).

This document records changes made to the formative feedback coding sheet during technical deep dive calls with the coding team from approximately July 24, 2026, through November 18, 2026.

## v1.0.1

### Added

- Other option to the Metric Analysis Type list.

### Changed

- Updated the GenAI definition to “Did the study use and evaluate a generative AI model?”
- Updated metric minimum and maximum definitions to refer to the worst and best values.
- Replaced Zero-shot Model with Base Model in the Baseline List examples.
- Metric Source converted to a multiselection field.
- Metric Analysis Type and Metric Category converted to multiselection fields for Metrics 2–10 to match Metric 1.
- Renamed Metric Evaluation Results columns to Metric Additional Evaluation Results to complete the v1.0.0 change.
- Bias/Fairness Addressed data type updated to Selection to match its dropdown.
- Corrected the Metric Type and Metric Analysis Type header labels in the Field Lists tab.
- Corrected the Metric Min Baseline Significant dropdowns to use the Metric Comparison Significant list.
- Updated Education Topic and Metric Category definitions to refer to feedback instead of items.
- Added data types for Reviewer and Review Date in the Feature Descriptions tab.
- Extended default N/A values to all rows of the coding sheet.
- Removed trailing spaces from the Other options in the Metric Analysis Type, Metric Category, and Metric Assessment Tool lists.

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
- Human-Machine Distinction, ICC, F0.5, AUROC, Kappa (Randolph’s), Kappa (Fleiss’), Kappa (Matthews), Scott’s Pi, Mean Absolute Error, Maximum Absolute Error, and Non-parametric Test options from the Metric Type list.
- Interview option from the Metric Assessment Tool list.
- Multimodal Inferences option from the Domain list.
- Teacher/Tutor Responses option from the Training Source list.
- Lesson Plan option from the Testing Source list.

## v0.0.4

### Changed

- Renamed Synthetic Tutoring Transcripts to Synthetic Feedback in the Training Source and Testing Source lists.

## v0.0.3

### Added

- Synthetic Dialogue option to the Testing Source list.
- Medical option to the Education Topic list.

### Changed

- Renamed Unknown to Unspecified in the Feedback Type list.

## v0.0.2

### Added

- Unknown option to the Feedback Content list.

### Changed

- Renamed Education Content column to Feedback Content.
- Renamed AI-Generated Tutoring Transcripts to Synthetic Tutoring Transcripts in the Training Source list.
- Updated options in the Testing Source list.
- Updated options in the Metric Assessment Tool list.

## v0.0.1

### Added

- Usage column, with a follow-up column to record numbers when Usage is Yes.
- Training Source and Testing Source columns, reintroduced with updated options.
- New options to the Education Content, Metric Analysis Type, Metric Type, and Metric Truth lists.

### Changed

- Adapted from the Automated Item Generation coding sheet.
- Education Content, Metric Truth, Training Source, and Testing Source converted to multiselection fields.
