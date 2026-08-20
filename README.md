# my_learning

A structured log of reproducing foundational and advanced AI/ML papers from scratch — building research skills (reading papers, translating math to code, debugging, ablations) as part of my path toward becoming an AI researcher.

Each folder contains a from-scratch (or near-scratch) implementation of a paper's core idea, run at small scale (e.g. MNIST/CIFAR-10/small corpora instead of the paper's original compute budget), with a writeup of what was built, what broke, and what was learned.

## How this repo works

- Papers are grouped into five stages, roughly beginner → advanced.
- Each paper folder has: `README.md` (summary/results/notes), a notebook or `train.py` + `model.py`, a `results/` folder for plots/samples, and `requirements.txt`.
- Status legend: 🔲 Not started · 🟡 In progress · ✅ Done

## Progress

### 01 — Foundations
| # | Paper | Status | Notes |
|---|-------|--------|-------|
| 01 | [Linear/Logistic Regression from Scratch](01-foundations/01-linear-regression) | 🔲 | |
| 02 | [Perceptron (Rosenblatt, 1958)](01-foundations/02-perceptron) | 🔲 | |
| 03 | [K-Means Clustering](01-foundations/03-kmeans) | 🔲 | |
| 04 | [Naive Bayes Text Classifier](01-foundations/04-naive-bayes) | 🔲 | |
| 05 | [Decision Tree / Random Forest](01-foundations/05-decision-tree) | 🔲 | |

### 02 — Neural Net Foundations
| # | Paper | Status | Notes |
|---|-------|--------|-------|
| 06 | [MLP + Backprop from Scratch](02-neural-nets/06-mlp-backprop) | 🔲 | |
| 07 | [LeNet-5 (LeCun et al., 1998)](02-neural-nets/07-lenet5) | 🔲 | |
| 08 | [Word2Vec (Mikolov et al., 2013)](02-neural-nets/08-word2vec) | 🔲 | |
| 09 | [AlexNet (Krizhevsky et al., 2012)](02-neural-nets/09-alexnet) | 🔲 | |

### 03 — Intermediate
| # | Paper | Status | Notes |
|---|-------|--------|-------|
| 10 | [ResNet (He et al., 2015)](03-intermediate/10-resnet) | 🔲 | |
| 11 | [Seq2Seq with Attention (Bahdanau et al., 2014)](03-intermediate/11-seq2seq-attention) | 🔲 | |
| 12 | [GAN (Goodfellow et al., 2014)](03-intermediate/12-gan) | 🔲 | |
| 13 | [VAE (Kingma & Welling, 2013)](03-intermediate/13-vae) | 🔲 | |
| 14 | [DQN (Mnih et al., 2015)](03-intermediate/14-dqn) | 🔲 | |

### 04 — Advanced
| # | Paper | Status | Notes |
|---|-------|--------|-------|
| 15 | [Transformer (Vaswani et al., 2017)](04-advanced/15-transformer) | 🔲 | |
| 16 | [BERT (Devlin et al., 2018)](04-advanced/16-bert) | 🔲 | |
| 17 | [GPT-2 (Radford et al., 2019)](04-advanced/17-gpt2) | 🔲 | |
| 18 | [DDPM (Ho et al., 2020)](04-advanced/18-diffusion-ddpm) | 🔲 | |
| 19 | [PPO (Schulman et al., 2017)](04-advanced/19-ppo) | 🔲 | |

### 05 — Frontier
| # | Paper | Status | Notes |
|---|-------|--------|-------|
| 20 | [AlphaZero-style Self-Play](05-frontier/20-alphazero-lite) | 🔲 | |
| 21 | [CLIP (Radford et al., 2021)](05-frontier/21-clip) | 🔲 | |
| 22 | [LoRA (Hu et al., 2021)](05-frontier/22-lora) | 🔲 | |

## Approach

1. Read the paper first.
2. Attempt implementation from the method section alone, at small scale.
3. Compare against a reference implementation to check understanding — not to copy-paste.
4. Fill in the folder's `README.md`: summary, what was built, results, what broke/what I learned.
5. Update status in this table.
