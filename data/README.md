# Data

This folder holds the data produced by the GenAI Evidence Hub for Assessment: the screening record of all identified papers, the coded datasets, and a data dictionary for each coded dataset. Unless a file says otherwise, data in this folder are released under CC BY 4.0.

## Contents

| Dataset | Description | Status |
|---|---|---|
| Screening record | Every paper identified during the search, with its screening decision against the selection criteria. _Forthcoming_ |
| Paper-level coded dataset | Final coding with one row per included paper. _Forthcoming_ |
| [Automated Scoring README](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/AS_README.md) | Documentation for the GenAI Evidence Hub's Automated Scoring coding sheet workbook, covering its tabs, column layout, entry types, field definitions, and dropdown lists. |
| [Automated Item Generation README](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/AIG_README.md) | Documentation for the GenAI Evidence Hub's Automated Item Generation coding sheet workbook, covering its tabs, column layout, entry types, field definitions, and dropdown lists. |
| [Formative Feedback README](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/FF_README.md) | Documentation for the GenAI Evidence Hub's Formative Feedback coding sheet workbook, covering its tabs, column layout, entry types, field definitions, and dropdown lists. |
| Data dictionaries and field lists | One per coded dataset, describing each field and its allowed values. _Forthcoming_ |


## How the data were produced

Papers were screened against the selection criteria in [`docs/`](../docs/), with support from the triageQ tool in [`apps/`](../apps/). The Paper Counts Diagram in [`docs/`](../docs/) summarizes how many papers passed each stage.

Included papers were coded with the training manual, codebook definitions, and domain coding templates in [`docs/`](../docs/). Inter-rater reliability was checked with the IRR Calculator in [`apps/`](../apps/).

## Versioning

The coding sheet is versioned. Changes made after pre-registration are logged in the Coding Sheet Changelogs in [`docs/`](../docs/).

## Related resources

- Study protocol and pre-registration: [`docs/`](../docs/)
- Tools and white papers: [`apps/`](../apps/)
- Reports and papers drawing on these data: [`reports/`](../reports/)
