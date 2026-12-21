# Data

This folder holds the data produced by the GenAI Evidence Hub for Assessment: the screening record of all identified papers, the coded datasets, and a data dictionary for each coded dataset. Unless a file says otherwise, data in this folder are released under CC BY 4.0.

## Contents

## Contents

| Dataset | Description |
|---|---|
| [Screening record](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/ScreeningRecord.md) | Every paper identified during the search, with its screening decision against the selection criteria. |
| [Automated Scoring, Analysis version](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/Final%20coding%20%28AS%29%20-%20Analysis%20version.csv) | Final coding of automated scoring studies, with one row per research question and metric (323 rows, 109 papers). Field definitions are in the [Automated Scoring data dictionary](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/AS%20ReadMe%20%28Analysis%20version%29.md). |
| [Automated Scoring, Database version](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/Final%20coding%20%28AS%29%20-%20Database%20version.csv) | The same coding with one row per research question and up to ten metric blocks (175 rows, 109 papers). Adds paper title, abstract, and author. |
| [Automated Item Generation, Analysis version](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/Final%20coding%20%28AIG%29%20-%20Analysis%20version.csv) | Final coding of automated item generation studies, with one row per research question and metric (360 rows, 93 papers). Field definitions are in the [Automated Item Generation data dictionary](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/AIG%20ReadMe%20%28Analysis%20version%29.md). |
| [Automated Item Generation, Database version](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/Final%20coding%20%28AIG%29%20-%20Database%20version.csv) | The same coding with one row per research question and up to ten metric blocks (115 rows, 93 papers). Adds paper title, abstract, and author. |
| [Formative Feedback, Analysis version](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/Final%20coding%20%28FF%29%20-%20Analysis%20version.csv) | Final coding of formative feedback studies, with one row per research question and metric (186 rows, 52 papers). Field definitions are in the [Formative Feedback data dictionary](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/FF%20ReadMe%20%28Analysis%20version%29.md). |
| [Formative Feedback, Database version](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/Final%20coding%20%28FF%29%20-%20Database%20version.csv) | The same coding with one row per research question and up to ten metric blocks (58 rows, 52 papers). Adds paper title, abstract, and author. |
| [Automated Scoring README](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/AS_README.md) | Documentation for the GenAI Evidence Hub's Automated Scoring coding sheet workbook, covering its tabs, column layout, entry types, field definitions, and dropdown lists. |
| [Automated Item Generation README](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/AIG_README.md) | Documentation for the GenAI Evidence Hub's Automated Item Generation coding sheet workbook, covering its tabs, column layout, entry types, field definitions, and dropdown lists. |
| [Formative Feedback README](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/data/FF_README.md) | Documentation for the GenAI Evidence Hub's Formative Feedback coding sheet workbook, covering its tabs, column layout, entry types, field definitions, and dropdown lists. |

## How the data were produced

Papers were screened against the selection criteria in [`docs/`](../docs/), with support from the triageQ tool in [`apps/`](../apps/). The Paper Counts Diagram in [`docs/`](../docs/) summarizes how many papers passed each stage.

Included papers were coded with the training manual, codebook definitions, and domain coding templates in [`docs/`](../docs/). Inter-rater reliability was checked with the IRR Calculator in [`apps/`](../apps/).

## Versioning

The coding sheet is versioned. Changes made after pre-registration are logged in the Coding Sheet Changelogs in [`docs/`](../docs/).

## Related resources

- Study protocol and pre-registration: [`docs/`](../docs/)
- Tools and white papers: [`apps/`](../apps/)
- Reports and papers drawing on these data: [`reports/`](../reports/)
