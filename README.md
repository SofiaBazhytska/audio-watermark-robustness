# Robustness of Digital Audio Watermarks Against Attacks

Code accompanying the master's thesis "Research on the Robustness of Digital Audio Watermarks in Audio Signals Against Attacks" (Ivan Franko National University of Lviv, Faculty of Applied Mathematics and Informatics, Department of Discrete Analysis and Intelligent Systems).

The thesis studies the robustness of two digital audio watermarking systems — AudioSeal and WavMark — against signal-level attacks (noise, filtering, MP3 compression, resampling) and neural-transform attacks (EnCodec, Vocos, DeepFilterNet2), and proposes an original non-neural attack method, Inverse Energy: an adaptive, signal-dependent phase modification that weights phase changes inversely to the local spectral energy.

## Repository contents

| Notebook | Thesis section | What it does |
|---|---|---|
| `01_dataset_formation.ipynb` | 2.1–2.2 | Selects a 1000-recording sample from the Ukrainian subset of Common Voice 17.0 (duration, speaker, duplication, rating filters), then embeds a 16-bit watermark with both AudioSeal and WavMark. |
| `02_attacks_and_metrics.ipynb` | 2.3–2.5, ch. 3 | Implements the four signal-level attacks (AWGN, Butterworth low-pass, MP3, resampling) and three neural-transform attacks (EnCodec, Vocos, DeepFilterNet2), and evaluates DR, MRR, PESQ (wideband) and STOI for every configuration. |
| `03_inverse_energy_method.ipynb` | 4.4–4.5, ch. 5 | Implements the proposed Inverse Energy phase-modification method (smooth pseudo-random field, inverse-energy mask, frequency mask, bisection-based intensity control) and runs the comparative experiment: Baseline vs. Smooth Random vs. Inverse Energy vs. Vocos Full. |

Each notebook is self-contained (markdown cells cite the corresponding thesis subsection and table) and is meant to be run on Kaggle, in order 01 → 02 → 03 (02 and 03 both consume the dataset produced by 01).

## Requirements

- Kaggle notebook with GPU accelerator and Internet enabled (Settings → Accelerator / Internet).
- A Hugging Face account that has accepted the usage terms of `fixie-ai/common_voice_17_0`, with an access token added as a Kaggle secret named `HF_TOKEN` (Add-ons → Secrets).
- Python packages are installed automatically by the first cell of each notebook (`audioseal`, `wavmark`, `encodec`, `vocos`, `deepfilternet`, `pesq`, `pystoi`, `datasets`, etc.).

## Reproducibility notes

- The random seed is derived separately for each experimental stage (`search`, `signal_neural`, `confirmatory`) and, inside notebook 03, from `(record_id, repetition, method_label)` — this mirrors the seeding scheme described in sections 2.2, 4.5.3 and 5.1 of the thesis.
- Exact numeric results (DR, MRR, PESQ, STOI) may differ slightly from the values reported in the thesis text due to library-version differences and the specific Common Voice snapshot used at run time. The mathematical model of the Inverse Energy method itself is reproduced exactly as specified in section 4.4.
