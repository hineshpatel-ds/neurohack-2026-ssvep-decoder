# 🧠 SSVEP Neural Decoder — NeuroHack 2026

> **Decoding Visual Attention from Brainwaves using EEG + Machine Learning**  
> *NeuroHack Winter 2026 — AI & Machine Learning Stream | Dalhousie University*

---

## 👥 Team

| Name | Role |
|------|------|
| Prabhat Sundarpalli | EEG Introduction & Dataset Analysis |
| Hinesh Patel | Data Cleaning, Preprocessing & Modeling |
| Kishan Rathod | Personalized Calibration & Clinical Application |

---

## 🎯 The Problem

People with motor disabilities (ALS, locked-in syndrome) cannot communicate through conventional means. SSVEP-based Brain-Computer Interfaces offer a **hands-free communication alternative** by decoding where a person is *looking* purely from their brainwaves.

**The hard part:** Our dataset contains 6 flickering frequencies separated by only **0.43 Hz** (range: 10.00–12.63 Hz). In the world of BCIs, this is "Hard Mode." Standard linear classifiers fail completely at this scale.

---

## 📊 Results at a Glance

| Model Tier | Accuracy | vs. Chance | Use Case |
|---|---|---|---|
| Random Baseline | 16.7% | 1.0× | Pure guesswork |
| Universal Model (Stranger) | 30.1% | 1.8× | Zero-calibration, new user |
| Individual Model (Known User) | 64.4% | 3.9× | Daily user baseline |
| **Personalized (Calibrated)** | **94.5%** | **5.7×** | **Clinical use — ALS patients** |

> ✅ 94.5% crosses the **90% clinical threshold** for real-world BCI deployment.

---

## 🔬 Technical Pipeline

### 1. Data Cleaning — "The Noise Killer"
- **Notch Filter (60 Hz)** — removed electrical hum from building wiring
- **Bandpass Filter (1–40 Hz)** — removed slow drift and high-frequency muscle noise
- **ICA (Independent Component Analysis)** — surgically removed eye-blink artifacts without touching brain signals

### 2. Preprocessing — "The Visual Focus"
- **Channel Selection:** Ignored 22 frontal/temporal channels
- **Kept 10 Occipital channels** (O1, Oz, O2, etc.) — the brain's Visual Cortex
- If a flicker signal exists, it **must** appear here

### 3. Feature Extraction — "The Tuning Fork" (CCA)
- Used **Canonical Correlation Analysis (CCA)** to compare EEG against perfect sine waves at all 6 frequencies
- Feature = correlation score (0–1) for each frequency
- The highest score = the attended frequency

### 4. Modeling — "The Evolution"

```
Random Forest  →  16.4%  (FAILURE: can't see rhythm/timing)
Standard SVM   →  50.0%  (BETTER: understands boundaries, too few samples)
Sliding Window →  64.4%  (BREAKTHROUGH: 60 samples → 1,500+ via 5s windows)
```

**The Sliding Window trick:** Instead of treating each 30-second block as one sample, we chopped it into overlapping 5-second windows (1-second step). This turned 60 samples into 1,500+ training examples.

### 5. The SVM RBF Kernel — "The Exponential Hack"

Because 0.43 Hz is a microscopic difference, a standard linear classifier cannot separate these brain states. The **RBF (Radial Basis Function) kernel** uses an exponential projection:

```
K(x, x') = exp(-γ ||x - x'||²)
```

This mathematically "stretches" the tiny 0.43 Hz gap into a separable higher-dimensional space.

### 6. Personalized Calibration — 94.5%

Training on 70% of one specific person's data and testing on their remaining 30%. Every brain has a unique signature — by calibrating the model to one individual, it becomes a **precision instrument** rather than a general tool.

---

## 📈 Key Visualizations

### Proof of Life — Brain Resonance at 10.43 Hz
![PSD Before After](plots/psd.png)
> Before cleaning: noisy, no clear pattern. After cleaning: sharp spike at exactly the attended frequency.

### Signal Quality per Frequency
![SNR Chart](plots/snr.png)
> All 6 frequencies show positive SNR. 10.00 Hz is weakest (3.67 dB) due to overlap with natural Alpha rhythm (8–12 Hz).

### Classification Confusion Matrix
![Confusion Matrix](plots/confusion_matrix.png)
> Strong diagonal = correct predictions. Middle frequencies (10.91 Hz) hardest to classify — sandwiched between neighbours.

### Performance vs. Clinical Standards
![Accuracy Chart](plots/accuracy_comparison.png)
> From 16.7% luck to 94.5% personalized precision — crossing the clinical deployment threshold.

---

## 🚀 Quick Start

### Run Locally

```bash
# 1. Clone this repo
git clone https://github.com/hineshpatel-ds/neurohack-2026-ssvep-decoder
cd neurohack-2026-ssvep-decoder

# 2. Install dependencies
pip install -r requirements.txt

# 3. Download the dataset
# Data: https://ncilnas.psychology.dal.ca:5001/sharing/CQCcpAIhC
# Password: Neurotech-hack-W26
# Place .fif files in: eeg_data/Flicker/

# 4. Open the notebook
jupyter notebook notebook/NeuroHack.ipynb
```

### Dependencies

See [requirements.txt](requirements.txt) — mne, numpy, scipy, pandas, scikit-learn, matplotlib, seaborn, jupyter.

---

## 📁 Repository Structure

```
neurohack-2026-ssvep-decoder/
│
├── README.md
├── LICENSE
├── requirements.txt
│
├── notebook/
│   └── NeuroHack.ipynb          # Full pipeline: cleaning → modeling → results
│
├── plots/
│   ├── psd.png                  # Before/After cleaning comparison
│   ├── snr.png                  # Signal quality per frequency
│   ├── confusion_matrix.png     # Classification results
│   └── accuracy_comparison.png  # Model comparison chart
│
└── presentation/
    └── Team NeuroFlicks.pptx
```

---

## 🧠 Dataset

- **Source:** SURGE NeuroTech Club — provided for NeuroHack Winter 2026
- **Participants:** 10 (IDs: 010–021)
- **Task:** Flicker (SSVEP) — attend to one of 6 flickering faces
- **Frequencies:** 10.00, 10.43, 10.91, 11.43, 12.00, 12.63 Hz
- **Hardware:** EasyCap M1, 32 channels, 1000 Hz sampling rate
- **Format:** `.fif` files (MNE-Python compatible)

---

## 🔮 Future Work

- **Deep Learning (CNN/EEGNet)** — convolutional networks that learn spatial-temporal patterns directly from raw EEG, eliminating manual feature engineering
- **Real-time deployment** — pipe live BrainFlow stream into the trained model for online classification
- **Larger dataset** — 10 participants is sufficient for a proof-of-concept; clinical deployment would require 50+
- **Adaptive calibration** — model that continuously updates as it learns more about the user

---

## 📚 References

- MNE-Python: https://mne.tools
- BrainFlow: https://brainflow.org
- Neural Data Science textbook: https://neuraldatascience.io
- SURGE NeuroTech Club: https://github.com/SURGE-NeuroTech-Club

---

## 📄 License

MIT — see [LICENSE](LICENSE).

---

*Built in 48 hours at NeuroHack Winter 2026, Dalhousie University, Halifax NS 🇨🇦*