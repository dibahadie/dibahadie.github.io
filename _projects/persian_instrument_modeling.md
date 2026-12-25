---
layout: project
title: "Neural Synthesis of Persian Classical Instruments with DDSP"
authors: "Diba Hadi Esfangereh"
venue: "Personal Project"
year: "Ongoing"
order: 3
featured: false
pdf: ""
code: "https://github.com/dibahadie/Persian-Instrument-Modeling"
summary: "Building playable, real-time neural synthesizers for Persian classical instruments from heterogeneous recordings using Differentiable Digital Signal Processing"
---

## Motivation and Context

This project explores building playable, low-latency neural synthesizers for Persian classical instruments—including **Ney**, **Kamancheh**, **Tar**, and **Santur**—using the **PCMIR** dataset and an extended `ddsp_pytorch` framework. The project spans the full experimental workflow: metadata-driven dataset curation, audio cleaning and dereverberation benchmarking, controllable model training, offline and real-time TorchScript export, and automated perceptual/signal-level diagnostics.

## Demo

<div class="svs-demo-table-wrap">
  <table class="svs-demo-table">
    <thead>
      <tr>
        <th>Instrument</th>
        <th>Original</th>
        <th>Reconstructed (Offline)</th>
        <th>Reconstructed (Real-Time)</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><small>Ney</small></td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/ddsp/ney_original.wav' | relative_url }}" type="audio/wav">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/ddsp/ney_recon_main.wav' | relative_url }}" type="audio/wav">
          </audio>
        </td>
        <td>
          <audio controls preload="none">
            <source src="{{ '/assets/audio/ddsp/ney_recon_rt.wav' | relative_url }}" type="audio/wav">
          </audio>
        </td>
      </tr>
    </tbody>
  </table>
</div>

## Main Contributions

The primary technical components developed in this project include:

- **End-to-End YAML Experiment Pipeline:** Built a reproducible, configuration-driven orchestration pipeline covering PCMIR metadata filtering, LUFS/SNR audio cleaning, chunking and pitch/loudness extraction, training, dual TorchScript export, and automated evaluation.
- **Targeted `ddsp_pytorch` Extensions:** Extended the core codebase with configurable preprocessing (`drop_padded_tail`, `min_chunk_rms`), training stability controls (step-level exponential LR scheduling and gradient norm clipping), and a backwards-compatible `use_reverb` toggle (`nn.Identity()` fallback) to force dry harmonic and noise synthesis when needed.
- **Automated Diagnostics & Stress-Testing Suite:** Implemented an evaluation suite (`test.py`) measuring train-vs.-test multi-scale STFT loss, RMS envelope correlation, high-frequency energy and spectral flatness, PyTorch-vs.-TorchScript export parity, CREPE pitch jump counts, and synthetic sustained-note, register, and musical articulation stress tests.
- **Dereverberation & Multi-Condition Benchmarking:** Evaluated single-channel NARA-WPE and neural source-separation/dereverberation models (Mel-Band RoFormer, BS-RoFormer, MDX23C, UVR-DeEcho-DeReverb) on solo acoustic recordings, alongside exploring per-recording channel factorization to isolate dry instrument timbre across mixed rooms and microphones.

## Main Challenges

Several acoustic and modeling challenges have shaped the direction of this work:

- **Trainable Reverb Hijacking on Bowed Strings:** On Kamancheh recordings, an unconstrained trainable FIR reverb module absorbed over 90% of the output signal energy (~12× wet-to-dry RMS ratio), smearing bow transients, introducing robotic ringing, and leaving the dry real-time synthesizer nearly silent. Bypassing or regularizing the reverb branch is critical to preserving crisp bow articulation.
- **Heterogeneous Recording Conditions:** Unlike single-studio datasets, PCMIR aggregates recordings across varying microphones, room acoustics, players, and audio qualities without paired clean studio references. Averaging across mismatched environments dulls upper harmonics and blurs instrument body resonances.
- **Dereverberation & Pitch-Tracking Artifacts:** Vocal-biased neural dereverberators frequently misclassify sustained bowed-string passages as reverb or instrumental bleed and strip them out, while noisy attacks and quiet tails introduce local CREPE pitch dropouts and jumps that degrade harmonic alignment.
- **Plucked, Struck, and Polyphonic Instruments:** Extending monophonic DDSP to instruments like Tar and Santur introduces sharp percussive transients, natural non-sustained decays, drone strings, and undamped polyphonic ringing—requiring tighter frame resolution, percussive test envelopes, and monophonic filtering or multi-voice synthesis architectures.