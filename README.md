# Acoustic Anatomy of a Voice

Acoustic analysis of my own recorded speech in Python, checked against Praat.
Individual assignment for the Spoken Language Processing course, Fall 2026/2027,
Electrical and Computer Engineering, Birzeit University.

**Author:** Hala Sabobeh

## What the notebook covers

| Part | Topic | Main methods |
|---|---|---|
| 1 | Speech sounds and phonetic annotation | Hand-placed segment boundaries, voice onset time, zero-crossing rate (ZCR) |
| 2 | Short-time analysis | Energy, ZCR, voiced/unvoiced/silence classifier, window comparison |
| 3 | Spectrograms | Wideband (5 ms) and narrowband (40 ms) |
| 4 | Pitch estimation | Autocorrelation (ACF) and cepstrum trackers, median smoothing, noise test |
| 5 | Source-filter model | LPC envelopes, formants, vowel synthesis |
| 6 | Perception | Low-pass listening test, linear and mel frequency axes |

## Key results

- The voicing classifier agrees with Praat on **94.4%** of 623 frames.
- When both of my pitch trackers detect voicing, they are within about **3 Hz** of Praat.
- The cepstrum tracker fails first in white noise: it misses 60% of voiced frames
  at 10 dB SNR, while the ACF tracker is almost unaffected.
- LPC formants (F1, F2) of the three long vowels are within about **30 Hz** of Praat.
- In the listening test (5 listeners), the average share of words understood was:

| Low-pass cutoff | 1 kHz | 2 kHz | 4 kHz | Full (8 kHz) |
|---|---|---|---|---|
| Words correct | 24% | 40% | 60% | 100% |

## Repository contents

| File | Description |
|---|---|
| [SLP_Assignment.ipynb](SLP_Assignment.ipynb) | Full analysis, with saved figures and tables |
| [SLP_Report_Hala_Sabobeh.pdf](SLP_Report_Hala_Sabobeh.pdf) | Report |
| [SLP_Reflection_Hala_Sabobeh.pdf](SLP_Reflection_Hala_Sabobeh.pdf) | Reflection on errors and possible improvements |
| [requirements.txt](requirements.txt) | Python dependencies |

## Audio files

The recordings are not included because they contain my voice. All results can be
viewed in the notebook without them.

To run the notebook, place your own mono WAV files beside it:

| File | Content |
|---|---|
| `vowel_a.wav`, `vowel_i.wav`, `vowel_u.wav` | One sustained vowel per file |
| `words.wav` | The isolated words analysed in Part 1 |
| `sentence.wav` | "She bought the red car", as a statement and then as a question |

Segment times in the notebook were set by hand for my recordings, so they need to
be adjusted for any others.

## Setup

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux
python -m pip install -r requirements.txt
jupyter notebook SLP_Assignment.ipynb
```

Run all cells from top to bottom. Outputs are written to `figures/` and
`generated_audio/`.
