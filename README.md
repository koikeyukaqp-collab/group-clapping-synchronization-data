# Group Clapping Synchronization Dataset

## Overview

This repository contains experimental data associated with the research article:

**How Sensory Modalities Shape Group Synchronization: Perceptual Binding and Irreversible Tempo Acceleration in Group Clapping**

**Authors:** Yuka Koike, Kiyohito Yoshii, Yuta Nishiyama, and Takayuki Niizato

This study investigates how sensory modality and group size influence tempo acceleration during interpersonal rhythmic synchronization.

The study distinguishes two phases of tempo acceleration:

- **Joint acceleration (Jacc):** The initial acceleration toward a faster tempo.
- **Joint rushing (Jrush):** The subsequent maintenance of an elevated tempo.

The repository provides hand-acceleration data recorded during group-clapping experiments.

## Experimental Design

### Participants

A total of 50 participants were recruited from the University of Tsukuba, Japan. Data from 49 participants were included in the final analysis.

### Experimental Conditions

The experiment involved six conditions combining three sensory modalities and two group sizes.

**Sensory modalities:**

1. **Auditory:** Participants synchronized their clapping using auditory information while wearing eye masks.
2. **Visual:** Participants synchronized their clapping using visual information while auditory feedback was attenuated using earplugs, headphones, and white noise.
3. **Auditory-visual:** Participants synchronized their clapping using both auditory and visual information.

**Group sizes:**

- **Pair:** Two participants.
- **Trio:** Three participants.

Each condition consisted of 20 trials, resulting in a total of 120 trials.

### Experimental Procedure

Participants initially synchronized their clapping with a metronome set to an inter-beat interval of 800 ms.

For the first 15 claps, participants clapped in synchrony with the metronome. After the metronome stopped, they continued clapping in synchrony with other participants for another 210 claps.

Hand-acceleration data were recorded using acceleration sensors attached to the backs of both hands.

## Data Files

The experimental data are stored in the `data/` directory.

| File | Description |
|---|---|
| [auditory_data.zip](data/auditory_data.zip) | Hand-acceleration data recorded under the auditory condition. |
| [auditoryvisual_data.zip](data/auditoryvisual_data.zip) | Hand-acceleration data recorded under the auditory-visual condition. |
| [visual_data.zip](data/visual_data.zip) | Hand-acceleration data recorded under the visual condition. |

Each ZIP archive contains experimental recordings corresponding to its sensory modality.

The experiments included both pair and trio group-size conditions.

The ZIP archives can be downloaded individually and extracted for further examination and analysis.

## Data Collection and Analysis

Hand-acceleration measurements were collected using ATR-Promotions acceleration sensors (AMSW020).

The acceleration data were used to identify individual clap timings and calculate inter-clap intervals (ICIs).

Data processing and statistical analyses were performed using MATLAB (R2024a).

The study examined temporal changes in ICIs and the effects of sensory modality and group size on joint acceleration (Jacc) and joint rushing (Jrush).

For further details regarding the experimental procedures, data processing, exclusion criteria, and statistical analyses, please refer to the associated research article.
