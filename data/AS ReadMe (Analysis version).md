ReadMe

The dataset contains coding of papers examining GenAI usage for the purpose of automated scoring in education. Each row represents a unique research question addressed in a paper. A paper can have multiple research questions evaluating GenAI usage in educational contexts. Features can be classified into 5 categories: study information, study design, fairness evaluation, research question design, and evaluation methods. Due to the varying designs of the studies, some features may not be applicable, measured, or reported. Missing values are represented by empty cells or N/A. In the evaluation methods section, some metric columns may not have values even though they are reported in the paper because the values are not comparable across studies e.g., average rating values. Some features, consisting of only text entries and indicated by \*,  are intended to provide additional information and usage of those features in their current form for analyses is not recommended. 

Study information

* PaperID: Unique paper identifier  
* ResearchQuestionID: Unique research question identifier  
* URL\*: Web reference to access the paper  
* PublicationDate: Year when the research paper was published or made publicly available  
* Publication Type: Type of publication  
  * 1 \= Conference Paper  
  * 2 \= Journal  
  * 3 \= Pre-Print  
  * 4 \= Company Report  
  * 5 \= Presentation  
  * 6 \= Other  
    

Study design

* EdSegmentAll: evaluated usage for all education segments (general purpose)  
  * 1 \= yes  
* EdSegmentK12: evaluated usage for K-12 education  
  * 1 \= yes  
* EdSegmentHigher: evaluated usage for higher education  
  * 1 \= yes  
* EdSegmentPro: evaluated usage for professional education  
  * 1 \= yes  
* EdSegmentInformal: evaluated usage for informal learning  
  * 1 \= yes  
* EdSegmentOther: evaluated usage for other types of learning than the ones listed  
  * 1 \= yes  
* EdContentSA: evaluated usage for automated scoring of short answer or essays  
  * 1 \= yes  
* EdContentSE: evaluated usage for automated scoring of scientific explanations  
  * 1 \= yes  
* EdContentME: evaluated usage for automated scoring of mathematical explanations  
  * 1 \= yes  
* EdContentMP: evaluated usage for automated scoring of math problems  
  * 1 \= yes  
* EdContentSEL: evaluated usage for automated scoring of SEL/durable skills  
  * 1 \= yes  
* EdContentFA: evaluated usage for automated scoring of formative assessments  
  * 1 \= yes  
* EdContentLA: evaluated usage for automated scoring of language assessments  
  * 1 \= yes  
* EdContentStdA: evaluated usage for automated scoring of standardized assessments  
  * 1 \= yes  
* EdContentOther: evaluated usage for automated scoring of other types of education content than the ones listed  
  * 1 \= yes  
* AI Innovation: How does the study characterize AI’s influence?  
  * 1 \= Efficiency & Optimization: The study evaluates AI systems that speed up or simplify established assessment practices without changing what is measured. The emphasis is on faster processes, lower cost, and more consistent scoring.  
  * 2 \= Extension & Expansion: The study evaluates AI systems that make it possible to measure skills or behaviors that were previously difficult to capture. The work focuses on expanding what can be assessed through new data sources or modalities.  
  * 3 \= Transformation & Paradigm Shift: The study evaluates AI systems that reimagine the structure and purpose of assessment. Measurement becomes continuous, embedded in learning, and tailored to individual learners rather than limited to standalone testing events.

Fairness evaluation

* Bias/Fairness acknowledged: Was the issue of fairness or bias of the model(s) mentioned?  
  * 1 \= yes  
  * 0 \= no  
* BFAlgorithmic: the issue of algorithmic bias was acknowledged  
  * 1 \= yes  
* BFSampling: the issue of sampling/representation bias was acknowledged  
  * 1 \= yes  
* BFLinguistic: the issue of linguistic expansion was acknowledged  
  * 1 \= yes  
* BFNeurodivergent: the issue of neurodivergent expansion was acknowledged  
  * 1 \= yes  
* BFOtherPop: the issue of expansion for other specific populations was acknowledged  
  * 1 \= yes  
* BFOther: the issue of other types of bias/fairness than the ones listed was acknowledged  
  * 1 \= yes  
* Bias / Fairness addressed: If the acknowledged issue of fairness or bias was evaluated, was bias/fairness addressed (no longer an issue)?  
  * 1 \= yes  
  * 0 \= no

