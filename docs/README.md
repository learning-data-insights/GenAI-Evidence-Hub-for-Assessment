# Docs

This folder holds the study protocol for the GenAI Evidence Hub for Assessment: how research papers on evaluating GenAI outputs in educational assessment were identified, selected, and coded. It includes the pre-registered study plan, paper selection criteria, paper flow diagram, coder training manual, codebook definitions, domain coding templates, coding sheet changelogs, and the end-to-end study workflow.

## Pre-registered study plan

The paper selection, coding, and analysis plan was pre-registered on OSF before coding began.

Wong, A., Li, W., Andres, A., Beiting-Parrish, M., Whitmer, J., & Kurimchak, M. (2026). *GenAI Evidence Hub for Assessment: Paper selection, coding & analysis plan.* OSF. https://doi.org/10.17605/OSF.IO/AR3YG

## Contents

| File | Description |
|---|---|
| [`Paper Selection Criteria`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/Paper%20Selection%20Criteria.md) | Inclusion and exclusion rules applied during screening. |
| [`Paper Counts Diagram`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/Paper-Counts-Diagram.md) | Flow diagram of paper counts from identification through screening to inclusion. |
| [`Training Manual and Coding Instructions`](https://doi.org/10.5281/zenodo.24543435) | Coding protocol and rubric used to train coders and apply codes. |
| [`Taxonomy of Evaluation Methods`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/Taxonomy%20of%20Popular%20GAI%20Evaluation%20Metrics%20and%20Tools.md) | Codebook definitions for the evaluation methods coded across all domains. |
| [`AIG Metric Category Definitions and Examples`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/AIG%20Metric%20Category%20Definitions%20and%20Examples.md) | Codebook definitions and examples for automated item generation (AIG) metrics. |
| [`Feedback Metric Definitions`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/Feedback%20Metric%20Definitions.md) | Codebook definitions for formative feedback (FF) metrics. |
| [`Coding Spreadsheet Template (AS)`](coding%20spreadsheet%20template%20(AS).xlsx)<br>[`AS Coding Sheet Changelog`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/AS%20Coding%20Sheet%20Changelog.MD)<br>[`AS README`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/AS_README.md) | Automated scoring (AS) coding sheet: the coding template, the log of changes to it, and a README describing its layout and fields. |
| [`Coding Spreadsheet Template (AIG)`](coding%20spreadsheet%20template%20(AIG).xlsx)<br>[`AIG Coding Sheet Changelog`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/AIG%20Coding%20Sheet%20Changelog.md)<br>[`AIG README`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/AIG_README.md) | Automated item generation (AIG) coding sheet: the coding template, the log of changes to it, and a README describing its layout and fields. |
| [`Coding Spreadsheet Template (FF)`](coding%20spreadsheet%20template%20(FF).xlsx)<br>[`FF Coding Sheet Changelog`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/FF%20Coding%20Sheet%20Changelog.md)<br>[`FF README`](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/FF_README.md) | Formative feedback (FF) coding sheet: the coding template, the log of changes to it, and a README describing its layout and fields. |
| [`GenAI Workflow Process`](GenAI%20-%20Workflow%20Process.pdf) | End-to-end study workflow, from search through synthesis. |

## How these documents fit with the rest of the repository

- **Screening.** Candidate papers were screened against the selection criteria, and the Paper Counts Diagram summarizes the results. The full screening record is in [`data/`](../data/).
- **Coding.** Included papers were coded with the training manual, codebook definitions, and templates in this folder. The coded data, data dictionary, and field lists are on [Zenodo](https://doi.org/10.5281/zenodo.25529319).
- **Tools.** The LLM paper selection tool (triageQ) and the IRR Calculator, with their white papers, are in [`apps/`](../apps/).
- **Reports.** Reports and papers drawing on the coded data are in [`reports/`](../reports/).
