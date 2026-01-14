---
tags:
  - Notes
  - CS4740
---
# Introduction
**What is machine learning?**
- "the use and development of computer systems that are able to learn and adapt without following explicit instructions, by using algorithms and statistical models to analyze and draw inferences from patterns in data." — Oxford Languages
- Machine learning refers to information extraction methods that learn from data

**Types of machine learning**
- Supervised learning
- Unsupervised learning
- Reinforcement learning

One of the oldest and most popular collection used for machine learning was a collection for handwritten digit recognition. Useful in the financial (checks) and postal (zip codes) sectors and more.
## Supervised Learning
**Supervised learning** is an approximation function. It requires a function $y=f(x;\theta)$ with unknown parameters and a lot of data $\{ (x_{0},y_{0}),\dots,(x_{n},y_{n}) \}$.

What could the $f,x_i',y_{i}'$ be in solving the MNIST problem with supervised learning?
- $f$: a parameterized neural network
- $x_i'$: images of hand-written numbers
- $y_i'$: the value of the numbers
Other examples: face detection, spam detection, stock prediction, COVID forecasting, etc.

What could the $f,x_i',y_{i}'$ be in solving a cat image recognition problem with supervised learning?
- $f$: a parameterized neural network
- $x_i'$: images of cats and non-cats
- $y_i'$: the corresponding set of Boolean labels
Will a cat-only dataset be sufficient? Can one solve the same problem without using supervised learning?
## Unsupervised Learning
[Le, Quoc V. "Building high-level features using large scale unsupervised learning"](https://arxiv.org/abs/1112.6209)
- "We consider the problem of building high- level, class-specific feature detectors from only unlabeled data. For example, is it possible to learn a face detector using only unlabeled images?”
- “Experimental results ... confirm that it is indeed possible to build high-level features from unlabeled data. In particular, using a hold-out test set consisting of faces and distractors, we discover a feature that is highly selective for faces.”
Is it really recognizing **THE** cat? Is it recognizing a set of images of a small domesticated carnivorous mammal with soft fur, a short snout, a retractable claws? No, it's recognizing a **cluster**.

**Unsupervised learning** learns the structure of data _x_ (there isn't a _y_!)
Examples:
- Clustering: grouping similar objects
- Principal Component Analysis (PCA): identifying data correlations and important features
## Supervised vs Unsupervised
This bears asking the question: what is learning? Definition wise, it's "the acquisition of knowledge or skills through experience, study, or being taught", but is that all?

Take chess, for example
In the supervised approach, the $f, x_i', y_i'$ are
- $f$: a parameterized neural network
- $x_i'$: the sequence of previous moves
- $y_i'$: the corresponding next move
Done?
## Reinforced
A naively reinforced approach to chess would be
- Initialize a random policy $\pi(x; \theta)$
- Make a move or move by $\pi$
- Update $\theta$ to reward the good ones and penalize the bad ones
- Repeat
## Small Bit about ChatGPT
## Why the Boom and Hype?
Machine learning is not new
- Many core ideas were developed between the '50s–'90s.
- This class will barely reach the '90s by the mid-term
Why is it so popular now?
- Big data
- Fast computation
- Open-source programs