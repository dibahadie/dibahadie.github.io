---
layout: project
title: "Computational Persian Music Hub"
authors: "Diba Hadi Esfangereh"
venue: "Interactive Research & Pedagogical Hub"
year: "2026"
order: 3
featured: true
pdf: ""
code: "https://github.com/dibahadie"
demo: ""
summary: "An interactive, open-access web platform and research hub dedicated to Persian classical music theory, traditional instrument organology, and culturally-grounded Music Information Retrieval (MIR)—built with Jekyll, Sass, and the Web Audio API."
---

## Overview

**Computational Persian Music Hub** is an interactive, open-access web platform and research hub dedicated to **Persian classical music theory**, **organology (traditional instruments)**, and **culturally-grounded Music Information Retrieval (MIR)**.

Built with **Jekyll**, **Sass**, and the **Web Audio API**, the platform pairs rigorous musicological documentation with interactive, data-driven audio figures, instrument anatomy explorers, and searchable research directories.

---

## Core Collections & Interactive Features

### 1. Music Theory (`_theory/`)
Comprehensive pedagogical chapters covering all **12 canonical *dastgāhs* and *āvāzes*** of Persian classical music (*Shūr*, *Abū-Aṭā*, *Bayāt-e Tork*, *Afshārī*, *Dashtī*, *Navā*, *Segāh*, *Chahārgāh*, *Homāyūn*, *Bayāt-e Eṣfahān*, *Māhūr*, and *Rāst-Panjgāh*):

* **Interactive *Dāng* Labs:** Real-time Web Audio synthesis for exploring microtonal intervals (*koron* and *sorī*) and scale-degree hierarchies (*shāhed*, *khātemeh*, *īst*, *āghāz*).
* **Melodic Contour Players:** Interactive playback of characteristic *gardesh-e naghamāt* and signature *sarmashqs*.
* **Transposition Lab:** Side-by-side comparison of each modal system across its standard performance bases (*mabnā-hā*).

### 2. Traditional Instruments (`_instruments/`)
Dedicated organological profiles for **11 canonical instruments** of the Iranian *dastgāh* repertoire, each equipped with an **interactive Anatomy Explorer** and a **Tuning / Register / Striking-Zone Audio Player**:

* **Plucked Chordophones:** *Tār*, *Setār*, *Barbaṭ / Oud*, *Santūr*, *Qānūn*, *Robāb*
* **Bowed Chordophones:** *Kamāncheh*, *Qeychak*
* **Aerophones:** *Ney*
* **Membranophones:** *Tombak*, *Daf, Dāyereh & Dāyereh-Zangī*

### 3. Persian MIR Research (`_mir/`)
A searchable, tag-filterable directory curating key datasets, benchmarks, and publications across five technical areas:

* **Datasets & Corpora** (*Shur*, *IRMA*, *Radif Corpus*, *HamNava*, *Nava*, *PCMIR*)
* **Instrument Detection**
* ***Dastgāh* & Mode Recognition**
* **Generative Models & Deep Learning**
* **Analysis & Transcription**

---

## System Architecture

The platform is driven by three modular figure engines (`maqam`, `instrument`, and `mir`), decoupling musicological and acoustic datasets (JSON) from interactive Web Audio UI components:

```text
├── _theory/                         # 12 dastgāh & āvāz chapters
├── _instruments/                    # 11 instrument profiles
├── _mir/                            # 5 MIR research directories
├── _data/figures/
│   ├── theory/<slug>.json           # Dāngs, contours, and transposition data
│   ├── instruments/<slug>.json      # Anatomy parts and tuning/register audio data
│   └── mir/<slug>.json              # Curated datasets and papers
├── _includes/figures/
│   ├── theory/maqam/                # Shared theory interactive figures
│   ├── instruments/shared/          # Shared instrument interactive figures
│   └── mir/shared/                  # Shared MIR resource browser
└── assets/js/pages/                 # Web Audio API & interactive UI engines
```