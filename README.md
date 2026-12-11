# EEG-Based Epileptic Seizure Detection Using Random Forest

Automated five-class epileptic seizure detection pipeline evaluated on the **University of Bonn EEG Dataset** (Sets A–E, 500 single-channel recordings at 173.61 Hz, 4,097 samples per segment).

## Pipeline Overview
1. **Dataset Input:** 500 EEG segments across 5 classes (`Set_Z`/A, `Set_O`/B, `Set_N`/C, `Set_F`/D, `Set_S`/E).
2. **Preprocessing:** 4th-order zero-phase Butterworth band-pass filter (`0.53–40 Hz`, `sosfiltfilt`).
3. **Feature Extraction:** 23 descriptors across Statistical (9), Time-Domain (3), Welch PSD Frequency-Domain (8), and Hjorth Parameters (3), saved to `EEG_Extracted_Features.csv`.
4. **Feature Selection:** Stratified 80/20 split (400 train / 100 test, `random_state=42`); preliminary 400-tree Random Forest (`class_weight="balanced"`) selects the top 15 features by Gini importance.
5. **Classification:** Final 400-tree Random Forest classifier trained on the top 15 features.

## Results (Held-Out Test Set, N = 100)
- **Overall Accuracy:** `85.0%` (Macro-Avg F1: `0.85`, Precision: `0.86`, Recall: `0.85`)
- **Active Seizure (Set E) F1-Score:** `0.95`
- **Healthy Eyes Open (Set A) F1-Score:** `0.92`
- **Healthy Eyes Closed (Set B) F1-Score:** `0.90`

## Setup & Usage
```bash
pip install -r requirements.txt
jupyter notebook EEG_Seizure_Detection.ipynb
