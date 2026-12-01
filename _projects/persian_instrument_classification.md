---
layout: project
title: "Persian Musical Instruments Classification Using Polyphonic Data Augmentation"
authors: "Diba Hadi Esfangereh*, Mohammad Hossein Sameti*, Sepehr Harfi Moridani, Leili Javidpour, Mahdieh Soleymani Baghshah (*Equal contribution)"
venue: "NeurIPS 2025 Workshop on AI for Music"
year: 2025
order: 1
featured: true
pdf: "https://arxiv.org/pdf/2511.05717"
code: "https://github.com/dibahadie"
summary: "Musical instrument classification is essential for music information retrieval (MIR) and generative music systems. However, research on non-Western traditions, particularly Persian music, remains limited. We introduce a dataset of isolated recordings across 10 classes and propose a culturally informed polyphonic data augmentation strategy aligning Persian modal systems (dastgah) and tempo, achieving 0.795 ROC-AUC on real-world Persian music."
---

## Overview

Musical instrument classification underpins core music information retrieval (MIR) tasks—including automatic transcription, recommendation, and text-to-music captioning—yet research remains heavily skewed toward Western instruments and monophonic recordings. Persian classical and traditional music features microtonal nuances, rich ornamentation, and heterophonic textures grounded in the **Dastgah** modal system, posing unique challenges for models trained solely on Western datasets.

To bridge this gap, we introduce a publicly available dataset of **16,797 monophonic 5-second clips** across **10 classes**—seven traditional Persian instruments (**Ney, Tar, Santur, Kamancheh, Sitar, Tonbak, Daaf**), two widely adopted non-Persian instruments (**Violin, Piano**), and traditional Persian vocals (**Avaz**)—and propose a culturally grounded polyphonic mixing pipeline to train multi-label classifiers that generalize to authentic, unedited Persian recordings.

---

## Key Contributions

1. **Curated Persian Instrument Dataset:** 16,797 silence-trimmed, 5-second solo recordings spanning 9 instruments plus *Avaz* (vocals), annotated across seven canonical Persian *dastgahs* (*Nava, Shur, Homayoon, Segah, Rast-Panjgah, Mahur, Chahargah*).
2. **Culturally Informed Polyphonic Augmentation:** A synthesis pipeline that generates realistic ensemble textures (~50,000 polyphonic mixtures) by pairing instrument combination priors (small ensembles, orchestral, vocal, and random) with shared *dastgah* and beat-tracked tempo alignment.
3. **Out-of-Distribution Real-World Evaluation:** Benchmarking on 491 manually verified, 5-second segments extracted from authentic polyphonic Persian music recordings.

---

## Methodology

### 1. Polyphonic Dataset Construction Pipeline
Rather than mixing arbitrary solo clips—which creates unnatural tonal clashes and rhythmic drift—our augmentation pipeline enforces musical coherence along two axes:

* **Modal Alignment (*Dastgah*):** A target *dastgah* is sampled first, and all pitched instruments are drawn exclusively from recordings in that modal system (percussive instruments *Tonbak* and *Daaf* are dastgah-agnostic).
* **Ensemble Combination Priors:** Mixtures are balanced across five structural partitions—small ensembles (e.g., `[tar, tonbak]`), medium ensembles (e.g., `[tar, kamancheh, santur, tonbak]`), orchestral textures, vocal accompaniments (*Avaz* + instruments), and random combinations.
* **Tempo Alignment (`librosa`):** Tempo (BPM) is estimated for each selected clip; one clip's tempo serves as the baseline, and the remaining clips are time-stretched to match before mixing.

### 2. Model Architecture & Training
We fine-tuned **MERT-v1-330M** (*Music undERstanding model with large-scale self-supervised Training*) for multi-label instrument recognition:

* **Learnable Layer Aggregation:** Instead of relying exclusively on the final transformer layer, hidden states across all MERT layers are combined via a learnable weighted sum to capture both low-level timbral cues and high-level musical structure.
* **Multi-Label Classification Head:** A two-layer neural network maps aggregated embeddings to logits for all 10 classes, trained with Binary Cross-Entropy with Logits Loss:

$$
\mathcal{L} = -\frac{1}{C}\sum_{i=1}^{C}\Big[y_i \log(\sigma(\hat{y}_i)) + (1 - y_i)\log(1 - \sigma(\hat{y}_i))\Big]
$$

* **Training Setup:** Full fine-tuning for 10 epochs using AdamW ($\text{lr} = 1 \times 10^{-4}$, batch size 16) on 50,000 synthetic polyphonic mixtures, evaluated on 491 real-world polyphonic excerpts verified by two independent annotators.

---

## Experimental Results

### Augmentation Strategy Comparison
To isolate the impact of tonal vs. rhythmic coherence, we compared four training configurations on the real-world test set:

| Augmentation Strategy | Accuracy | ROC-AUC | F1-Score |
| :--- | :---: | :---: | :---: |
| Random Mixing | 0.794 | 0.750 | 0.606 |
| BPM-Only Alignment | 0.807 | 0.764 | 0.617 |
| **Dastgah-Only Alignment** | **0.841** | 0.780 | **0.669** |
| **Dastgah + BPM Alignment** | 0.823 | **0.795** | 0.652 |

* **Tonal coherence (*Dastgah*) is the primary driver** of accuracy (**0.841**) and F1-score (**0.669**), outperforming BPM-only alignment across every metric.
* **Combining *Dastgah* + BPM yields the highest ROC-AUC (0.795)**, confirming complementary benefits between modal consistency and rhythmic synchronization across decision thresholds.

### Per-Instrument Recognition Accuracy (`Dastgah + BPM` / `Dastgah`)
Across individual classes on real-world polyphonic audio, the models achieve strong recognition across both traditional Persian and Western instruments—led by **Avaz** (0.908 / 0.929), **Violin** (0.906 / 0.923), **Daaf** (0.870 / 0.847), **Kamancheh** (0.866 / 0.882), **Santur** (0.859 / 0.823), and **Sitar** (0.711 / 0.859).

### Adaptation Ablation Study
Comparing parameter-efficient adaptation against full fine-tuning on `Dastgah + BPM`:

| Training Strategy | ROC-AUC | Accuracy |
| :--- | :---: | :---: |
| Frozen MERT Encoder (Head Only) | 0.757 | 0.779 |
| LoRA Fine-Tuning ($\text{rank} = 16$) | 0.777 | 0.795 |
| **Full Fine-Tuning (Encoder + Head)** | **0.795** | **0.823** |

Updating the entire MERT encoder consistently outperforms frozen features and LoRA, highlighting the value of adapting acoustic representations to non-Western timbres and microtonal textures.

---

## Citation

```bibtex
@inproceedings{esfangereh2025persian,
  title={Persian Musical Instruments Classification Using Polyphonic Data Augmentation},
  author={Esfangereh, Diba Hadi and Sameti, Mohammad Hossein and Moridani, Sepehr Harfi and Javidpour, Leili and Baghshah, Mahdieh Soleymani},
  booktitle={NeurIPS 2025 Workshop: AI for Music},
  year={2025},
  eprint={2511.05717},
  archivePrefix={arXiv},
  primaryClass={cs.SD}
}
```