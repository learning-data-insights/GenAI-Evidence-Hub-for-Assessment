# Detailed Descriptions of Aspects of AIG Quality

Nov 20, 2026 | Author: Magdalen Beiting-Parrish

The GenAI Evidence Hub is a structured literature review of evaluation methods and results from research using Generative AI in automated scoring, item generation, and formative feedback. The Hub includes a paper repository ([https://aievidencehub.org/lib](https://aievidencehub.org/lib)), research analysis (https://doi.org/10.5281/zenodo.25529719), and underlying coded dataset ([https://doi.org/10.5281/zenodo.25529319](https://doi.org/10.5281/zenodo.25529319)) and research materials ([https://doi.org/10.5281/zenodo.24168291](https://doi.org/10.5281/zenodo.24168291)). Feedback is welcome at [https://www.learningdatainsights.com/contact-us](https://www.learningdatainsights.com/contact-us).

This document outlines different aspects of Automatic Item Generation quality and provides quantitative and qualitative examples of each category to assist raters in the coding process.

---

## 1. Difficulty

In educational measurement, difficulty relates to how challenging a task is for a specific target student population. When AI generates content, it often struggles with "calibrating" this nuance accurately without explicit constraints.

| **Quantitative Examples** | **Qualitative Examples** |
|---|---|
| • Students pilot the items and their number correct out of total is presented (Classical Test Theory P-value)<br>• Predicted difficulty parameter for the IRT model<br>• Alignment with *grade appropriate* standards | • Examinees’ perceived difficulty of the item<br>• Expert/educator perceptions of item difficulty<br>• Appropriate difficulty for the target examinee population is assessed by a human rater<br>• Perceived question complexity<br>• Plausibility of distractors, as rated by a human |

## 2a . Validity

Validity refers to whether the generated material actually measures or teaches what it claims to measure or teach (alignment to constructs and standards).

| **Quantitative Examples** | **Qualitative Examples** |
|---|---|
| • Alignment with content standards<br>• Measures of agreement between a gold standard (human) and the machine generated content - based in existing CS methods for machine evaluation<br>&emsp;◦ F1 score<br>&emsp;◦ QWK<br>&emsp;◦ AUROC<br>&emsp;◦ Accuracy<br>• Correlation between existing student scores for human-generated items and machine generated items<br>&emsp;◦ Item score comparison between H and M generated items | • Examinees’ perceived relevance of the item to the intended construct/content<br>• Expert/educator perceptions of item relevance to the construct<br>• Perceived representativeness of the content<br>• Perceived construct validity<br>• Member checking/Delphi studies of content |

## 2b. Usability

Usability focuses on how easily a teacher or student can interact with, implement, or adapt the generated content. This includes formatting, clarity of instructions, and systemic integration.

| **Quantitative Examples** | **Qualitative Examples** |
|---|---|
| • Process data<br>&emsp;◦ Clickstream/engagement data<br>&emsp;◦ Reaction time data<br>• Completion of whole test/content<br>• Scores on the test in comparison with scores on an non-AI generated test | • Examinees’ perceived usability of items<br>• Perceived accessibility for examinees by examinees or experts<br>• 504 or other accessibility checks<br>• Perceived distractor effectiveness<br>• Perceived similarity of items to human-generated items |

## 2c. Quality

Quality is a broad dimension encompassing factual accuracy, pedagogical soundness, logical flow, and the absence of AI "hallucinations" or logical contradictions.

| **Quantitative Examples** | **Qualitative Examples** |
|---|---|
| • Percent of items that do not have enough information<br>• Number of distractors that are not usable<br>• Number of generated items that have duplicate content<br>• Number of items with false/hallucinated information<br>• Generated item only has one correct answer<br>• Proportion of items with good suggested distractors<br>• Number of items with multiple potential correct answers<br>• Number of items that are identical to existing items | • Examinees’ perceived quality of the test<br>• Expert analysis of quality of test/content<br>• Student perception of question clarity<br>• Clarity of question stem<br>• Plausibility rating of distractors |

## 3. Linguistic Complexity

This measures the language load of the material. For specialized student populations, such as newcomer English Language Learners (ELLs) or Students with Interrupted Formal Education (SIFE), the linguistic complexity must be carefully controlled so language proficiency doesn't become a barrier to demonstrating content knowledge. This also considers the cultural biases that can occur with the way we present content.

| **Quantitative Examples** | **Qualitative Examples** |
|---|---|
| • BLEU<br>• ROUGE<br>• BERT family of analysis<br>• Flesch-Kincaid Reading Level<br>• Grade level<br>• Sentence complexity<br>• Dale-Chall Score<br>• Counting the number of vocabulary words<br>• Counting the number of sentences<br>• Lexile Level | • Examinees’ perceived readability/ accessibility of the text<br>• Expert perceived scoring of the readability for the text<br>• Perceived alignment with grade-level reading level of the generated items |
