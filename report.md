---
title: Homework 4 -- SLM Fine-tuning
author: Vladyslav Danylyshyn
course: Artificial Intelligence · UCU
date: 2026-11-12
---

## Methodology
### Dataset
The dataset is composed of ukrainian mathematical national test. All outputs should be numbers as fraction, integer or
floating point. The dataset was divided into training and validation (20% from initial train) subsets using a 
stratified split by mathematical skill with a fixed random seed of 42. There is no any missing values in
datasets, so I can start the work.

### Models
As a baseline models I took `Gemma3-4B-Instruct` and `MamayLM-Gemma3-4B`. Each model have been launched with different 
prompting strategies: zero-shot (just answer with a number), chain-of-thoughts (do the task step by step), few-shot (just answer
with a number + some examples).

### Evaluation
I have evaluated model as Kaggle do: amount of correct answers divided by amount of all questions. By doing so, I get accuracy
of the model on dataset and it is easy to decide which model to use for fine-tuning.

## Results
| Prompting strategy | Gemma | MamayLM |
|---|---:|---:|
| Zero-shot | 71.24% | 69.93% |
| Chain-of-Thought | 77.78% | **78.76%** |
| Few-shot | 74.51% | 76.14% |

MamayLM + Chain-of-Thought gave me the best accuracy, so I proceed with this model.

### Model's errors
Models with different prompting strategies fail differently:
- models with zero-shot or few-shot fail in computation and response format
- models with chain-of-thoughts fail in:
  - intermediate calculation
  - response format
  - limit of output tokens

## Final model
As I said before, I chose `MamayLM-Gemma3-4B` as it has better accuracy over the dataset.
But the model itself needed further experiments to get the best result. The best approach is using program-of-thoughts, 
QLoRa fine-tuning and few-shot prompting strategy.

Program-of-thoughts is an approach of using LLM/SLM where the model generates the mathematical expression which includes
numbers and the operation to be done. Then, the Python executes is using CPU and returns the value to the model.

Also, I did fine-tuning with 4-bit QLoRa (with 3 epoch) and trained model to generate proper mathematical expressions
for further python processing. further processing in Python. To create the target expressions, I parsed the training 
dataset, replaced numbers with letter variables, and used hand-written rules to determine the operations for each problem.

And finally, I used dynamic few-shot prompting strategy for providing examples of how to compose the expression in similar tasks.

The final accuracy on validation dataset is 100%. After uploading to Kaggle, got the same 100%.

Link to HF: https://huggingface.co/Vladdddd23437/MamayLM-4B-PoT-SFT-Ukrainian-Math

### Fails
At the beginning, I fine-tuned MamayLM using QLoRa with Direct Preference Optimization: correct answers were used as 
preferred responses, while incorrect answers from typical_errors were used as rejected responses. But the model
achieved only 11.44% accuracy with zero-shot and 49.35% with chain-of-thought. A possible reason is that 
training examples contained final answers but no reasoning steps. Therefore, I switched to my final model.

## How to run 
First of all, copy .env.example to .env and pass your kaggle and HF API token. Then, create a venv and install dependencies 
```pip install -r requirements.txt```. Also, upload dataset into `data` folder.

If you want to run EDA and baseline models eval, run the `notebooks/homework.ipynb`.
If you want to run fine-tune and make PoT the MamayLM, run the `notebooks/fine_tuning_pot.ipynb`.
If you want to download already fine-tuned model from HF and create submission file, run the `notebooks/hf_inference.ipynb`.

## Conclusion

> The experiments showed that separating reasoning from numerical computation significantly improves
> mathematical problem-solving accuracy. Combining PoT, dynamic few-shot prompting and QLoRa produced the best results.
