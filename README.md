# MAP - Charting Student Math Misunderstandings

## Competition Description


> Students are often asked to explain their mathematical reasoning. These explanations provide rich insight into student thinking and often reveal underlying misconceptions (systematic incorrect ways of thinking).
> 
> For example, students often think 0.355 is larger than 0.8 because they incorrectly apply their knowledge of whole numbers to decimals, reasoning that 355 is greater than 8. Students develop a range of misconceptions in math, sometimes because they incorrectly apply prior knowledge to new content and sometimes because they are trying to make sense of new information but misunderstand it.
> 
> To read more about these definitions and framework, please see the linked report [here](https://the-learning-agency.com/news-press/ai-in-math-improving-error-identification-and-feedback/). This competition aims to explore such possibilities by encouraging participants to develop models that can distinguish between these types of conceptual errors in students’ responses, paving the way for improved feedback and better learning outcomes.
> 
> Tagging students’ explanations as containing potential misconceptions is valuable for diagnostic feedback but is time-consuming and challenging to scale. Misconceptions can be subtle, vary in specificity, and evolve as new patterns in student reasoning emerge. Initial efforts to use pre-trained language models have not been successful, likely due to the complexity of the mathematical content in the questions. Therefore, a more efficient and consistent approach is needed to streamline the tagging process and enhance the overall quality.
> 
> The MAP (Misconception Annotation Project) competition challenges you to develop a Natural Language Processing (NLP) model driven by Machine Learning (ML) that predicts students’ potential math misconceptions based on student explanations. The goal is to create a model that identifies potential math misconceptions that generalize across different problems. Your work could help improve the understanding and management of misconceptions, enhancing the educational experience for both students and teachers.

Source
[Kaggle Competition Overview](https://www.kaggle.com/competitions/map-charting-student-math-misunderstandings/overview)

## Target of this work

The goal of participating in this competition is to explore and get hands-on experience with the Hugging Face framework for fine-tuning language models. 

## Overview of the work

I have started with fine-tuning a relatively small language model (DeBERTa) for the baseline, before moving on to larger models ( Gemma 2). The fine-tuning of those models was done using quantization and low-rank adaptation techniques provided by the transformers library of Hugging Face. Fine-tuning was done on Kaggle GPUs.
For every iteration there is a notebook for fine-tuning the model/qlora and saving it. For the competition submission there is a inference notebook for each model, that loads the model and makes the inference predictions. Since the competition is a code competition, the inference notebooks were used for the submissions. 
The iterations have shown that the accuracy could be improved mainly by increasing the size of the fine-tuned models.

Notebooks:
- [V1 Deberta Inference](notebooks/V1_deberta_inference.ipynb)
- [V1 Deberta Fine-tuning](notebooks/V1_deberta_train.ipynb)
- [V2 Deberta Inference](notebooks/V2_deberta_inference.ipynb)
- [V2 Deberta Fine-tuning](notebooks/V2_deberta_train.ipynb)
- [V3 Gemma 2B Inference](notebooks/V3-gemma2-2b_inference.ipynb)
- [V3 Gemma 2B Fine-tuning](notebooks/V3-gemma2-2b_train.ipynb)
- [V4 Gemma 9B Inference](notebooks/V4-gemma2-9b_inference.ipynb)
- [V4 Gemma 9B Fine-tuning](notebooks/V4-gemma2-9b_train.ipynb)

