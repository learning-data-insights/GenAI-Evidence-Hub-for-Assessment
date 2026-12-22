# GenAI Evidence Hub Workflow

Sep 24, 2026 | Author: Alexis Andres | Contributors: Melanie Kurimchak, Aaron Wong, John Whitmer | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en)

Claude (Sonnet 5.5) was used to create the workflow diagram based on author-provided information. All content was reviewed and edited by the author and contributor(s).

The GenAI Evidence Hub is a structured literature review of evaluation methods and results from research using  Generative AI in automated scoring, item generation, and formative feedback.  The Hub includes a paper repository (https://aievidencehub.org/lib), research analysis (https://doi.org/10.5281/zenodo.25529719), and underlying coded dataset (https://doi.org/10.5281/zenodo.25529319) and research materials (https://doi.org/10.5281/zenodo.24168291). Feedback is welcome at https://www.learningdatainsights.com/contact-us.  

This page summarizes how papers move from search to the published dataset and links to the documents that define each step.

---

## 1. Plan

The hypotheses, design, and analysis plan are preregistered on [OSF](https://doi.org/10.17605/OSF.IO/AR3YG), updated Feb 11, 2026 to remove multimodal inferences as a domain. Eligibility rules are in the [Paper Selection Criteria](https://docs.google.com/document/d/1L_F8CS0MJFnrpGuR7jFQjozezqDOrp6Hg8YcQgGozFQ/edit?usp=sharing).

## 2. Find and screen papers

Candidate papers came from existing curated repositories, researchers' private collections, hand searches of selected journals and conference proceedings, and keyword searches of Open Review, Google Scholar, and Springer Link: 3,390 records in all. Screening titles and abstracts against the selection criteria, then removing duplicates, pre-2023 papers, and multimodal papers, left 531. Searching was sized to the preregistered target of at least 250 coded papers rather than exhaustive coverage. Papers are managed in the [Zotero library](https://www.zotero.org/groups/5536035/genai_evidence_hub_working_group/library).

## 3. Code papers

Each paper is coded by a pair of coders, in rounds of about eight papers per pair:

1. Assign and verify. Papers are assigned to a pair and checked against the selection criteria at full text.
2. Pre-read. Each coder independently decides which research questions and metrics to code.
3. Alignment meeting. The pair agrees which research questions become rows and which metrics are coded.
4. Independent coding. Each coder completes their own copy of the domain's coding template.
5. Round close. Sheets are combined, inter-rater reliability (Krippendorff's alpha) is computed for each pair, and the team decides whether the coding sheet needs to be modified.
6. Consensus coding. Each pair resolves every difference from their independent codings into one row per research question on the final coding sheet, using the final version of that domain's template. Aaron Wong reviews for inconsistencies and formatting and makes the final call when a pair cannot agree.

IRR is used only to decide whether the coding sheet needs updating; the final data comes from consensus coding. Before pair coding began, the whole team coded a calibration set of papers together to refine the coding sheet; some of these were later recoded by pairs.

Coding rules are in the [Training Manual and Coding Sheet Instructions](https://doi.org/10.5281/zenodo.24543435). Templates: [automated scoring](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/coding%20spreadsheet%20template%20(AS).xlsx), [item generation](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/coding%20spreadsheet%20template%20(AIG).xlsx), [formative feedback](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/coding%20spreadsheet%20template%20(FF).xlsx). Template changes are recorded in the [Coding Sheet Changelogs](https://docs.google.com/document/d/1z_SdWKjCrY_MGvlwnGvC7iuMTCxQF1vycizYG61l4sE/edit?usp=sharing).

## 4. Analyze

Before analysis, the final coding sheet is deduplicated to one entry per study and model names are standardized. The analysis follows the [preregistration](https://doi.org/10.17605/OSF.IO/AR3YG): descriptive statistics on which models and metrics are used (hypotheses 1 and 2), and a Bayesian hierarchical Bradley-Terry model of within-study model rankings (hypothesis 3).

## 5. Publish

The annotated dataset, codebook, and synthesis report are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.en) on the [GenAI Insights Hub](https://genai-insights-hub.learningdatainsights.com/). Coded papers will also be browsable in the [AI Evidence Hub library](https://aievidencehub.org/lib), filtered by domain and coding status.

## Use of AI in this review

Humans conducted all review and coding; AI was not used for the initial process. Once human ground truth was established, the project explored where AI could help, and released what worked as public goods:

* triageQ screens papers against a criteria profile. It was built during these experiments, was not used for inclusion decisions, and is released as a [prototype and reference implementation](https://github.com/melanie-ldi/triageQ).
* IRR calculator is a standalone app for calculating Krippendorff's alpha, released on [GitHub](https://github.com/melanie-ldi/genai-irr-calculator/tree/main) so reported reliability values can be reproduced.
* LLM disagreement diagnostics were piloted in early 2026 and not adopted, because the models tested could not reliably compute alpha.
* Insights extraction was explored and dropped: coders themselves disagree about which findings matter, so there is no reliable standard for an LLM to match.
