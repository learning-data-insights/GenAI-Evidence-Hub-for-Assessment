# Automated Scoring Coding Sheet Changelog

Nov 18, 2026 | Author: Aaron Wong, University of Minnesota | Contributor: Melanie Kurimchak, Learning Data Insights |
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en)

The GenAI Evidence Hub is a structured literature review of evaluation methods and results from research using Generative AI in automated scoring, item generation, and formative feedback. The Hub includes a paper repository ([aievidencehub.org/lib](https://aievidencehub.org/lib)), research analysis (https://doi.org/10.5281/zenodo.25529719), and underlying coded dataset ([doi.org/10.5281/zenodo.25529319](https://doi.org/10.5281/zenodo.25529319)) and research materials ([doi.org/10.5281/zenodo.24168291](https://doi.org/10.5281/zenodo.24168291)). Feedback is welcome at [learningdatainsights.com/contact-us](https://www.learningdatainsights.com/contact-us).

This document records changes made to the automated scoring coding sheet during technical deep dive calls with the coding team from approximately September 26, 2025, through November 18, 2026.

## v1.6.1

### Changed

- Updated the GenAI definition to “Did the study use and evaluate a generative AI model?”
- Updated metric minimum and maximum definitions to refer to the worst and best values.
- Replaced Zero-shot Model with Base Model in the Baseline List examples.
- Renamed Baseline Min Value Difference columns for Metrics 2–10 to Min Baseline Difference to match Metric 1.
- Renamed Total Models Tested and Tested Model List in the Feature Descriptions tab to match the coding sheet.
- Corrected the Bias/Fairness Type dropdown range so Algorithmic Bias can be selected.

### Removed

- N/A option from the Bias/Fairness Acknowledged list.

## v1.6.0

### Changed

- Renamed Metric Source columns to Metric Model.

### Removed

- Blog Post option from the Publication Type list.
- Multimodal Inferences option from the Domain list.
- Personalized Instruction and Learning Materials options from the Education Content list.
- Teacher/Tutor Feedback option from the Training Source and Testing Source lists.
- Kappa (Fleiss’), Scott’s Pi, and Maximum Absolute Error options from the Metric Type list.

## v1.5.0

### Changed

- Combined Fairness Evaluated and Bias Evaluated columns into a single Bias/Fairness Evaluated column.

## v1.4.0

### Added

- Standardized assessments to the education content list.

### Changed

- Renamed SEL skills to SEL or Durable skills in the education content list for clarity.
- Education segment field converted to a multiselection field.
- Updated automated scoring description to include AI detection.
- Renamed Tested model list to Tested Model and Techniques List for clarity.
- Renamed Total models tested to Total number of models tested for clarity.

### Removed

- Type of research column.
- Analysis date column.

## v1.3.0

### Added

- Renamed bias to bias evaluated and fairness evaluation to fairness evaluation method for clarity.
- N/A option to the prompting techniques field.
- Unknown option to the metric truth field.
- Language learning or assessment to the education segment list.
- Formative assessment to the education content list.
- Standardized mean difference to the metric list.

## v1.2.0

### Added

- Metric list column to track reported metrics.
- Removed N/A option from required field dropdowns to enforce value selection.

## v1.1.0

### Added

- Other options to AI innovation, metric truth, and bias columns where not all possible options are listed.
- N/A option to all dropdown fields.

### Changed

- Converted GenAI, domain, quality assurance, fairness acknowledged, fairness evaluated, and fairness conclusion from checkboxes to dropdowns to prevent blank values.
- Renamed specific prompt to specific prompt reported to reflect reporting constraints.

## v1.0.0

### Changed

- Updated options for metric truth columns to reduce confusion.
- Renamed comparison group columns to baseline for consistent terminology.

## v0.10

### Added

- Total baseline and baseline list columns to track the number and types of baselines used.
- Root mean square error and another option to the metric list.

### Changed

- Modified comparison group minimum and maximum source to a free text field to support specific baseline reporting when multiple baselines apply.
- Made fairness acknowledged and fairness evaluated tested mandatory fields.

### Removed

- GenAI category column due to coding ambiguity. This will be reintroduced in the systematic review phase.

## v0.91

### Changed

- Hide metric columns three through ten to reduce visual complexity.
- Moved the research question column to the beginning of the research design section.
- Reordered applied insights to appear before fairness and research design sections.
- Split reviewer notes and resources into separate columns for notes and for resources and reviewer information.

## v0.9

### Added

- Expanded educational content options for greater specificity, including writing short answer or essay, writing scientific explanations, writing mathematical explanations, and math problems.

### Changed

- Updated Tested LLM Model and Version Used and Tested Model List column names to reflect tested and reported models only.
- Updated autocalculation logic so values display only when required fields are populated.

## v0.8

### Added

- Model list column to record all tested models.
- Comparison difference column in the metrics section to show performance differences between tested models and baseline groups.

### Changed

- Renamed total models column to total models tested for clarity.

### Removed

- Total techniques column as it was redundant with the multi selection prompting techniques field.

## v0.7

### Added

- Study design comments and research question design comments columns.

### Changed

- Updated all dropdown fields to populate from controlled field lists, enabling future expansion.
- Moved total models, tested LLM model and version, total techniques, and prompting techniques from study design to research question design to reflect variation across research questions.

## v0.6

### Changed

- Restructured the evaluation methods section to support up to ten metrics via dropdown selection.
- Reduced the total number of metric columns while maintaining a fixed sheet length.

## v0.5

### Added

- Minimum and maximum comparison columns to support studies with multiple baseline comparisons.
- Test materials as an option under educational content.

## v0.4

### Added

- Total models column to capture how many models were used.
- Total techniques column to capture how many techniques were applied.
- F1 metric column to support alternative F1 calculation methods.
- Applied insights column to capture practitioner relevant findings.
- AI innovation column to document impacts on educational practice.
- Truth source columns for accuracy measures.
- Model attribution columns for minimum and maximum values when multiple models are reported.

### Changed

- Renamed Model ID to Research Question ID to support multiple models per row.
- Split study design into overall study design and research question specific design sections.

### Removed

- LLM category from coding. This is captured in the systematic review instead.

## v0.3

### Added

- Research question column to reflect that different research questions may require different models.
- Minimum and maximum score columns to provide more granular performance reporting.

## v0.2

### Changed

- Modified the original coding sheet structure, including additions, renames, redefinitions, and removals.
