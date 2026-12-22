# Formative Feedback Coding Sheet Template

The GenAI Evidence Hub is a structured literature review of evaluation methods and results from research using Generative AI in automated scoring, item generation, and formative feedback. The Hub includes a paper repository (https://aievidencehub.org/lib), research analysis (https://doi.org/10.5281/zenodo.25529719), and underlying coded dataset (https://doi.org/10.5281/zenodo.25529319) and research materials (https://doi.org/10.5281/zenodo.24168291). Feedback is welcome at https://www.learningdatainsights.com/contact-us.

This document is the README for the formative feedback coding sheet template, the workbook reviewers use to extract and classify information from studies that evaluate generative AI for **formative feedback**: a model giving students or teachers feedback intended to improve their knowledge, skills, or abilities. It describes the workbook's tabs, column layout, entry types, field definitions, and dropdown lists.

The GenAI Evidence Hub uses three coding sheets, one each for automated scoring, automated item generation, and formative feedback. This README covers the formative feedback sheet. Study information, inclusion criteria, fairness evaluation, and evaluation-method fields are shared in structure across the three sheets. Study design, research question design, and metric fields differ by domain.

Statistical lead: Aaron Wong.

## Workbook tabs

| Tab | Contents |
|---|---|
| About | Purpose of the template, license, and pointer to the changelog. |
| Feature descriptions | Category, field, definition, and data type for every column in the Coding sheet. |
| Coding sheet | The sheet reviewers fill in. Row 1 holds the field names, row 2 the expected entry type for each column, and the rows below are for entries. Dropdown columns read their values from the Field lists tab. |
| Field lists | The allowed values for each dropdown column. |

## Sheet layout

The Coding sheet has 231 columns. Each row records one observation, usually one research question from one paper. A row holds up to ten metrics, entered in ten repeated metric blocks. See the training manual for guidance on what counts as one observation.

| Section | Columns | Count |
|---|---|---|
| Study information | A to H | 8 |
| Inclusion criteria | I to M | 5 |
| Study design | N to S | 6 |
| Reviewer notes & study resources | T to U | 2 |
| Fairness evaluation | V to Y | 4 |
| Research question design | Z to AL | 13 |
| Evaluation methods | AM to HU | 191 |
| Reviewer info | HV to HW | 2 |

Evaluation methods starts with a single Metric list column (AM), followed by ten metric blocks of 19 columns each. Metric 1 runs from AN to BF. Metric 10 runs from HC to HU.

## Entry types

Row 2 of the Coding sheet shows the expected entry type for each column.

| Type | How to enter it |
|---|---|
| String | Type the entry. Use a semicolon to separate items and a comma for different parts of the same item, for example `GPT-4(zero-shot); GPT-3(few-shot, fine tuned)`. Enter "N/A" if no value exists. |
| Date | Use DD/MM/YYYY. |
| Selection | Choose one option. If the option you need is missing, choose Other and add a note. |
| Multiselection | Choose all relevant options. If an option is missing, choose Other and add a note. |
| Numerical | Numbers only. |
| Numerical (index identifier) | A number that uniquely identifies a paper or research question. |
| Numerical (autocalculated) | Filled by formula once the columns it depends on are complete. Do not type a value. |

Dropdowns take their values from the matching column in the Field lists tab. If a dropdown is empty, open the cell's data validation rule and set the range to the matching Field lists column, keeping the row range already in the rule (most lists use rows 2-51 or 2-52, Metric Type uses rows 2-101 or 2-102, and Yes/No lists use rows 2-4). Do not add values to a Field list. Choose Other and add a note instead, so every copy of the sheet keeps the same values.

## Terms used in the descriptions

| Term | Meaning |
|---|---|
| Metric | A measurement used to evaluate the models, for example exact agreement or Kappa. |
| Model | In most cases, an individual model in the study. |
| Tested models | Models the researchers built and examined, excluding any base model created only as a benchmark. |
| Baseline models | Existing models selected for comparison, including models from previous papers used for the same purpose as the tested models. A base model created only as a benchmark is a baseline, for example a 0-shot model used to compare prompting techniques. |
| LLM model | The specific LLM used to make an individual model, for example GPT-4. |
| Aspect | A specific dimension of a problem that a model is asked to evaluate, for example cohesion or reading ease. |

## Feature descriptions

### Study information

| Field | Type | Description |
|---|---|---|
| `Paper ID` | Numerical (index identifier) | Unique paper identifier. |
| `Research Question ID` | Numerical (index identifier) | Unique research question identifier. |
| `Paper Title` | String | Title of the research paper. |
| `Abstract` | String | Abstract copied from the paper. |
| `DOI/URL` | String | Web reference to access the paper. |
| `Author` | String | Author. Use et al. for more than 2. |
| `Publication date` | Date | Date the paper was published or made publicly available. Use DD/MM/YYYY. If there is no day, use MM/YYYY. If there is only a year, use YYYY. |
| `Publication Type` | Selection | Type of publication. See [Publication Type](#publication-type). |

### Inclusion criteria

| Field | Type | Description |
|---|---|---|
| `GenAI` | Selection | Did the study use and evaluate a generative AI model? |
| `Domain` | Selection | Does the research fit one of the three domains (item generation, formative feedback, automated scoring)? This column is headed "Domain" in the sheet, as is the study design column below. |
| `Quality Assurance` | Selection | Are the methods used to create outputs and evaluate results described in enough detail to identify them in the analysis? |
| `Inclusion Decision` | Selection | The reviewer's recommendation on the suitability of the study, given the research questions and inclusion criteria. |
| `Inclusion Comments` | String | Reason for the decision. If the decision is Uncertain, outline what information is missing and whether the authors should be contacted for clarification. |

### Study design

Study design entries should be consistent within a paper. A paper can have more than one study design, for example item generation followed by automated scoring of the items.

| Field | Type | Description |
|---|---|---|
| `Domain` | Selection | Intended use case. Choose the domain that best describes the study. If a paper is coded as item generation or automated scoring, use that domain's coding sheet instead. See [Domain (study design)](#domain-study-design). |
| `Education Segment` | Multiselection | Education segment the intervention targets. Base the decision on the authors' intentions or the study population. See [Education Segment](#education-segment). |
| `Education Topic` | Multiselection | Topic the feedback is being generated for. |
| `Feedback Content` | Multiselection | Type of feedback the model generates. |
| `AI Innovation` | Multiselection | How the study characterizes AI's influence on assessment practices. See [AI Innovation](#ai-innovation). |
| `Study design comments` | String | Comments on study design. Add a comment any time you select Other, and suggest additional options or categories when appropriate. |

### Reviewer notes & study resources

| Field | Type | Description |
|---|---|---|
| `Applied insights` | String | Findings that may be useful to practitioners. |
| `Reviewer Comments/Notes` | String | Additional notes the reviewer wants to capture. |

### Fairness evaluation

| Field | Type | Description |
|---|---|---|
| `Bias/Fairness acknowledged` | Selection | Does the paper mention fairness or bias of the model? Answer Yes if the paper discusses fairness considerations that could affect model performance, for example a biased sample, methodology, or analyses. |
| `Bias / Fairness Type` | Multiselection | Type of bias or fairness acknowledged. Enter N/A if Bias/Fairness acknowledged is No. |
| `Bias/ Fairness evaluation method` | String | How bias or fairness was evaluated. Enter "Not evaluated" if it was not evaluated. Enter N/A if Bias/Fairness acknowledged is No. |
| `Bias / Fairness addressed` | Selection | After evaluation, is bias or fairness still an issue? Enter N/A if Bias/Fairness acknowledged is No or if bias or fairness was not evaluated, since the sheet cannot show whether it remains an issue. |

If one of these columns is left blank where N/A applies, N/A is assumed. That covers Bias / Fairness Type, Bias/ Fairness evaluation method, and Bias / Fairness addressed when Bias/Fairness acknowledged is No, and Bias / Fairness addressed when the evaluation method is "Not evaluated".

### Research question design

A paper can contain several research questions or tasks relevant to the review. Each gets its own row.

| Field | Type | Description |
|---|---|---|
| `Research Question` | String | Research question the study addresses using the models. It should concern evaluations of generated feedback. Keep the paper's wording where possible. If a research question is stated, copy it. If only a goal is stated (for example, "this study examines ..."), convert it to a question and keep as much of the original wording as possible. If neither is stated, write a question that summarizes the study's purpose, which may also be needed when formative feedback was evaluated but was not the primary purpose of the study. Follow the order [models tested] [main evaluation, such as comparison or usage] [educational content]. Examples: "Can LLMs give useful feedback on short answer responses?"; "Does GPT-4 perform as well as human raters in giving feedback for essay writing?" |
| `Total number of models tested` | Numerical | Count of all tested models: the different models, prompting techniques, and parameters evaluated. Exclude baselines. It should equal the number of entries in Tested Model & Techniques List. |
| `Tested LLM Model & Version Used` | String | Specific LLM and version used to create the tested models. Prompting techniques and parameters are not separate LLM models: ChatGPT-3.5(zero-shot) and ChatGPT-3.5(few shot) are one LLM model, ChatGPT-3.5. Separate model and version with a dash, with extra version information in parentheses, for example GPT-4(turbo). |
| `Tested Model & Techniques List` | String | All tested models, prompting techniques, and parameter combinations. List only what is needed to tell the models apart. The number of entries must match Total number of models tested. Use the paper's naming unless it does not fully describe the model (GPT-4 (10 features), not GPT-4 (10)). Format each entry as Model-version(prompting technique, parameter 1, parameter 2, ...), for example `GPT-4 (zero-shot, 10 features)`. When many combinations were tested, write them as products: separate each feature with "x", each value of a feature with ";", and parts of one value with ",". For example, 2 models(GPT-4; GPT-3) x 2 prompting techniques(0-shot, fine-tuned; few-shot) expands to GPT-4(0-shot, fine-tuned); GPT-3(0-shot, fine-tuned); GPT-4(few-shot); GPT-3(few-shot). Use this shorthand only if every combination was tested. |
| `Baselines tested` | Numerical | Total number of baselines tested. |
| `Baseline list` | String | List of baselines: feedback generated by other models, human-generated feedback. Format each entry as Model-version(prompting technique, parameter 1, parameter 2, ...), for example `GPT-4 (zero-shot, 10 features)`. If the model came from a previous paper, add the citation as a parameter, for example `GPT-4 (zero-shot, LName et al. 2024)`. If the feedback was generated by humans, indicate who generated it, for example Human-generated(teachers/instructors). A baseline is listed only if it was compared against a tested model on at least one metric. Separate baselines with ";". |
| `Prompting techniques` | Multiselection | Types of prompting technique used. For base BERT, which does not use prompts, N/A is appropriate. |
| `Specific prompt reported` | Selection | Is the specific prompt reported? N/A means no prompt was used. |
| `Training source` | Multiselection | Data the model is trained on. Data included in the prompt is not a training source. Use N/A when no training of the model occurs. |
| `Testing source` | Multiselection | Data the model is tested on, meaning what the feedback is given on. |
| `Feedback usage reported` | Selection | Was feedback usage reported? |
| `Feedback usage numbers` | String | Information about feedback usage. Feedback has to be acted on, not only received. If Feedback usage reported is No, N/A is assumed when this column is blank. |
| `Research question design comments` | String | Comments on research question design. Add a comment any time you select Other, and suggest additional options or categories when appropriate. |

### Evaluation methods

| Field | Type | Description |
|---|---|---|
| `Metric list` | String | The metrics reported in the evaluation methods section. |

Each row has ten metric blocks, named `Metric1-` through `Metric10-` followed by the field names below. Enter up to ten metrics per row and give priority to the metrics that matter most to the paper.

| Field | Type | Description |
|---|---|---|
| `Metric{n}-analysis type` | Multiselection | How the evaluation is done. Evaluative review uses subjective criteria, questionnaires, rubrics, and similar tools; evaluators do not use the generated feedback, they only evaluate it. Comparisons analyze generated feedback against a baseline, such as human-generated feedback. Pilot testing is a field evaluation done after receiving feedback, where the evaluator is able to use it. The student does not have to use the feedback for it to count as pilot testing. Evaluations of received feedback with no ability to act on it are evaluative review. See [Metric-analysis type](#metric-analysis-type). |
| `Metric{n}-category` | Multiselection | Aspect being evaluated: difficulty of using the feedback; validity, usability, or quality; linguistic complexity; or opinions and preferences. Although Other is available, the metric should be a meaningful evaluation of the generated feedback. See [Metric-category](#metric-category). |
| `Metric{n}-type` | Selection | Metric used to evaluate the model. See [Metric-type](#metric-type). |
| `Metric{n}-assessment tool` | Selection | Tool used to collect the data for the metric. See [Metric-assessment tool](#metric-assessment-tool). |
| `Metric{n}-source` | Multiselection | Source of the data used to calculate the metric. See [Metric-source](#metric-source). |
| `Metric{n}-min model` | String | Tested model or technique with the worst value for this metric. Give enough detail to show exactly what was tested, for example ChatGPT-3.5(turbo, few-shot). |
| `Metric{n}-min value` | Numerical | Worst value for the metric among the tested models. Leave blank if only one model was tested. |
| `Metric{n}-max model` | String | Tested model or technique with the best value for this metric. Give enough detail to show exactly what was tested, for example ChatGPT-3.5(turbo, few-shot). |
| `Metric{n}-max value` | Numerical | Best value for the metric among the tested models. If only one model was tested, fill this in and leave min value blank. |
| `Metric{n}-min baseline` | String | Baseline with the worst value for this metric that is compared with the best performing tested model. |
| `Metric{n}-min baseline value` | Numerical | Worst value among the baselines. Leave blank if there is only one baseline comparison or none. |
| `Metric{n}-min baseline difference` | Numerical (autocalculated) | Difference between the best performing tested model and the worst performing baseline. Calculated once valid entries are made in max value and min baseline value. For metrics where lower is better, a negative difference means the tested model outperformed the baseline. |
| `Metric{n}-min baseline significant` | Selection | Is the comparison between the best performing tested model and the worst performing baseline statistically significant? See [Metric comparison significant](#metric-comparison-significant). |
| `Metric{n}-max baseline` | String | Baseline with the best value for this metric that is compared with the best performing tested model. |
| `Metric{n}-max baseline value` | Numerical | Best value among the baselines. If only one baseline was compared, record its value here and leave min baseline value blank. Leave blank if there are no baseline comparisons. |
| `Metric{n}-max baseline difference` | Numerical (autocalculated) | Difference between the best performing tested model and the best performing baseline. Calculated once valid entries are made in max value and max baseline value. For metrics where lower is better, a negative difference means the tested model outperformed the baseline. |
| `Metric{n}-max baseline significant` | Selection | Is the comparison between the best performing tested model and the best performing baseline statistically significant? See [Metric comparison significant](#metric-comparison-significant). |
| `Metric{n}-additional evaluation results` | String | Results for the metric that are specific to the study or cannot be compared across studies, for example a metric with a custom calculation or average ratings on a Likert scale. |
| `Metric{n}-additional evaluation notes` | String | Notes on additional evaluation methods or comparisons for the metric. Add a note any time you select Other, and suggest additional options when appropriate. |

Prefilled defaults: the template fills N/A in the metric selection columns and both significant columns, and the difference columns show N/A until both values they depend on are entered. Overwrite these defaults for each metric you code.

If a metric block column is left blank where N/A applies, N/A is assumed in these cases: when the metric type is N/A, all following columns in the block; when min baseline or max baseline is N/A, the matching value, difference, and significant columns.

#### Which metric columns to fill

The goal is to record metrics and values so that studies can be compared. Which columns to fill depends on how comparable the metric is across studies.

| Kind of metric | Columns to fill |
|---|---|
| Quantitative and comparable across studies (the value has the same meaning in every study), for example proportion correct, proportion of total, quadratic weighted Kappa | All columns in the block: analysis type, category, type, assessment tool, source, min and max models and values, baseline columns where applicable, additional evaluation results and notes where applicable. |
| Quantitative but not comparable (study-specific calculation, custom measure, or a different calculation from other studies), for example IRT models | Analysis type, category, type, assessment tool, source, additional evaluation results, and notes where applicable. Do not enter numbers in the min, max, difference, or significant columns. |
| Qualitative (subjective ratings on categories or scales that differ across studies), for example ratings of the feedback or proportion of total for non-binary evaluations | Analysis type, category, type, assessment tool, source, additional evaluation results, and notes where applicable. Do not enter numbers in the min, max, difference, or significant columns. |

### Reviewer info

| Field | Type | Description |
|---|---|---|
| `Reviewer` | String | Name of the reviewer. |
| `Review Date` | String | Date the reviewer completed the review. |

## Field lists

Allowed values for each dropdown, in the order they appear in the Field lists tab.

| Field | Values |
|---|---|
| `GenAI` | Yes, No |
| `Domain (inclusion criteria)` | Yes, No |
| `Quality Assurance` | Yes, No |
| `Inclusion Decision` | Strong yes, Weak yes, Weak no, Strong no, Uncertain |
| `Education Topic` | Writing, Science, Math, Programming, Language, Medical, Reading, Other |
| `Bias/Fairness acknowledged` | Yes, No |
| `Bias / Fairness Type` | Algorithmic Bias, Sampling/Representation Bias, Linguistic expansion, Neurodivergent expansion, Other population expansion, Other, N/A |
| `Bias / Fairness addressed` | Yes, No, N/A |
| `Prompting techniques` | Zero-shot, Few-shot, Chain of thought, Self consistency, Other, Unknown, N/A |
| `Specific prompt reported` | Yes, No, N/A |
| `Feedback usage reported` | Yes, No, N/A |

### Publication Type

Choose `Pre-print at time of coding` when a published version came out after coding finished.

Values: `Conference Paper`, `Journal`, `Pre-Print`, `Pre-print at time of coding`, `Company Report`, `Presentation`, `Other`.

### Domain (study design)

If a paper is coded as item generation or automated scoring, use that domain's coding sheet instead.

| Value | Definition |
|---|---|
| `Item Generation` | Creation of items used for educational assessment. Can apply to various item types (for example, forced choice, problem-based questions, simulations). |
| `Formative Feedback` | Feedback provided to students or teachers with the goal of improving their knowledge, skills, or abilities. |
| `Automated Item Scoring` | Scoring of student work. This refers to tasks that are traditionally scored by humans. |
| `Other` | Use only when the paper does not clearly fit one of the categories above. Add a note in Study design comments describing the new or ambiguous use case. |

### Education Segment

Base the decision on the authors' intentions or the study population.

| Value | Definition |
|---|---|
| `All Segments` | The intervention is intended for all education segments (General Purpose). |
| `K12 Education` | Kindergarten through grade 12. |
| `Higher Education` | Postsecondary education, such as college and university. |
| `Professional Education` | Specialized training that teaches the skills and knowledge needed to succeed in a specific career. |
| `Informal Learning` | Acquiring knowledge and skills outside of a structured, formal classroom setting. |
| `Other` | A segment not listed above. Add a note in Study design comments. |

### Feedback Content

| Value | Definition |
|---|---|
| `Yes/No Feedback` | Simple yes/no or correct/incorrect feedback. The system gives little output beyond whether the input is right or wrong. |
| `Explanatory/Process Feedback` | Explanations of why the work is wrong, such as finding a mistake in a certain step or directing the student to a resource that would improve the work. The system gives step-by-step explanations of why the input is wrong. |
| `Model-Based Feedback` | The system gives a model of a different problem or exemplar similar to what the user entered. It may show the exemplar for the student to work from, or also explain it. |
| `Scaffolding Feedback` | Step-by-step support that gives the student part of the work to get started, for example "okay, next cross-multiply" or initial code or a sentence frame to build on. |
| `Reflection-Based Feedback` | The system helps the user reflect on their work and suggests how to improve next time. May be strengths-based or "assessment FOR learning." |
| `Rubric-Based Feedback` | The system walks the user through a rubric for the problem or assignment and shows what score(s) the work would receive. May use evidence from the text to justify rubric scores. |
| `Emotional/Motivational Feedback` | Feedback focused on building executive functioning and emotional regulation, for example "keep going!" or "you did well on ___, be resilient." |

### AI Innovation

| Value | Definition |
|---|---|
| `Efficiency & Optimization` | The study evaluates AI systems that speed up or simplify established assessment practices without changing what is measured. The emphasis is on faster processes, lower cost, and more consistent scoring. |
| `Extension & Expansion` | The study evaluates AI systems that make it possible to measure skills or behaviors that were previously difficult to capture. The work focuses on expanding what can be assessed through new data sources or modalities. |
| `Transformation & Paradigm Shift` | The study evaluates AI systems that reimagine the structure and purpose of assessment. Measurement becomes continuous, embedded in learning, and tailored to individual learners rather than limited to standalone testing events. |

### Training source

Data included as part of the prompt is not a training source. Use N/A when no training of the model occurs.

Values: `Transcripts of Human tutoring`, `Synthetic feedback`, `Teacher/Tutor Feedback`, `Text passages`, `Multiple choice questions`, `Lesson plans`, `Other`, `Unknown`, `N/A`.

### Testing source

The data the feedback is given on.

| Value | Definition |
|---|---|
| `Student dialogue` | Conversations with other students, teachers, AI, and so on. |

### Metric-analysis type

| Value | Definition |
|---|---|
| `Evaluative Review` | Evaluation using subjective criteria, questionnaires, rubrics, and similar tools. Evaluators do not use the generated feedback; they only evaluate it. |
| `Comparisons` | Analysis comparing generated feedback to a baseline (feedback generated by other means, for example human-generated). |
| `Pilot testing` | Field evaluation of feedback. Evaluations are done after receiving the feedback, with the ability to use it. Evaluations of received feedback with no ability to act on it are evaluative review. |

### Metric-category

| Value | Definition |
|---|---|
| `Difficulty` | How difficult it is to use the feedback. |
| `Validity/Usability/Quality` | How good the feedback is and whether it can be used for what was intended. |
| `Linguistic Complexity` | Linguistic aspects of the feedback. |
| `Opinions/Preferences` | Aspects based on opinions and preferences, for example the valence of the feedback or how much it motivates. These are not direct assessments of the other categories, though they may relate to them. Whether they indicate good or bad feedback is not agreed upon and depends on the individual receiving it (not all students want positive feedback). |
| `Other` | The metric should still be a meaningful evaluation of the generated feedback. |

### Metric-assessment tool

| Value | Definition |
|---|---|
| `Questions (scale)` | One question used to calculate one value on a numerical scale. Give the scale range in the metric notes. |
| `Questions (open ended)` | One question used to gather one open-ended response. |
| `Questions (categorical)` | One question used to gather a categorical classification (for example yes/no or positive/neutral/negative). |
| `Questionnaire` | Multiple questions used to calculate one value. |
| `Test (Multiple choice)` | Test performance on multiple choice questions after receiving generated feedback. |
| `Test (Open ended)` | Test performance on open ended questions after receiving generated feedback. |
| `Standardized measure` | Metric calculated directly from the generated feedback using a standardized method. |
| `Model` | Metric calculated using a model. |

### Metric-source

| Value | Definition |
|---|---|
| `Human evaluation (experts)` | Data obtained from human experts. |
| `Human evaluation (teachers/tutors)` | Data obtained from human teachers or tutors. |
| `Human evaluation (students)` | Data obtained from human students. |
| `Human evaluation (other)` | Data obtained from humans who are not in one of the other human categories. Use this when the exact demographic is unknown, for example online participants. |
| `Model evaluation` | A model is used to evaluate the generated feedback. |
| `Standardized evaluation` | The feedback was evaluated with a standardized method (for example ROUGE or BLEU). There is no subjectivity and the metric is always calculated the same way. |

### Metric comparison significant

Used by the min baseline significant and max baseline significant columns in every metric block.

| Value | Definition |
|---|---|
| `Yes, statistically significant` | The difference between the best performing tested model and the baseline is statistically significant. |
| `No, not statistically significant` | The difference is not statistically significant. |
| `No statistical test` | The paper reports no statistical test for the comparison. |
| `N/A` | No baseline comparison. |

### Metric-type

Some metrics treat higher numbers as worse performance. Whether a higher value is good also depends on what is measured: higher ratings of correctness are good, but higher ratings of incorrectness are not. This table gives the direction that indicates better performance for each metric in the Metric-type list. The list may expand over time. If a metric is missing, choose Other and describe it in the additional evaluation notes, including which direction is better.

| Value | Better performance |
|---|---|
| `Item rating` | Higher is better. |
| `Proportion of total` | Higher is better. |
| `Proportion Correct` | Higher is better. |
| `Biserial correlation` | Higher is better. |
| `Discrimination index` | Higher is better. |
| `METEOR` | Higher is better. |
| `IRT model` | Higher is better. |
| `Cosine similarity index` | Higher is better. |
| `Cronbach's alpha` | Higher is better. |
| `Exact Agreement(Accuracy)` | Higher is better. |
| `Kappa (Quadratic weighted)` | Higher is better. |
| `Krippendorff's alpha` | Higher is better. |
| `Spearman's rho` | Higher is better. |
| `Pearson's r` | Higher is better. |
| `Standardized mean difference` | Lower is better. Report the absolute value. |
| `Root mean square error` | Lower is better. |
| `Precision` | Higher is better. |
| `Recall` | Higher is better. |
| `F1 (Standard)` | Higher is better. |
| `F1 (Macro-averaged)` | Higher is better. |
| `F1 (Weighted-averaged)` | Higher is better. |
| `Kappa (Cohen's)` | Higher is better. |
| `Kappa (Linear weighted)` | Higher is better. |
| `GLEU` | Higher is better. |
| `BLEU` | Higher is better. |
| `ROUGE` | Higher is better. |
| `Other` | Name the metric and state which direction is better in the additional evaluation notes. |
| `N/A` | No metric reported. |

## Related documents

- [Training Manual and Coding Instructions for this sheet](https://doi.org/10.5281/zenodo.24543435): rules for what counts as one row, how to report minimum and maximum values, and answers to common coding questions.
- [Coding Sheet Changelogs](https://github.com/learning-data-insights/GenAI-Evidence-Hub-for-Assessment/blob/master/docs/Coding%20Sheet%20Changelogs.pdf): record of changes to this template.
- Pre-registration: <https://osf.io/ar3yg/overview>

---

Part of the [GenAI Evidence Hub](https://www.learningdatainsights.com/our-projects/genai-evidence-hub), a Learning Data Insights project reviewing research on evaluation methods and results from research using Generative AI in educational assessment. © 2026 Learning Data Insights. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
