# Data

This folder holds the coded data from the GenAI Evidence Hub for Assessment, a structured literature review of how researchers evaluate generative AI in educational assessment. It covers 252 papers in three domains: automated scoring (AS), automated item generation (AIG), and formative feedback (FF).

## Datasets
Each domain has two CSV files containing the same coding in different layouts.

| Domain | Papers | Research questions | Analysis version | Database version | Data dictionary |
|---|---|---|---|---|---|
| Automated scoring (AS) | 109 | 175 | [CSV](Final%20coding%20%28AS%29%20-%20Analysis%20version.csv) (323 rows) | [CSV](Final%20coding%20%28AS%29%20-%20Database%20version.csv) | [Fields](AS%20ReadMe%20%28Analysis%20version%29.md) |
| Automated item generation (AIG) | 93 | 115 | [CSV](Final%20coding%20%28AIG%29%20-%20Analysis%20version.csv) (360 rows) | [CSV](Final%20coding%20%28AIG%29%20-%20Database%20version.csv) | [Fields](AIG%20ReadMe%20%28Analysis%20version%29.md) |
| Formative feedback (FF) | 52 | 58 | [CSV](Final%20coding%20%28FF%29%20-%20Analysis%20version.csv) (186 rows) | [CSV](Final%20coding%20%28FF%29%20-%20Database%20version.csv) | [Fields](FF%20ReadMe%20%28Analysis%20version%29.md) |

Two papers are coded in two domains each, so the domain counts add up to 254 rather than 252.

### Which version should I use?

| | Analysis version | Database version |
|---|---|---|
| **Best for** | Statistical analysis | Browsing and lookup |
| **One row per** | Research question and metric | Research question, with up to ten metrics in side-by-side columns |
| **Values** | Mostly numeric codes | Readable labels |
| **Paper details** | URL and publication year | Also includes title, authors, and abstract |

## Before you analyze

- **Rows are not papers.** A paper can have several research questions, and a question can have several metrics. To count papers, count unique values of `PaperID` (Analysis) or `Paper ID` (Database).
- **Joining the two versions.** Match `ResearchQuestionID` (Analysis) to `Research Question ID` (Database). Read both as text. One Database row can match several Analysis rows.
- **Combining domains.** Paper 279 is in both AIG and FF, and paper 409 is in both AS and AIG. Remove duplicate paper IDs before counting papers across domains.
- **Missing values.** Empty cells and `N/A` both mean that a value is missing, not reported, or not applicable. Some metric values were left out because they are not comparable across studies, such as average ratings.
- **Data dictionaries.** The dictionaries describe the Analysis version only. Fields marked with `*` are free text and are not recommended for analysis in their current form.


## Screening record

The [screening record](ScreeningRecord.md) lists papers assigned for review, with the review round, notes, and whether the paper was rejected (`1` in the `Reject?` column). It has 381 entries and does not list all 3,390 records found in the initial search. For counts at each stage, see the [Paper Counts Diagram](../docs/Paper%20Counts%20Diagram%20-%20Final.pdf).

## How the data were produced

1. **Screening.** Papers were screened against the [selection criteria](../docs/Paper%20Selection%20Criteria.md), with support from [triageQ](https://triageq.ld-insights.com).
2. **Coding.** Included papers were coded using the [training manual](https://doi.org/10.5281/zenodo.24543435) and the codebooks and templates in [`docs/`](../docs/).
3. **Reliability.** Inter-rater reliability was checked with the [IRR Calculator](https://learning-data-insights.github.io/genai-irr-calculator/).

Changes to the coding sheets after pre-registration are logged in the changelogs for [AS](../docs/AS%20Coding%20Sheet%20Changelog.MD), [AIG](../docs/AIG%20Coding%20Sheet%20Changelog.md), and [FF](../docs/FF%20Coding%20Sheet%20Changelog.md). See the [study workflow](../docs/WorkflowProcess.md) for the full process.

## Citation and license

If you use these data, please cite:

> Whitmer, J., Andres, A., Kurimchak, M., Beiting-Parrish, M., Wong, A., Li, W., Choi, H., Steadman, C., White, A., & Nasiar, N. (2026). *GenAI Evidence Hub for Assessment* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24168291

Unless a file says otherwise, data in this folder are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Questions or corrections? [Contact us](https://www.learningdatainsights.com/contact-us).
