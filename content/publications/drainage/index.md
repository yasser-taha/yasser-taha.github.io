---
title: 'Drainage: A Unifying Framework for Addressing Class Uncertainty'

authors:
  - me
  - "Grégoire Montavon"
  - "Nils Körber"
author_notes:
  - ""
  - "Equal supervision"
  - "Equal supervision"

date: '2025-12-02T00:00:00Z'
publishDate: '2025-12-02T00:00:00Z'

publication_types: ['paper-conference']

publication:
  name: "IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)"
  short_name: "CVPR 2026"

peer_reviewed: true
open_access: true
license: arXiv

awards:
  - name: "Highlight Paper"
    level: selected
    note: "Top ~3.5% of submissions at CVPR 2026"

abstract: >
  Modern deep learning faces significant challenges with noisy labels, class
  ambiguity, as well as the need to robustly reject out-of-distribution or corrupted
  samples. In this work, we propose a unified framework based on the concept of a
  "drainage node" which we add at the output of the network. The node serves to
  reallocate probability mass toward uncertainty, while preserving desirable
  properties such as end-to-end training and differentiability. This mechanism provides a
  natural escape route for highly ambiguous, anomalous, or noisy samples,
  particularly relevant for instance-dependent and asymmetric label noise. In systematic
  experiments involving the addition of varying proportions of instance-dependent
  noise or asymmetric noise to CIFAR-10/100 labels, our drainage formulation
  achieves an accuracy increase of up to 9% over existing approaches in the high-noise
  regime. Our results on real-world datasets, such as mini-WebVision, mini-ImageNet
  and Clothing-1M, match or surpass existing state-of-the-art methods. Qualitative
  analysis reveals a denoising effect, where the drainage neuron consistently absorbs
  corrupt, mislabeled, or outlier data, leading to more stable decision boundaries.
  Furthermore, our drainage formulation enables applications well beyond
  classification, with immediate benefits for web-scale, semi-supervised dataset
  cleaning, and open-set applications.

summary: >
  We propose Drainage, a unified framework that adds a "drainage node" to the
  network output to handle noisy labels, class ambiguity, and out-of-distribution
  samples, with up to 10 percentage points higher accuracy than the best
  baseline under heavy label noise (CIFAR-100, 45% asymmetric noise).
  Highlight paper at CVPR 2026.

tags:
  - Robust Losses
  - Data Cleaning
  - Open Set Recognition

featured: true
math: true

links:
  - name: "arXiv"
    url: "https://arxiv.org/abs/2512.03182"
    icon: academicons/arxiv
  - name: "CVPR"
    url: "https://cvpr.thecvf.com/virtual/2026/poster/39457"
    icon: hero/computer-desktop
  - type: code
    url: "https://github.com/ZKI-PH-ImageAnalysis/Drainage"
  - type: video
    url: "https://youtu.be/U8jF3Og9gwc"
  - name: "Poster"
    url: "CVPR2026_Poster.pdf"
    icon: hero/presentation-chart-bar
---

## In short

A standard classifier has to place every sample in one of the known classes, including samples that are mislabelled, ambiguous or come from outside the training distribution. Drainage adds one extra output, the drainage node, which gives these samples somewhere else to go. The network is still trained end to end with a single differentiable loss, and the architecture is otherwise unchanged.

## Video

{{< youtube U8jF3Og9gwc >}}

## Poster

<figure>
  <a href="CVPR2026_Poster.pdf"><img src="poster.jpg" alt="Drainage poster, CVPR 2026"></a>
  <figcaption>CVPR 2026 poster (Highlight). Click for the full-resolution PDF.</figcaption>
</figure>

## The problem

Class uncertainty has several sources that are usually handled separately:

- **Mislabelled samples**: the annotation is wrong, so fitting it damages the decision boundary.
- **Ambiguous samples**: the image genuinely fits more than one class, or none of them well.
- **Outliers and unknown classes**: the sample belongs to no training class at all.

Robust losses address the first, abstention and calibration methods the second, and open-set methods the third. Drainage handles all three with one mechanism.

## Method

A drainage node is added next to the class outputs of the classification head. With *p*<sub>t</sub> the probability of the labelled class, *p*<sub>d</sub> the probability of the drainage node and *p*<sub>𝒥</sub> the total probability of the other classes, the loss is

<div>
$$\ell(p,t) = \log\!\left(1 + \alpha \cdot \left(\frac{p_d}{p_t} + \frac{p_{\mathcal{J}}}{p_t}\right) + \beta \cdot \frac{p_{\mathcal{J}}}{p_d}\right)$$
</div>

α and β set the balance between fitting the given label and letting probability mass flow to the drainage node. In the experiments, β = 1/α.

**Properties.**

- With α = 1 and β → 0, and the drainage node at its optimum (*p*<sub>d</sub> → 0), the loss reduces to cross-entropy.
- Monotone: moving probability from non-target classes to the target class, or to the drainage node, lowers the loss.
- Convex in the logits for linear models, so the optimum is unique.

## Results

**Label noise (test accuracy %).** Drainage keeps its accuracy where the baselines (GCE, SCE, AFL, APL, ANL-CE) degrade, with the largest margins at high noise rates. On real-world noisy benchmarks it matches or exceeds the best baseline, with two exceptions noted below.

| Dataset / setting | Best baseline | Drainage |
|---|---|---|
| CIFAR-10, asymmetric 0.45 | 77.92 (CE) | **82.23** |
| CIFAR-10, instance-dependent 0.5 | 59.27 (GCE) | **64.22** |
| CIFAR-100, asymmetric 0.45 | 42.70 (GCE) | **52.69** |
| CIFAR-100, instance-dependent 0.5 | 48.12 (GCE) | **53.01** |
| CIFAR-100N | 56.62 (ANL-CE) | **57.77** |
| CIFAR-10N | **81.70** (GCE) | 79.85 |
| mini-WebVision (≈20% noise) | 67.53 (ANL-CE) | **68.80** |
| ILSVRC12 (mini-ImageNet) | **65.77** (ANL-CE) | 64.90 |
| Clothing1M (≈38% noise) | 68.44 (ANL-CE) | **70.42** |

**Out-of-distribution detection (ROC AUC, averaged over 5 splits with 4 classes held out).** The drainage probability itself works as an unknown-class score, with no architectural change.

| Score | SVHN | CIFAR-10 |
|---|---|---|
| Cross-entropy, max. softmax probability | 91.0 | 67.3 |
| Drainage, max. softmax over known classes | 92.0 | 72.2 |
| Drainage, drainage probability *p*<sub>d</sub> | **92.3** | **72.4** |

Closed-set accuracy improves as well (SVHN 94.6 → 95.5, CIFAR-10 80.6 → 84.6).

## What the drainage node picks up

Sorting validation samples by their drainage response shows a denoising effect. Samples with a high response tend to be mislabelled, ambiguous or off-topic, which points to uses in cleaning web-scale datasets. In a controlled MNIST test, where classes 7–9 were relabelled during training, the model consistently routed those patterns to the drainage node at test time.

## Limitations

The same mechanism serves different tasks, but it needs tailoring to each one. For example, noise-robust classification and open-set recognition use different settings for the drainage node.
