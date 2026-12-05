---
title: 'Conveyance: A Versatile Framework for Learning in Structured Class Spaces'

authors:
  - me
  - "Grégoire Montavon"
  - "Nils Körber"
author_notes:
  - ""
  - "Equal supervision"
  - "Equal supervision"

date: '2026-05-27T00:00:00Z'
publishDate: '2026-05-27T00:00:00Z'

publication_types: ['paper-conference']

publication:
  name: "Conference on Neural Information Processing Systems (NeurIPS)"
  short_name: "NeurIPS 2026"

peer_reviewed: true
open_access: true
license: CC-BY-4.0

abstract: >
  While machine learning (ML) architectures have evolved rapidly to account for
  complex data, loss functions like cross-entropy remain mostly structure-agnostic
  in many real-world applications. However, the "class-symmetric" nature of these
  standard losses fundamentally limits the ability of ML models to exploit
  structural relationships between classes, particularly when facing structured noise.
  We propose Conveyance, a new classification approach and associated loss function
  tailored to structured class spaces. It allows users to encode graph-like
  relations between classes without having to define complex joint distributions or
  manually tune utility matrices. Technically, our loss function operates by maximizing
  two separate margins over distinct class partitions, while preserving formal
  properties such as monotonicity and partial convexity. We demonstrate the
  versatility and effectiveness of our method by applying it to hierarchical
  classification, ordinal regression, and multiple instance learning. Across these
  tasks, Conveyance either matches or exceeds the performance of specialized baselines,
  thereby offering a unified solution for structured class spaces.

summary: >
  Accepted at NeurIPS 2026 (main conference). Conveyance is a loss function and
  classification framework for structured class spaces: a binary matrix of
  plausible classes replaces specialised methods for annotation bias, ordinal
  targets and taxonomies, at the cost of cross-entropy.

tags:
  - Structured Class Spaces
  - Annotation Bias
  - Structured Noise

featured: true
math: true

links:
  - name: "arXiv"
    url: "https://arxiv.org/abs/2605.28420"
    icon: academicons/arxiv
  - type: code
    url: "https://github.com/ZKI-PH-ImageAnalysis/Conveyance"
  - name: "Poster"
    url: "NeurIPS2026_Poster.pdf"
    icon: hero/presentation-chart-bar
---

## In short

Cross-entropy treats every mistake the same: confusing a Herring gull with a California gull (same genus) costs as much as confusing it with a Red-eyed vireo. Many real class spaces are not like that. Labels err in predictable directions, neighbouring classes blur into each other, and classes come in families. Conveyance lets you state that structure with a single binary matrix and train with it at the same cost as cross-entropy.

<figure>
  <a href="NeurIPS2026_Poster.pdf"><img src="poster.jpg" alt="Conveyance poster, NeurIPS 2026"></a>
  <figcaption>NeurIPS 2026 poster. Click for the full-resolution PDF.</figcaption>
</figure>

## The problem

Each kind of class structure usually comes with its own specialised method:

- **Structured label noise** (annotator bias, under-diagnosis, patches that inherit their slide's label in multiple-instance learning): noise-transition models, which estimate noise rates and add compute.
- **Ordinal targets** (ages, disease stages): ordinal heads such as ORCNN, which change the architecture.
- **Taxonomies** (species within a genus): contrastive losses, which need large batches or pair mining.

Conveyance covers all three with one loss, no new output head and no sampling.

## Method

**Step 1: say which classes are plausible.** You provide a binary matrix *Q*, where *Q*<sub>ct</sub> = 1 if an instance labelled *t* could plausibly belong to class *c*. No probabilities or noise rates are needed: a taxonomy, an ordinal window or a known confusion is enough. For each label *t* this defines a plausible set 𝒮 and an implausible set 𝒩.

**Step 2: two odds, one log.**

<div>
$$\ell(p,t) = \log\!\left(1 + \alpha \cdot \frac{1 - p_t}{p_t} + \beta \cdot \frac{1 - p_{\mathcal{S}}}{p_{\mathcal{S}}}\right)$$
</div>

Here *p*<sub>𝒮</sub> is the total probability on the plausible set.

- The **β term** moves probability mass out of the implausible set and into the plausible set. With a large β it is the main force.
- The **α term** picks the label inside the plausible set. With a small α it acts as a tie-breaker, so a noisy label is not hardened. We recommend α = 0.1, β = 10.

**Properties.**

- With α = 1 and β = 0 the loss is exactly cross-entropy.
- Same cost as cross-entropy, O(B·C), with no new head and no sampling.
- Monotone: moving mass onto the label and onto the plausible set always lowers the loss.
- Partially convex: convex in the implausible logits.

## Results

**Annotation bias (CIFAR, test accuracy %).** Only the binary *Q* is given, not the noise rates.

| Setting | Cross-entropy | Masking | Conveyance |
|---|---|---|---|
| CIFAR-10, asymmetric 45% | 80.53 | 83.54 | **89.68** |
| CIFAR-10, column 60% | 54.70 | 75.42 | **80.02** |
| CIFAR-100, asymmetric 45% | 41.03 | 56.72 | **70.43** |
| CIFAR-100, block 60% | 56.87 | 56.50 | **63.21** |

**Ordinal regression (age estimation, test MAE in years, lower is better).** With a window of plausible ages around each label, Conveyance improves on cross-entropy, soft labels and DLDL. Combined with an MAE term it matches or beats ordinal and age-specific methods.

| Method | CACD2000 | CLAP2016 | UTKFace |
|---|---|---|---|
| Cross-entropy | 4.57 | 6.02 | 4.76 |
| DLDL | 4.66 | 5.16 | 4.68 |
| Conveyance | 4.48 | 4.99 | 4.59 |
| ORCNN | 4.47 | 4.65 | 4.46 |
| Conveyance + MAE | **4.42** | **4.63** | **4.46** |

**Hierarchical classification (CUB-200, genus accuracy % on species held out during training).** *Q* is read straight off the tree.

| Method | k = 1 | k = 2 | k = 3 |
|---|---|---|---|
| Cross-entropy | 77.04 | 69.05 | 56.51 |
| CE + SupCon | 80.32 | 72.89 | 59.14 |
| Conveyance | **82.24** | **72.93** | **60.42** |

**Multiple-instance learning.** On Camelyon-16 tumour detection, adding instance-level Conveyance to bag-level cross-entropy, with no MIL-specific architecture, gives the best accuracy (0.933) and AUC (0.977) in our comparison; its F1 (0.905) is below DTFD-MIL (0.946). On the classic MIL benchmarks it is best on Elephant.

## Limitations

- *Q* is required. For thousands of classes it needs a taxonomy, ontology or learned metric.
- The effective strength of α grows with the number of classes and needs recalibration.
- Robustness to a wrong *Q* was tested on synthetic noise only. In those tests a *Q* that is too broad degrades gracefully, while one that is too narrow falls back towards cross-entropy. When in doubt, mark a class as plausible.
