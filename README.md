## Commonsense Reasoning with Knowledge Graphs and Language Models

Comparative study of zero-shot and COMET-style fine-tuned language models for commonsense reasoning on ATOMIC2019 and ATOMIC2020.

## 1. Project Overview

This project investigates whether knowledge-graph-based fine-tuning through the COMET framework continues to provide measurable benefits when applied to modern instruction-tuned language models.

The study compares zero-shot language models against COMET-style fine-tuned models on commonsense knowledge generation using the ATOMIC2019 and ATOMIC2020 datasets.

The primary objective is not simply to determine which model achieves the highest score, but to evaluate whether the COMET-style framework and knowledge-graph fine-tuning provide additional value beyond zero-shot language model capabilities.

## 2. Research Question

> Does COMET-style knowledge-graph fine-tuning still improve commonsense reasoning performance compared with zero-shot language models?

The experiments investigate this question by comparing:

- Zero-shot BART-base
- COMET-style fine-tuned BART-base
- Zero-shot Flan-T5-base
- COMET-style fine-tuned Flan-T5-base

Experiments were conducted separately on ATOMIC2019 and ATOMIC2020.

## 3. Datasets

### ATOMIC2019

ATOMIC2019 is a commonsense knowledge graph containing everyday if-then relationships describing events, intentions, reactions, and other commonsense interactions.

### ATOMIC2020

ATOMIC2020 extends the commonsense reasoning framework with a substantially larger and more diverse set of commonsense relations and event descriptions.

The datasets were cleaned and prepared for the experimental pipeline before training and evaluation.

## 4. Models

### 4.1 Zero-Shot Models

The following pretrained language models were evaluated without task-specific fine-tuning:

- BART-base
- Flan-T5-base

These models serve as the zero-shot baselines.

### 4.2 COMET-Style Fine-Tuned Models

The same model architectures were fine-tuned using the COMET-style formulation, where:

- An event is provided as the input.
- A commonsense relation is specified.
- The model generates the corresponding commonsense inference.

This allows a direct comparison between general pretrained language-model capabilities and knowledge-graph-informed fine-tuning.

## 5. Methodology

The overall experimental pipeline consisted of:

1. Dataset preparation and cleaning
2. Conversion of ATOMIC knowledge graph triples into model-compatible input-output pairs
3. Zero-shot inference using pretrained models
4. COMET-style fine-tuning on ATOMIC data
5. Generation of commonsense inferences
6. Evaluation against reference generations
7. Comparison between zero-shot and fine-tuned settings

Experiments were performed independently for ATOMIC2019 and ATOMIC2020.

## 6. Experimental Comparison

The central comparison was:

| Setting | Model | Training |
|---|---|---|
| Zero-shot | BART-base | None |
| COMET-style | BART-base | ATOMIC |
| Zero-shot | Flan-T5-base | None |
| COMET-style | Flan-T5-base | ATOMIC |

The comparison focuses on whether the COMET-style framework provides a consistent improvement over zero-shot generation.

## 7. Evaluation Metrics

The generated commonsense inferences were evaluated using automatic generation and semantic similarity metrics, including:

- BLEU
- ROUGE-L
- METEOR
- BERTScore

These metrics provide complementary views of lexical overlap, generation quality, and semantic similarity.

## 8. Results

For the ATOMIC2020 experiments, the COMET-style fine-tuned Flan-T5 model achieved:

- BLEU-1: 0.20
- ROUGE-L: 0.23
- BERTScore: 0.60

The experiments demonstrated measurable improvements from knowledge-graph fine-tuning compared with the corresponding zero-shot setting.

## 9. Key Finding

The main finding of this project is that pretrained/instruction-tuned language models can benefit from structured commonsense knowledge-graph fine-tuning.

Rather than treating the experiment as a simple model-vs-model comparison, the study evaluates whether the COMET-style framework remains useful when applied to a newer instruction-tuned architecture such as Flan-T5.

The results provide evidence that structured knowledge-graph fine-tuning can still improve commonsense generation performance over zero-shot inference.

## 10. Repository Structure

```text
Commonsense-Reasoning-with-Knowledge-Graphs-and-Language-Models/
│
├── notebooks/
│   ├── Bart_base_2019_training.ipynb
│   ├── FlanT5_base_training.ipynb
│   ├── Results_FlanT5_base.ipynb
│   └── ConceptNet_5_5.ipynb
│
├── results/
│   ├── comet_bart_results.csv
│   ├── comet_flant5_atomic2020_predictions.csv
│   ├── flant5_atomic2020_internal_evaluation.csv
│   └── zeroshot_flant5_atomic2020_predictions.csv
│
├── docs/
│   ├── PROJECT_REPORT.pdf
│   └── commonsense_reasoning.pptx
│
└── README.md
