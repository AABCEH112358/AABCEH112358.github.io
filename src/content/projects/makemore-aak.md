---
title: 'Language Models From Scratch'
summary: 'Jupyter notebooks that implement character-level language models step by step — from bigrams and a scalar autograd engine to a multi-layer perceptron with embeddings.'
tags: ['Python', 'Machine Learning', 'Autograd', 'Jupyter']
year: 2026
featured: false
order: 5
repo: 'https://github.com/AABCEH112358/makemore_aak'
status: 'Learning project'
---

A hands-on project to understand how neural language models actually work by building them from scratch rather than calling a framework.

## What is inside

- **Bigram models** — counting-based character prediction as a baseline, trained on a dataset of names.
- **Autograd from scratch** — a scalar-valued automatic differentiation engine and neural-network library (`micrograd`), with a notebook that trains a small MLP on a binary classification task.
- **MLP language model** — a multi-layer perceptron with character embeddings, hidden layers, and a softmax output, trained with mini-batch gradient descent and tracked through train/validation loss.
- **Experiments** — iterations on architecture, learning-rate schedules, and sampling temperature, including a careful bugram/MLP remake for comparison.

The notebooks focus on intuition: every forward pass, backward pass, and parameter update is visible in plain Python and NumPy-style tensor code.
