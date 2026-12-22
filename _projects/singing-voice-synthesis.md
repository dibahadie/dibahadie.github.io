---
layout: project
title: "Multi-Singer Multi-lingual Singing Voice Synthesis"
authors: "Diba Hadi Esfangereh"
venue: "Research Internship at IRCAM"
year: "Ongoing"
order: 2
featured: false
pdf: ""
code: "https://github.com/dibahadie/Amplify-Preprocessing-Pipeline"
summary: "Working on advancing controllable singing synthesis powered by the FastVGAN architecture"
---

## Scope and Context of this Internship

Singing Voice Synthesis (SVS) aims to generate natural, expressive singing vocals conditioned on musical scores (lyrics, pitch, and note durations) and acoustic control parameters. Unlike conventional Text-to-Speech (TTS), SVS requires precise modeling of wide pitch ranges, sustained vowels, vibrato, and subtle expressive articulations such as breath sounds.

This internship was conducted within the Sound Analysis and Synthesis team at IRCAM, focusing on advancing controllable singing synthesis powered by the FastVGAN architecture. Specifically, the internship spans the full lifecycle of applied audio machine learning: curating and aligning multi-singer datasets, extending synthesis capabilities from Mandarin Chinese to multilingual settings, modeling natural breath events, and building an interactive user interface for controllable synthesis.

## Demo

<div class="svs-demo-table-wrap">
  <table class="svs-demo-table">
    <thead>
      <tr>
        <th>Sample</th>
        <th>Original</th>
        <th>Dereverberized</th>
        <th>Generated</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Sample 1</strong><br><small>Mandarin · Singer A</small></td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample1_original.flac' | relative_url }}" type="audio/flac">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample1_dereverb.flac' | relative_url }}" type="audio/flac">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample1_generated.wav' | relative_url }}" type="audio/wav">
          </audio>
        </td>
      </tr>
      <tr>
        <td><strong>Sample 2</strong><br><small>Mandarin · Singer B</small></td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample2_original.flac' | relative_url }}" type="audio/flac">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample2_dereverb.flac' | relative_url }}" type="audio/flac">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample2_generated.wav' | relative_url }}" type="audio/wav">
          </audio>
        </td>
      </tr>
      <tr>
        <td><strong>Sample 3</strong><br><small>Multilingual · Singer C</small></td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample3_original.flac' | relative_url }}" type="audio/flac">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample3_dereverb.flac' | relative_url }}" type="audio/flac">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/svs/sample3_generated.wav' | relative_url }}" type="audio/wav">
          </audio>
        </td>
      </tr>
    </tbody>
  </table>
</div>

## Main Contributions

The primary contributions achieved during this internship are summarized as follows:

- **Chinese Singing Voice Synthesis Pipeline:** Extended an existing Mandarin SVS workflow built on OpenSinger and M4Singer, introducing standardized dataset creation scripts, improved alignment handling, and refined model training and evaluation protocols.
- **Multilingual Singing Voice Synthesis:** Expanded the data processing and acoustic modeling framework to support multilingual singing synthesis, unifying phonetic representations and training modles across multiple languages.
- **Automated Breath Detection:** Integrated a breath detection pipeline capable of identifying, segmenting, and annotating breath events in vocal recordings to improve the naturalness of synthesized performances.
- **FastVGAN Graphical User Interface (GUI):** Developed an interactive desktop/web application allowing users to work with FastVGAN for SVS.

## Main Challenges

Several technical challenges shaped the methodology of this work:

- **Heterogeneous Corpus Annotations:** Public singing corpora vary significantly in annotation granularity. For example, while M4Singer provides manually verified musical scores and lyric alignments, OpenSinger lacks native score annotations, requiring careful alignment and harmonization strategies.
- **Cross-Lingual Phonetic Alignment:** Extending SVS to multilingual data introduces discrepancies in phoneme inventories, syllable structures, and duration distributions across languages.
- **Expressive Micro-Events (Breaths):** Breath sounds are low-energy, non-pitched acoustic events that are frequently misclassified as silence or noise during automated segmentation, yet their omission degrades perceptual realism.
- **Low-Latency Interactive Control:** Exposing fine-grained acoustic control parameters inside a responsive GUI requires tight synchronization between inference backends, audio playback buffers, and parameter visualization.