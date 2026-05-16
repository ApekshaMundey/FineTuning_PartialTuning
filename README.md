# Partial Fine-Tuning using BERT for Sentiment Analysis

## Project Overview

This project demonstrates:

Partial Fine-Tuning using BERT for a Sentiment Analysis task.

The goal of the project is to understand how pretrained transformer models can be partially adapted for downstream NLP tasks while preserving most of their pretrained language knowledge.

The model predicts whether a movie review is:

Positive
Negative

using:

pretrained BERT
selectively trainable transformer layers
a trainable classification head

---

## Objective of the Project

The primary objective of this project is to understand:

- transfer learning in transformers
- selective layer training
- contextual embeddings
- CLS token representation
- transformer adaptation
- gradient-based learning in partial fine-tuning

This project serves as the next step after:

Feature Extraction Fine-Tuning and introduces controlled adaptation of transformer layers.

---

## Difference Between Feature Extraction and Partial Fine-Tuning

In feature extraction:

all BERT layers are frozen
BERT acts only as a feature generator
only classifier weights are trained

Workflow:

Frozen BERT
     ↓
Sentence Embedding
     ↓
Classifier

In partial fine-tuning:

lower BERT layers remain frozen
upper BERT layers are trainable
classifier layer is trainable

Workflow:

Frozen Lower Layers
        ↓
Trainable Upper Layers
        ↓
Classifier

This allows the transformer to slightly adapt its language understanding for the target task.

### Why Partial Fine-Tuning?

Transformers learn different levels of knowledge across layers.

Lower layers usually learn:

- grammar
- syntax
- basic language patterns

Upper layers learn:

- semantics
- task-specific context
- high-level reasoning

Partial fine-tuning keeps foundational language understanding stable while allowing higher layers to specialize for sentiment analysis.

---

## Project Workflow

Complete workflow of the project:

Input Review
      ↓
Tokenization
      ↓
BERT Embeddings
      ↓
Frozen Transformer Layers
      ↓
Trainable Transformer Layers
      ↓
CLS Embedding
      ↓
Classifier
      ↓
Sentiment Prediction

### Step 1 — Dataset Preparation

A small movie review dataset is created containing:

review text
sentiment labels

Each sentence is assigned:

Positive sentiment
Negative sentiment

Example:

“I love this movie” → Positive
“Worst movie ever” → Negative

The dataset is intentionally small to focus on understanding the transformer fine-tuning process.

### Step 2 — Tokenization

Transformers cannot process raw text directly.

The tokenizer converts: text → tokens → token IDs

BERT tokenizer also adds special tokens:

[CLS] → sentence representation token
[SEP] → separator token

Example:

[CLS] i love this movie [SEP]

Each token is converted into numerical IDs before entering the transformer.

### Step 3 — Passing Data into BERT

The tokenized sentence is passed into pretrained BERT.

Inside BERT:

- token embeddings are generated
- positional information is added
- self-attention mechanisms process contextual relationships
- transformer encoder layers build contextual understanding

Each token receives:

a contextual embedding meaning its representation depends on surrounding words.

### Step 4 — Understanding Contextual Learning

Unlike traditional embeddings, BERT embeddings change depending on context.

Example:

bank

in:

“river bank”
“bank account”

gets different embeddings because surrounding context differs.

This contextual learning is one of the most powerful aspects of transformers.

### Step 5 — Understanding the CLS Token

BERT adds a special token:

[CLS]

at the beginning of every sentence.

During self-attention CLS interacts with all words and gathers sentence-level information

After processing, CLS becomes a numerical representation of the entire sentence

This vector captures:

semantics
emotion
contextual meaning

The CLS embedding is used for sentiment classification.

### Step 6 — Freezing Lower BERT Layers

All BERT layers are initially frozen.

Then:

only the last few transformer layers are unfrozen
lower layers remain frozen

Frozen layers preserve:

grammar understanding
general language knowledge

Trainable upper layers adapt to movie review sentiment patterns

### Step 7 — Trainable Classification Layer

A classification layer is added after BERT.

Its role:

receive CLS embedding
predict Positive or Negative sentiment

This classifier learns task-specific decision boundaries based on BERT embeddings.

### Step 8 — Understanding Loss Function

The model prediction is compared with the actual sentiment label.

Loss measures: How incorrect the prediction is

Higher loss: Poor predictions

Lower loss: Better predictions

The goal of training is to minimize loss over time

### Step 9 — Understanding the Optimizer

The optimizer updates trainable parameters using gradients.

In this project:

upper BERT layers are updated
classifier weights are updated
lower frozen layers remain unchanged

The optimizer gradually improves prediction quality during training.

### Step 10 — Training Process

During each training epoch:

- reviews are passed through BERT
- contextual embeddings are generated
- CLS embedding is extracted
- classifier predicts sentiment
- loss is calculated
- gradients are computed
- optimizer updates trainable weights

Over multiple epochs:

upper transformer layers specialize
sentence embeddings improve
classifier accuracy increases

---

## Training Results

Partial Fine-Tuning Loss Progression
Epoch 1, Loss: 0.2822
Epoch 2, Loss: 0.2446
Epoch 3, Loss: 0.2090
...
Epoch 30, Loss: 0.0029

Feature Extraction Loss Progression
Epoch 1, Loss: 0.1695
Epoch 2, Loss: 0.1633
Epoch 3, Loss: 0.1573
...
Epoch 30, Loss: 0.0714

**Observations**
Feature extraction:

improved slowly
classifier learned while BERT remained fixed

Partial fine-tuning:

reduced loss much faster
transformer itself adapted to sentiment patterns

This demonstrates that allowing upper transformer layers to learn improves specialization

---

## Test Case Results

I really loved this film ---> Positive

This was the worst movie ever ---> Negative

The story line was not at all unique ---> Negative

The directions and visuals were fabulous ---> Positive

Absolutely boring experience ---> Positive

One of the best movies I have watched ---> Positive

While praised for the on-screen chemistry of Vijay Deverakonda and Mrunal Thakur, many viewers found the second half disappointing and the plot similar to television serials. ---> Negative

**Analysis of Predictions**

The model successfully understood:

positive emotional language
negative sentiment expressions
contextual movie-review semantics

One interesting prediction:

Absolutely boring experience ---> Positive

This indicates:

- small dataset limitations
- possible overfitting
- insufficient negative examples

This demonstrates an important real-world challenge in NLP systems that model quality depends heavily on dataset quality and diversity

---

## Key Concepts Learned

This project demonstrates:

- transfer learning
- contextual embeddings
- transformer adaptation
- selective layer freezing
- CLS token representation
- partial fine-tuning
- gradient flow
- optimizers
- sentiment classification
- transformer specialization

### Important Learning Outcome

The most important understanding from this project is:

Lower transformer layers preserve general language understanding,
while upper transformer layers adapt to the target task.

This is the core idea behind **Partial Fine-Tuning**

---

## Future Improvements

Possible extensions:

- larger IMDb datasets
- full BERT fine-tuning
- LoRA fine-tuning
- QLoRA optimization
- instruction tuning
- emotion classification
- explainability using LIME
- transformer-based chatbots
- multilingual sentiment analysis

---

## Conclusion

This project demonstrates how pretrained transformer models can be partially adapted for downstream NLP tasks using selective layer training.

Partial fine-tuning provides:

- better adaptability than feature extraction
- lower computational cost than full fine-tuning
- improved task specialization

and serves as an important bridge toward:

- advanced LLM fine-tuning
- PEFT methods
- LoRA
- instruction tuning
- modern Generative AI workflows.