Research Question Design	

* RQ\*: research question addressed in the study using the models  
* TestedModelNum: Total number of models tested  
* TestedLLMs\*: List of LLM models and versions tested  
* TestedModelList\*: List of models tested and key techniques which distinguish them from each other (e.g., prompting technique, parameter combinations)  
* TestedGPT: tested a GPT model  
  * 1 \= yes  
* TestedLlama: tested a Llama model  
  * 1 \= yes  
* TestedGemini: tested a Gemini model  
  * 1 \= yes  
* TestedMistral: tested a Mistral model  
  * 1 \= yes  
* TestedClaude: tested a Claude model  
  * 1 \= yes  
* TestedDeepseek: tested a Deepseek model  
  * 1 \= yes  
* TestedQwen: tested a Qwen model  
  * 1 \= yes  
* TestedBERT: tested a BERT model  
  * 1 \= yes  
* TestedT5: tested a T5 model  
  * 1 \= yes  
* TestedGemma: tested a Gemma model  
  * 1 \= yes  
* TestedOther: tested a model from a different type than the ones listed  
  * 1 \= yes  
* TestedEnsemble: tested an ensemble of models   
  * 1 \= yes  
* TestedUnknown: tested a model with an unknown type  
  * 1 \= yes  
* BaselineNum: Total number of baselines tested  
* BaselineList\*: List of baselines compared with the tested models  
* BaselineHuman: tested models compared with human scoring  
  * 1 \= yes  
* BaselineGPT: tested models compared with a GPT model  
  * 1 \= yes  
* BaselineLlama: tested models compared with a Llama model  
  * 1 \= yes  
* BaselineGemini: tested models compared with a Gemini model  
  * 1 \= yes  
* BaselineMistral: tested models compared with a Mistral model  
  * 1 \= yes  
* BaselineClaude: tested models compared with a Claude model  
  * 1 \= yes  
* BaselineDeepseek: tested models compared with a Deepseek model  
  * 1 \= yes  
* BaselineQwen: tested models compared with a Qwen model  
  * 1 \= yes  
* BaselineBERT: tested models compared with a BERT model  
  * 1 \= yes  
* BaselineT5: tested models compared with a T5 model  
  * 1 \= yes  
* BaselineGemma: tested models compared with a Gemma model  
  * 1 \= yes  
* BaselineEnsemble: tested models compared with an ensemble of models  
  * 1 \= yes  
* BaselineOther: tested models compared with a baseline of a different type than the ones listed  
  * 1 \= yes  
* PromptingZeroShot: zero-shot prompting is used  
  * 1 \= yes  
* PromptingFewShot: few-shot prompting is used  
  * 1 \= yes  
* PromptingCOT: chain of thought prompting is used  
  * 1 \= yes  
* PromptingSC: self-consistency prompting is used  
  * 1 \= yes  
* PromptingOther: other type of prompting than the ones listed is used  
  * 1 \= yes  
* PromptingUnknown: prompting method is unstated  
  * 1 \= yes  
* Specific prompt reported: Was the specific prompt reported?  
  * 1 \= yes  
  * 0 \= no  
* TrainSourceSSR: model trained on scored student responses  
  * 1 \= yes  
* TrainSourceUSR: model trained on unscored student responses  
  * 1 \= yes  
* TrainSourceTR: model trained on teacher/tutor responses  
  * 1 \= yes  
* TrainSourceEM: model trained on educational materials  
  * 1 \= yes  
* TrainSourceSD: model trained on synthetic data  
  * 1 \= yes  
* TrainSourceOther: model tested on other type of information than the ones listed  
  * 1 \= yes  
* TestSourceSSR: model tested on scored student responses  
  * 1 \= yes  
* TestSourceUSR: model tested on unscored student responses  
  * 1 \= yes  
* TestSourceTR: model tested on teacher/tutor responses  
  * 1 \= yes  
* TestSourceEM: model tested on educational materials  
  * 1 \= yes  
* TestSourceSD: model tested on synthetic data  
  * 1 \= yes  
* TestSourceOther: model tested on other type of information than the ones listed  
  * 1 \= yes

Evaluation methods

