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
- LPC formants (F1, F2) of the three long vowels are within about **30 Hz** of Praat.
- Listeners understood **24%** of the words at a 1 kHz bandwidth and **100%** at full bandwidth.

## Results by part

### 1. Phonetic annotation

I marked the segments of six words by hand: frication, closure, burst, aspiration,
voice bar and vowel. The plots show the long aspiration after /p/ in "pat" (about
100 ms) and the voice bar before /b/ in "bat" and "bed".

![Waveforms of six words with their hand-marked segments](images/word_segmentation.png)

### 2. Voiced, unvoiced and silence classifier

The classifier uses only short-time energy and ZCR. Most errors (red) fall on the
aspiration of /k/ in "car", breathing around the sentences, frames at segment edges
and creaky voice.

![Classifier decisions compared with the Praat reference, with errors in red](images/voicing_classifier.png)

### 3. Spectrograms

The 5 ms window shows formants, glottal pulses and the /k/ burst. The 40 ms window
separates the individual harmonics but blurs events in time.

![Wideband and narrowband spectrograms of the statement and the question](images/spectrograms.png)

### 4. Pitch and intonation

The same sentence was spoken as a statement and as a question. Only the last word
differs: "car." falls into creaky voice, while "car?" rises from 211 to 282 Hz
(+5 semitones).

![Pitch contours of the statement and the question](images/intonation.png)

Both trackers were compared with Praat on the clean recording:

| Tracker | Mean absolute error (Hz) | Octave errors | Voiced frames missed | Unvoiced frames marked voiced |
|---|---|---|---|---|
| ACF | 4.8 | 5 | 5 | 19 |
| ACF + median filter | 5.9 | 6 | 3 | 20 |
| Cepstrum | 4.3 | 0 | 50 | 33 |
| Cepstrum + median filter | 4.2 | 1 | 45 | 18 |

With added white noise the cepstrum fails first. At 10 dB SNR it misses 60% of the
voiced frames, while the ACF tracker is almost unaffected.

### 5. Formants and vowel space

My three vowels form the expected triangle when compared with the Peterson & Barney
(1952) averages.

| Vowel | F1 (Hz) | F2 (Hz) |
|---|---|---|
| /ɑ/ | 691 | 1128 |
| /i/ | 393 | 2766 |
| /u/ | 354 | 787 |

<img src="images/vowel_chart.png" alt="F1-F2 chart of my vowels and the Peterson and Barney averages" width="520">

I also used the LPC filters to synthesise the vowels. A pulse train as the source
gives a voiced vowel, and white noise gives a whispered one.

### 6. Intelligibility and bandwidth

Five listeners heard one sentence low-pass filtered at different cutoffs.

| Low-pass cutoff | 1 kHz | 2 kHz | 4 kHz | Full (8 kHz) |
|---|---|---|---|---|
| Words correct | 24% | 40% | 60% | 100% |

<img src="images/intelligibility.png" alt="Words understood at each low-pass cutoff" width="520">

This is a small test: everyone heard the same sentence from the narrowest to the
widest band, so later scores include a learning effect.

## Repository contents

| File | Description |
|---|---|
| [SLP_Assignment.ipynb](SLP_Assignment.ipynb) | Full analysis, with saved figures and tables |
| [SLP_Report_Hala_Sabobeh.pdf](SLP_Report_Hala_Sabobeh.pdf) | Report |
| [SLP_Reflection_Hala_Sabobeh.pdf](SLP_Reflection_Hala_Sabobeh.pdf) | Reflection on errors and possible improvements |
| [images/](images) | Figures shown in this README |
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
