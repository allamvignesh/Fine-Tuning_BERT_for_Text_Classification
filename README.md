# AML Project: Fine-Tuning BERT for Text Classification

## Project Members

- Sai Sravana Kumara Vignesh Allam (matriculation no. 6475854)
- Muhammad Uzair Baqir (matriculation no. 6455157)
- Diptanil Roy (matriculation no. 6454897)

## Project Overview
The aim of the project is to fine-tune a BERT foundation model for text classification on 20 Newsgroups Dataset. Next, the model is tested on custom dataset created by collecting data from subreddits related to labels in the dataset. Then, methods to calculate confidence scores were studied and implemented. Finally methods to predict null/other label rejection were studied and implemented.

## How to run

### Installation
1. Create Virtual Environment.
```
> python -m venv venv
> .\venv\Scripts\activate
```

2. Install dependencies.
```
> pip install -r requirements.txt
```

3. Run.
```
> jupyter notebook aml_major_project_notebook.ipynb
```

We implemented a custom fine-tuning framework for BERT, encapsulated in the BERTFineTuner class.

This class contains all the necessary components required to train, evaluate, save, and load a fine-tuned BERT model for text classification tasks.

After training, the following artifacts are stored inside the model/ directory:

* Fine-tuned BERT model weights

* Corresponding tokenizer

* Configuration files

This ensures the model can be reused without retraining.