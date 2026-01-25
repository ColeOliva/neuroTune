# neuroTune

**Hierarchical Brain-Inspired Audio Analysis**

## Overview

neuroTune is a real-time audio analysis system inspired by neuroscience, designed to model both fast, moment-to-moment auditory surprise and slower, integrated cognitive load. Rather than bolting together unrelated metrics, neuroTune implements a hierarchical model that mirrors how the brain processes prediction error and working memory over different timescales.

## Concept

- **Predictive Surprise**: Captures rapid, moment-to-moment violations in auditory expectation (akin to prediction error in the auditory cortex).
- **Cognitive Load**: Integrates surprise and complexity over time, reflecting the accumulated demands on working memory.

> In neuroscience, surprise ≈ prediction error; load ≈ prediction error integrated over time + complexity.  
> See: Friston (2005), "A theory of cortical responses"; Baddeley (2012), "Working memory: theories, models, and controversies".

## System Architecture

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
Here, mean_surprise is the average surprise over a recent window, entropy measures the unpredictability or diversity of events, and density reflects the rate of events. The weights (w₁, w₂, w₃) allow tuning the influence of each factor. This computational load is analogous to the brain's working memory load or the cumulative prediction error, reflecting the resources required to maintain and update predictions over time.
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
