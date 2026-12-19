# neuroTune

> **Status: Design Proposal / Work in Progress.** This repository currently contains the conceptual architecture and mathematical specification only; the implementation described below has not been written yet.

**Hierarchical Brain-Inspired Audio Analysis**

## Overview

neuroTune is a real-time audio analysis system inspired by neuroscience, designed to model both fast, moment-to-moment auditory surprise and slower, integrated cognitive load. Rather than bolting together unrelated metrics, neuroTune implements a hierarchical model that mirrors how the brain processes prediction error and working memory over different timescales.

## Concept

- **Predictive Surprise**: Captures rapid, moment-to-moment violations in auditory expectation (akin to prediction error in the auditory cortex).
- **Cognitive Load**: Integrates surprise and complexity over time, reflecting the accumulated demands on working memory.

> In neuroscience, surprise ≈ prediction error; load ≈ prediction error integrated over time + complexity.  
> See: Friston (2005), "A theory of cortical responses"; Baddeley (2012), "Working memory: theories, models, and controversies".

## System Architecture
## Project Structure

```
neuroTune/
├── README.md
├── requirements.txt
├── neurotune/
│   ├── audio_ingest.py         # Audio input and frame handling
│   ├── feature_extraction.py   # Feature extraction (spectral, chroma, etc.)
│   ├── surprise.py             # Predictive surprise model
│   ├── cognitive_load.py       # Cognitive load computation
│   ├── dashboard.py            # Visualization and outputs
│   └── utils.py                # Shared utilities
├── tests/                      # Unit tests for each module
└── examples/                   # Example scripts and demos
```

- `audio_ingest.py`: Handles real-time audio input and framing.
- `feature_extraction.py`: Extracts low- and mid-level features per frame.
- `surprise.py`: Implements the predictive surprise model.
- `cognitive_load.py`: Computes cognitive load from features and surprise.
- `dashboard.py`: Visualizes live outputs and metrics.
- `utils.py`: Shared helper functions.
- `tests/`: Contains unit tests for all modules.
- `examples/`: Example scripts to demonstrate the pipeline.

### 1. Audio Ingestion (Shared)
- Supports ALSA / JACK (Pi-friendly)
- Frame size: ~20–50 ms
- Single FFT pipeline for efficiency

### 2. Feature Extraction (Once per Frame)
- **Low-level**: Spectral flux, RMS energy, Pitch class profile (PCP/chroma)
- **Mid-level**: Interval probabilities, Chord entropy, Rhythmic onset density
- Efficient in optimized Python (NumPy) or C++ (no GPU required)

### 3. Predictive Surprise Module (Fast)
- Online probabilistic model (Markov chain or rolling n-gram)
- For each new audio event, the system maintains a rolling window of recent features (e.g., pitch classes or intervals) and builds a statistical model of observed transitions. The probability P(event | context) is computed as the likelihood of the current event given the recent context, based on observed frequencies in the window. For example, if the sequence G→E→D is often followed by C, then P(C|G,E,D) will be high. If a rare or novel event occurs, P(event | context) is low.
- Computes:
  Surprise(t) = –log P(event | context)
This means that rare or unexpected events (low probability) yield high surprise, while common events yield low surprise. This approach is inspired by predictive coding in neuroscience, where the brain constantly updates its predictions based on recent sensory input.
- Runs at audio-rate or downsampled (~10 Hz)

### 4. Cognitive Load Module (Slow)
- Consumes a rolling window of surprise values, entropy, and event density.
- Computes:
  Load(t) = w₁ × mean_surprise + w₂ × entropy + w₃ × density

**Component details:**
- **mean_surprise:** Average surprisal over a recent window.
- **entropy:** Measures unpredictability in the sequence of events (e.g., pitch classes or intervals). For a uniform distribution over 12 pitch classes, entropy is maximal: H = log₂(12) ≈ 3.58 bits. In typical music, entropy is lower (often 1.5–3.0 bits), depending on repetitiveness and tonal focus.
- **density:** The rate of detected events (e.g., note onsets) per second. In music, density might range from 1–10 events/sec (e.g., slow ballad vs. fast passage).
- **weights (w₁, w₂, w₃):** Tunable parameters to balance the influence of each factor. A reasonable starting point is equal weighting: w₁ = w₂ = w₃ = 1. For more sensitivity to surprise, you might use w₁ = 2, w₂ = 1, w₃ = 1. The best weights depend on your application and can be tuned empirically.

**Example calculation:**
If mean_surprise = 2.0, entropy = 2.5, density = 4.0, and all weights are 1:
Load(t) = 1 × 2.0 + 1 × 2.5 + 1 × 4.0 = 8.5

**Interpreting Load(t):**
The final load value is a scalar that reflects the overall cognitive demand or processing complexity at a given moment. Higher values indicate periods of greater unpredictability, event density, or surprise—suggesting increased working memory or processing load, similar to how the brain might experience more effortful listening or attention. Lower values indicate more predictable, sparse, or less surprising input, corresponding to lower cognitive demand.

Updates at ~1–2 Hz

### 5. Outputs (“Brain Dashboard”)
- Live plots:  
  - Surprise (spiky, fast)
  - Load (smooth, slow)
- Optional: Classification labels, adaptive playlist, or generative response

## Why This Approach?

By modeling both fast and slow timescales, neuroTune provides a more brain-correct, hierarchical view of auditory processing—mirroring how the cortex handles prediction error and working memory. This approach is grounded in contemporary neuroscience and offers a robust foundation for adaptive audio applications.

## References

- Friston, K. (2005). "A theory of cortical responses." Philosophical Transactions of the Royal Society B.
- Baddeley, A. (2012). "Working memory: theories, models, and controversies." Annual Review of Psychology.
- Koelsch, S. et al. (2016). "Predictive processes and the peculiar case of music." Trends in Cognitive Sciences.
