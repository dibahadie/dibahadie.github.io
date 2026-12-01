---
layout: project
title: "Culturally-Grounded MIR: A Survey"
authors: "Diba Hadi Esfangereh"
venue: "Personal Project"
year: "Ongoing"
order: 2
featured: false
pdf: ""
code: "https://github.com/dibahadie/Culturally-Grounded-MIR"
summary: "Culturally-Grounded MIR is an open-source library of research papers, datasets, and computational models dedicated to the analysis and generation of non-Western and folk music traditions—tackling microtonality, non-isochronous rhythms, modal evolution, and oral traditions across global repertoires."
---

## Overview

**Culturally-Grounded MIR** is a curated, open-source library of research papers, datasets, and computational models dedicated to the analysis and generation of non-Western and folk music traditions.

Standard Music Information Retrieval (MIR) algorithms frequently rely on assumptions rooted in Western tonal music—such as 12-tone equal temperament, discrete metric grids, and functional harmony. This repository centralizes computational research addressing the distinct structural and acoustic challenges of global music systems, including **microtonality**, **non-isochronous rhythms**, **modal evolution**, and **oral traditions**.

> **Status:** Actively under construction. Feel free to [reach out](mailto:diba.hadie@gmail.com) if you would like to contribute your work or collaborate on expanding this resource.

---

## Covered Traditions & Technical Focus

| Region | Tradition / Subfield | Primary Musical & Technical Challenges |
| :--- | :--- | :--- |
| **East Asian** | **Chinese** (`East-Asian/Chinese/`) | *Jingju* (Beijing Opera), *Guqin*, *Guzheng*; pentatonic/heptatonic frameworks, tablature (*jianzipu*), playing techniques. |
| | **Japanese** (`East-Asian/Japanese/`) | *Gagaku*, *Shakuhachi*; unmetered ensemble coordination (*jobuki*), *ma*, breath/timbre modeling, *hichiriki* notation. |
| | **Korean** (`East-Asian/Korean/`) | *Gugak*, *Pansori*, *Jeongak*; *sigimsae* pitch inflections, regional *tori*, *jangdan* cycles, *Jeongganbo* notation. |
| **European Folk & Modal** | **Balkan & Byzantine** (`European-Folk-and-Modal/Balkan-and-Byzantine/`) | Greek/Balkan folk, Byzantine chant; asymmetric *aksak* meters, neumatic notation, modal *echos*. |
| | **Celtic & Nordic** (`European-Folk-and-Modal/Celtic-and-Nordic/`) | Irish/Scottish dance tunes, Swedish *polska*; modal scales, ABC notation corpora, asymmetrical triple-meter microtiming. |
| | **Flamenco** (`European-Folk-and-Modal/Flamenco/`) | Andalusian *Flamenco*; heavily ornamented vocal transcription (*cante*), *palo* classification, 12-beat *compás*. |
| **Latin American** | **Latin American** (`Latin-American/`) | *Candombe*, *Samba*, *Choro*, *MPB*, *Bambuco*; Afro-Atlantic timelines, groove/microtiming, bi-metric *sesquialtera*. |
| **Sub-Saharan African** | **Sub-Saharan African** (`Sub-Saharan-African/`) | West, East, & Southern African traditions; polyrhythm, cyclical bell timelines, tonal languages, non-Western tunings (*Timbila*). |
| **West & Central Asian** | **Arab** (`West-Central-Asian/Arab/`) | *Mashriq* *Maqam* & *Maghreb* *Arab-Andalusian*; 24-TET microtonality, *Iqa'at*, *Nawba* suites, *Taqsim*. |
| | **Persian** (`West-Central-Asian/Persian/`) | Iranian Classical (*Dastgah*); *Radif* repertoire, *Gusheh* melodic phrases, *koron*/*sori* microtones, unmetered *Avaz*. |
| | **Turkish** (`West-Central-Asian/Turkish/`) | Ottoman-Turkish *Makam* & Folk; 53-TET/Holdrian commas, *Usul* rhythmic cycles, SymbTr symbolic analysis. |

---

## Core Research Themes

* **Microtonal & Modal Modeling:** Moving beyond 12-TET pitch quantization to model continuous pitch trajectories, intonation regions (*koron*/*sori*, 24-TET, 53-TET Holdrian commas), and modal progression rules (*Dastgah*, *Maqam*, *Makam*, *Echos*).
* **Rhythmic & Temporal Complexity:** Analyzing asymmetric meters (*aksak*), cyclical rhythmic frameworks (*Usul*, *jangdan*, 12-beat *compás*), expressive microtiming, and unmetered or free-rhythm vocal forms (*Avaz*, *Taqsim*, *jobuki*).
* **Symbolic & Oral Representation:** Bridging traditional notation systems (*jianzipu*, *Jeongganbo*, Byzantine neumes, ABC corpora) and oral transmission repertoires (*Radif*, *Gugak*) with modern audio and symbolic MIR pipelines.