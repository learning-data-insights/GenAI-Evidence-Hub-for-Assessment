# GenAI Evidence Hub for Assessment

How do researchers evaluate generative AI in educational assessment? The GenAI Evidence Hub is a structured literature review of research on three uses: automated scoring, item generation, and formative feedback.

Our initial search identified 3,390 records, which we screened by title and abstract. The final dataset contains 252 coded papers. This repository holds the coded data, codebooks, study protocol, and links to our tools and reports. The full synthesis report is forthcoming

## What's in the dataset

| Domain | Papers | Research questions | Rows in Analysis version |
|---|---|---|---|
| Automated scoring (AS) | 109 | 175 | 323 |
| Automated item generation (AIG) | 93 | 115 | 360 |
| Formative feedback (FF) | 52 | 58 | 186 |

## Using the data

Each domain has two CSV files containing the same coding in different layouts.

| Domain | Analysis version | Database version | Data dictionary (Analysis version) |
|---|---|---|---|
| Automated scoring | [CSV](data/Final%20coding%20%28AS%29%20-%20Analysis%20version.csv) | [CSV](data/Final%20coding%20%28AS%29%20-%20Database%20version.csv) | [Fields](data/AS%20ReadMe%20%28Analysis%20version%29.md) |
| Item generation | [CSV](data/Final%20coding%20%28AIG%29%20-%20Analysis%20version.csv) | [CSV](data/Final%20coding%20%28AIG%29%20-%20Database%20version.csv) | [Fields](data/AIG%20ReadMe%20%28Analysis%20version%29.md) |
| Formative feedback | [CSV](data/Final%20coding%20%28FF%29%20-%20Analysis%20version.csv) | [CSV](data/Final%20coding%20%28FF%29%20-%20Database%20version.csv) | [Fields](data/FF%20ReadMe%20%28Analysis%20version%29.md) |

- **Analysis version:** numeric codes, one row per research question and metric. Best for statistical analysis.
- **Database version:** readable labels, one row per research question, with paper titles, authors, and abstracts. Best for browsing and lookup.
- **Rows are not papers.** A paper can have several research questions, and a question can have several metrics. To count papers, count unique values of `PaperID` (Analysis version) or `Paper ID` (Database version).


## Find what you need

| If you want to... | Go to |
|---|---|
| Understand how the study was conducted | [Study workflow](docs/WorkflowProcess.md) and [pre-registration](https://doi.org/10.17605/OSF.IO/AR3YG) |
| See how papers were found and selected | [Selection criteria](docs/Paper%20Selection%20Criteria.md), [paper counts diagram](docs/Paper%20Counts%20Diagram%20-%20Final.pdf), and [screening record](data/ScreeningRecord.md) |
| Learn how papers were coded | [Training manual](https://doi.org/10.5281/zenodo.24543435) |
| Look up metric definitions | [Evaluation methods taxonomy](docs/Taxonomy%20of%20Popular%20GAI%20Evaluation%20Metrics%20and%20Tools.md), [item generation metrics](docs/AIG%20Metric%20Category%20Definitions%20and%20Examples.md), and [feedback metrics](docs/Feedback%20Metric%20Definitions.md) |
| Adapt our coding sheets | Templates for [scoring](docs/coding%20spreadsheet%20template%20%28AS%29.xlsx), [item generation](docs/coding%20spreadsheet%20template%20%28AIG%29.xlsx), and [feedback](docs/coding%20spreadsheet%20template%20%28FF%29.xlsx) |
| Screen papers with an LLM | [triageQ](https://triageq.ld-insights.com) and its [white paper](https://doi.org/10.5281/zenodo.23735664) |
| Calculate inter-rater reliability | [IRR Calculator](https://learning-data-insights.github.io/genai-irr-calculator/) and its [white paper](https://doi.org/10.5281/zenodo.25306335) |
| Read our reports and papers | [Reports](reports/) |

Each folder has its own README with more detail: [`docs/`](docs/), [`data/`](data/), [`apps/`](apps/), and [`reports/`](reports/).
## Scope

Eligible papers were published in 2023 or later, describe research conducted after 2020, use a generative AI model as the primary AI system, and report quantitative evidence of its performance or impact. See the [selection criteria](docs/Paper%20Selection%20Criteria.md) for the full rules.

The search was designed to reach a pre-registered target of at least 250 coded papers. It was not exhaustive, so the dataset should not be read as a complete census of the field.

## Versioning

Only the coding sheets have version histories. See the changelogs for [scoring](docs/AS%20Coding%20Sheet%20Changelog.MD), [item generation](docs/AIG%20Coding%20Sheet%20Changelog.md), and [feedback](docs/FF%20Coding%20Sheet%20Changelog.md). For other documents, refer to the date at the top of each file.

## How to cite

If you use this repository or its data, please cite:

> Whitmer, J., Andres, A., Kurimchak, M., Beiting-Parrish, M., Wong, A., Li, W., Choi, H., Steadman, C., White, A., & Nasiar, N. (2026). *GenAI Evidence Hub for Assessment* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.24168291

You can also use GitHub's "Cite this repository" button, which reads from [`CITATION.cff`](CITATION.cff).

## License

Unless otherwise noted, materials in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## Contact and links

The GenAI Evidence Hub is conducted by Learning Data Insights (LDI).

- [Contact us](https://www.learningdatainsights.com/contact-us) with questions or feedback
- [Project website](https://www.learningdatainsights.com/our-projects/genai-evidence-hub)
- [Zotero library](https://www.zotero.org/groups/5536035/genai_evidence_hub_working_group/collections/MXYUPWKC/collection)

## Author contributions

Contributions follow the [CRediT (Contributor Roles Taxonomy)](https://credit.niso.org/).

<details>
<summary>Show contributions by author</summary>

| Author | CRediT roles |
|---|---|
| [John Whitmer](https://orcid.org/0000-0002-3622-9822) | Conceptualization, Supervision, Project Administration, Funding Acquisition, Investigation, Data Curation, Writing – Review & Editing |
| [Alexis Andres](https://orcid.org/0000-0001-7509-1574) | Methodology, Software, Data Curation, Formal Analysis, Investigation, Visualization, Writing – Original Draft, Writing – Review & Editing, Supervision |
| [Melanie Kurimchak](https://orcid.org/0009-0003-9000-299X) | Project Administration, Resources, Formal Analysis, Visualization, Methodology, Writing – Original Draft, Writing – Review & Editing |
| [Magdalen Beiting-Parrish](https://orcid.org/0000-0002-3998-8672) | Methodology, Investigation, Data Curation, Validation, Supervision, Writing – Original Draft |
| [Aaron Wong](https://orcid.org/0000-0001-5611-3213) | Investigation, Data Curation, Methodology, Validation, Supervision |
| [Warren Li](https://orcid.org/0000-0003-3120-7728) | Investigation, Data Curation, Validation |
| [Heeryung Choi](https://orcid.org/0000-0001-8955-8905) | Investigation, Data Curation, Validation |
| [Christopher Steadman](https://orcid.org/0009-0003-8506-9049) | Investigation, Data Curation, Validation |
| [Alexander White](https://orcid.org/0009-0004-1505-2193) | Investigation, Data Curation, Validation |
| [Nidhi Nasiar](https://orcid.org/0009-0006-7063-5433) | Investigation, Data Curation, Validation |

</details>