* Metric\*: Metric used to evaluate model’s performance  
* MetricType: Type of metric  
  * 1 \= Exact Agreement(Accuracy)  
  * 2 \= Precision  
  * 3 \= Recall  
  * 4 \= F0.5  
  * 5 \= F1 (Standard)  
  * 6 \= F1 (Macro-averaged)  
  * 7 \= F1 (Weighted-averaged)  
  * 8 \= AUROC  
  * 9 \= Kappa (Cohen's)  
  * 10 \= Kappa (Linear weighted)  
  * 11 \= Kappa (Quadratic weighted)  
  * 12 \= Krippendorff's alpha  
  * 13 \= ICC  
  * 14 \= Spearman's rho  
  * 15 \= Pearson's r  
  * 16 \= GLEU  
  * 17 \= BLEU  
  * 18 \= ROUGE  
  * 19 \= Root mean square error  
  * 20 \= Standardized mean difference  
  * 21 \= Other  
* MetricTruthHuman: human scores are the truth source when calculating the metric  
  * 1 \= yes  
* MetricTruthModel: model scores are the truth source when calculating the metric  
  * 1 \= yes  
* MetricTruthStd: standardized scores are the truth source when calculating the metric  
  * 1 \= yes  
* MetricTruthOther: truth source is scoring from a different source than then ones listed when calculating the metric  
  * 1 \= yes  
* MetricMinModel\*: the model with the worst performance on the metric   
* MetricMinGPT: the model with the worst performance on the metric was a GPT model  
  * 1 \= yes  
* MetricMinLlama: the model with the worst performance on the metric was a Llama model  
  * 1 \= yes  
* MetricMinGemini: the model with the worst performance on the metric was a Gemini model  
  * 1 \= yes  
* MetricMinMistral: the model with the worst performance on the metric was a Mistral model  
  * 1 \= yes  
* MetricMinClaude: the model with the worst performance on the metric was a Claude model  
  * 1 \= yes  
* MetricMinDeepseek: the model with the worst performance on the metric was a Deepseek model  
  * 1 \= yes  
* MetricMinQwen: the model with the worst performance on the metric was a Qwen model  
  * 1 \= yes  
* MetricMinBERT: the model with the worst performance on the metric was a BERT model  
  * 1 \= yes  
* MetricMinT5: the model with the worst performance on the metric was a T5 model  
  * 1 \= yes  
* MetricMinGemma: the model with the worst performance on the metric was a Gemma model  
  * 1 \= yes  
* MetricMinOther: the model with the worst performance on the metric was a model from a different type from the ones listed  
  * 1 \= yes  
* MetricMinEnsemble: the model with the worst performance on the metric was an ensemble of models   
  * 1 \= yes  
* MetricMinUnknown: the model with the worst performance on the metric was a model with an unknown type  
  * 1 \= yes  
* MetricMinValue: value for the metric of the worst performing model  
* MetricMaxModel\*: the model with the best performance on the metric   
* MetricMaxGPT: the model with the best performance on the metric was a GPT model  
  * 1 \= yes  
* MetricMaxLlama: the model with the best performance on the metric was a Llama model  
  * 1 \= yes  
* MetricMaxGemini: the model with the best performance on the metric was a Gemini model  
  * 1 \= yes  
* MetricMaxMistral: the model with the best performance on the metric was a Mistral model  
  * 1 \= yes  
* MetricMaxClaude: the model with the best performance on the metric was a Claude model  
  * 1 \= yes  
* MetricMaxDeepseek: the model with the best performance on the metric was a Deepseek model  
  * 1 \= yes  
* MetricMaxQwen: the model with the best performance on the metric was a Qwen model  
  * 1 \= yes  
* MetricMaxBERT: the model with the best performance on the metric was a BERT model  
  * 1 \= yes  
* MetricMaxT5: the model with the best performance on the metric was a T5 model  
  * 1 \= yes  
* MetricMaxGemma: the model with the best performance on the metric was a Gemma model  
  * 1 \= yes  
* MetricMaxOther: the model with the best performance on the metric was a model from a different type from the ones listed  
  * 1 \= yes  
* MetricMaxEnsemble: the model with the best performance on the metric was an ensemble of models   
  * 1 \= yes  
* MetricMaxUnknown: the model with the best performance on the metric was a model with an unknown type  
  * 1 \= yes  
* MetricMaxValue: value for the metric of the best performing model  
* MetricMinBaseline\*: the worst performing baseline on the metric   
* MetricMinBaselineHuman: the worst performing baseline on the metric was humans  
  * 1 \= yes  
* MetricMinBaselineGPT: the worst performing baseline on the metric was a GPT model  
  * 1 \= yes  
* MetricMinBaselineLlama: the worst performing baseline on the metric was a Llama model  
  * 1 \= yes  
* MetricMinBaselineGemini: the worst performing baseline on the metric was a Gemini model  
  * 1 \= yes  
* MetricMinBaselineMistral: the worst performing baseline on the metric was a Mistral model  
  * 1 \= yes  
* MetricMinBaselineClaude: the worst performing baseline on the metric was a Claude model  
  * 1 \= yes  
* MetricMinBaselineDeepseek: the worst performing baseline on the metric was a Deepseek model  
  * 1 \= yes  
* MetricMinBaselineQwen: the worst performing baseline on the metric was a Qwen model  
  * 1 \= yes  
* MetricMinBaselineBERT: the worst performing baseline on the metric was a BERT model  
  * 1 \= yes  
* MetricMinBaselineT5: the worst performing baseline on the metric was a T5 model  
  * 1 \= yes  
* MetricMinBaselineGemma: the worst performing baseline on the metric was a Gemma model  
  * 1 \= yes  
* MetricMinBaselineOther: the worst performing baseline on the metric was a model from a different type from the ones listed  
  * 1 \= yes  
* MetricMinBaselineEnsemble: the worst performing baseline on the metric was an ensemble of models   
  * 1 \= yes  
* MetricMinBaselineUnknown: the worst performing baseline on the metric was a model with an unknown type  
  * 1 \= yes  
* MetricMinBaselineValue: value for the metric of the worst performing baseline  
* MetricMinBaselineDifference: difference in the values between the best performing tested model and the worst performing baseline for the metric  
* MetricMinBaselineSignificant: is the difference between the best performing tested model and the worst performing baseline statistically significant  
  * 1 \= Yes, statistically significant  
  * 2 \= No, not statistically significant  
  * 3 \= No statistical test  
* MetricMaxBaseline\*: the best performing baseline on the metric   
* MetricMaxBaselineHuman: the best performing baseline on the metric was humans  
  * 1 \= yes  
* MetricMaxBaselineGPT: the best performing baseline on the metric was a GPT model  
  * 1 \= yes  
* MetricMaxBaselineLlama: the best performing baseline on the metric was a Llama model  
  * 1 \= yes  
* MetricMaxBaselineGemini: the best performing baseline on the metric was a Gemini model  
  * 1 \= yes  
* MetricMaxBaselineMistral: the best performing baseline on the metric was a Mistral model  
  * 1 \= yes  
* MetricMaxBaselineClaude: the best performing baseline on the metric was a Claude model  
  * 1 \= yes  
* MetricMaxBaselineDeepseek: the best performing baseline on the metric was a Deepseek model  
  * 1 \= yes  
* MetricMaxBaselineQwen: the best performing baseline on the metric was a Qwen model  
  * 1 \= yes  
* MetricMaxBaselineBERT: the best performing baseline on the metric was a BERT model  
  * 1 \= yes  
* MetricMaxBaselineT5: the best performing baseline on the metric was a T5 model  
  * 1 \= yes  
* MetricMaxBaselineGemma: the best performing baseline on the metric was a Gemma model  
  * 1 \= yes  
* MetricMaxBaselineOther: the best performing baseline on the metric was a model from a different type from the ones listed  
  * 1 \= yes  
* MetricMaxBaselineEnsemble: the best performing baseline on the metric was an ensemble of models   
  * 1 \= yes  
* MetricMaxBaselineUnknown: the best performing baseline on the metric was a model with an unknown type  
  * 1 \= yes  
* MetricMaxBaselineValue: value for the metric of the best performing baseline  
* MetricMaxBaselineDifference: difference in the values between the best performing tested model and the best performing baseline for the metric  
* MetricMaxBaselineSignificant: is the difference between the best performing tested model and the best performing baseline statistically significant  
  * 1 \= Yes, statistically significant  
  * 2 \= No, not statistically significant  
  * 3 \= No statistical test  
* MetricAddEvalNotes\*: Notes about additional evaluation methods or comparisons for the metric

