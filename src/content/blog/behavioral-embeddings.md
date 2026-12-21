---
author: Joy Paulsen
pubDatetime: 2026-12-20T19:00:00Z
title: Exploring Behavioral Item Embeddings
slug: behavioral-embeddings
featured: true
draft: false
tags:
  - ML
  - Open Source
description:
  A starting point for learning and experimenting with item representations from behavioral data.
---


If you want to skip to the code, it's available on [GitHub](https://github.com/joypauls/item-embeddings-study). Fork it, point it at your own data, and see what you learn.

---



Start cheap: begin with two-tower plus a recency weighting, and use the bias dial for the trade-off between best sellers and discovery.
Add baselines: a simple rule for repeat purchases, and EASE as a check where the catalog is small enough.
Use features for new products: they help only where IDs have nothing to offer, but every seasonal catalog has plenty of those.



I've been building a repository for experimenting with behavioral embeddings, comparing different modeling approaches across synthetic and real-world datasets. It's intended to be something you can fork, point at your own data, and adapt to your own problems.

A few interesting patterns have emerged from my experiments so far:
- Good recommenders don't necessarily produce good embeddings. The model I'd choose for personalized recommendation isn't always the one I'd choose for understanding relationships between products.
- Popularity explains a lot. Learning a separate item bias offers a surprisingly simple way to adjust the balance between recommending popular products and discovering niche ones, without retraining the model.
- Simple approaches are hard to beat. A recency-weighted two-tower model matched much of SASRec's performance at a fraction of the computational cost. Classical methods and simple heuristics were also remarkably competitive.
- The characteristics of the data matter enormously. Sparsity, repeat purchases, catalog size, and the nature of customer interactions all influenced which approaches worked well.
- How we evaluate embeddings matters. Some of my conclusions changed considerably once I started looking beyond aggregate recommendation metrics.
These are preliminary observations from single, untuned runs, not definitive conclusions about the architectures. The project is very much a work in progress.

The code is available on GitHub. In the rest of this post, I'll explain what I've built, walk through some of the more interesting experiments, and discuss how you might use the project to explore your own data.
Where this started
I've been interested in behavioral embeddings for a little while, particularly in the context of retail. Given nothing more than a history of customer-product interactions, how much can we learn about the products themselves? And how useful are the resulting representations?

A lot of the material I've come across approaches this problem through recommendation systems. But I'm also interested in what else we might do with these embeddings. Can we use them to understand relationships between products, discover customer affinities, or build better features for other machine learning models?

What started as a weekend project implementing Item2Vec from scratch in PyTorch quickly grew into a small collection of models, datasets, and evaluation tools.

Rather than keeping it as a collection of personal experiments, I've been trying to structure it in a way that makes it useful to others interested in exploring similar problems.



