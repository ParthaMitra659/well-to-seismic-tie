# 🌊 Well-to-Seismic Tie

> **A complete geophysical workflow that calibrates well logs to 3D seismic data using statistical wavelet extraction, checkshot drift correction, non-linear stretch & squeeze, and a 2D time-phase optimizer — on real Volve field data.**

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org)
[![Plotly](https://img.shields.io/badge/Plotly-Interactive-blueviolet?logo=plotly)](https://plotly.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 📌 Problem Statement

Seismic data is recorded in **time (seconds)**. Well logs are measured in **depth (metres)**. Bridging this gap — the Well-to-Seismic Tie — is one of the most critical and technically demanding steps in reservoir characterisation.

A poor tie means your geological interpretation is misaligned with the seismic, leading to incorrect depth maps and ultimately **failed well decisions worth hundreds of millions of dollars**.

This project builds a complete, production-grade well tie pipeline on the **Volve open dataset** (Norwegian North Sea).

---

## 🏗️ Pipeline Architecture

```
LAS File (Well Logs)          Checkshot File (.txt)
        │                              │
        ▼                              ▼
  Vp, Rho from DT, RHOB     Time-Depth calibration
        │                              │
        └──────────┬────────────────────┘
                   ▼
        Drift Correction + Bulk Shift
                   │
                   ▼
        Non-linear Stretch & Squeeze
        (Manual anchor point warping)
                   │
                   ▼
        SEGY Seismic Trace Extraction
        (Post-stack or Near-offset stack)
                   │
                   ▼
        Statistical Wavelet Extraction
        (Full-trace autocorrelation + Hann taper)
                   │
                   ▼
        Reflection Coefficient Convolution
                   │
                   ▼
        2D Optimizer: Time Shift × Phase Rotation
        (±60ms, ±180° brute-force grid search)
                   │
                   ▼
        Final Cross-Correlation Score + Dashboard
```

---

## 🎯 Key Results

| Step | Output | Detail |
|------|--------|--------|
| Wavelet extraction | Statistical (data-driven) | 100ms length, 8–60 Hz bandpass |
| Drift correction | Calibrated TWT curve | Checkshot bulk shift + drift |
| Stretch & Squeeze | Non-linear time warping | User-defined anchor pairs |
| 2D Optimizer | Best time shift + phase | ±60ms × ±180° grid search |
| Final tie | Synthetic vs Real seismic | Cross-correlation % score |

---

## 📓 Notebook Structure

The notebook is organised into **3 progressive phases**, each building on the previous:

### Phase 0 — Near-Offset Stack Well Tie
- Loads LAS well logs and parses the Volve checkshot file (auto-skips messy header lines)
- Computes Vp and Rho from DT and RHOB logs
- Applies bulk shift + drift correction to build a calibrated time-depth relationship
- Stacks near-offset traces (offset < 1200m) from the pre-stack SEGY to boost SNR
- Extracts a **statistical wavelet** via full-trace autocorrelation + Hann taper
- Runs the **2D brute-force optimizer** (time shift × phase rotation)
- Outputs a 4-panel matplotlib dashboard: Wavelet | RC Spikes | Synthetic | Real Seismic

### Phase 1 — Post-Stack Well Tie
- Switches to the cleaner post-stack SEGY for the final tie
- Same pipeline as Phase 0 but with improved SNR from a fully stacked trace
- Interactive **Plotly dashboard** with `hovermode="y unified"` for precise QC

### Phase 2 — Non-linear Stretch & Squeeze
- Adds a **manual anchor point table** on top of the Phase 1 tie
- Users hover over the interactive Plotly plot to read off exact times of misaligned features
- Enter those as `anchors_syn → anchors_real` pairs
- `scipy.interp1d` non-linearly warps the time-depth relationship to force alignment
- Final interactive dashboard shows the fully calibrated tie

---

## 📁 Project Structure

```
├── well_to_seismic_tie.ipynb         # Main analysis notebook (all 3 phases)
├── requirements.txt                  # Python dependencies
├── README.md
│
├── data/                             # Input data (not included — see Dataset section)
│   ├── WLC_PETRO_COMPUTED_INPUT_1.LAS
│   ├── checkshot_15_9_11_T2.txt
│   ├── ST0202R08_PS_PSDM_FULL_OFFSET_PP_TIME...segy   (post-stack, ~2GB)
│   └── ST0202R08_PS_PrSDM_CIP_gathers_in_PP_Time.segy (pre-stack gather, ~20GB)
```

---

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/ParthaMitra659/well-to-seismic-tie.git
cd well-to-seismic-tie
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add your data files
Download the Volve dataset (see Dataset section below) and place the files in the same folder as the notebook, or update the file paths at the top of each cell.

### 4. Run the notebook
```bash
jupyter notebook well_to_seismic_tie.ipynb
```

Run each cell in order. Each phase is self-contained — you can stop after Phase 1 if you don't need stretch & squeeze.

---

## 📦 Dependencies

```
numpy
matplotlib
scipy
pandas
lasio
segyio
plotly
jupyter
```

---

## 🧠 Technical Notes

### Checkshot parsing
The checkshot reader auto-skips header lines by attempting `float()` conversion on each line — if it fails, the line is a text header and is silently ignored. This handles the inconsistent formatting common in Volve `.txt` files without any manual editing.

### Statistical wavelet extraction
Rather than assuming a Ricker wavelet (which introduces frequency bias), this pipeline extracts the wavelet directly from the seismic data using **autocorrelation of the full bandpass-filtered trace**, then applies a Hann taper. This honours the White Reflectivity Assumption and produces a data-driven, zero-phase equivalent wavelet.

### 2D optimizer
A brute-force grid search over **time shifts (±60ms in 2ms steps)** and **phase rotations (±180° in 5° steps)** maximises the Pearson cross-correlation between the synthetic and real seismic in the reservoir window. Phase rotation uses the Hilbert transform for analytical signal rotation.

### Stretch & squeeze
Non-linear time warping is implemented using `scipy.interp1d` on user-defined anchor pairs. The user hovers over the interactive Plotly dashboard to read off the time of each misaligned feature, enters those as anchor pairs, and the warp function non-linearly adjusts the time-depth relationship to match the seismic.

---

## 📊 Dataset

This project uses the **Volve Field Dataset**, openly released by Equinor in 2018.

- **Field:** Volve, Norwegian North Sea
- **Well:** 15/9-F-11 T2
- **Operator:** Equinor (formerly Statoil)
- **Licence:** Open, free for research and commercial use
- **Download:** [https://www.equinor.com/energy/volve-data-sharing](https://www.equinor.com/energy/volve-data-sharing)

> Note: The large SEGY files (2GB and 20GB) are not included in this repository due to GitHub's file size limits. Download them directly from the Equinor Volve portal using the filenames listed in the Project Structure above.

---

## 🔮 Future Work

- [ ] Automate stretch & squeeze using Dynamic Time Warping (DTW)
- [ ] Add Bayesian wavelet extraction (Wiener filter approach)
- [ ] Export final time-depth table as a `.t2d` file for direct import into Petrel / Kingdom
- [ ] Connect to the [AI Sonic Log Generator](https://github.com/ParthaMitra659/ai-sonic-log-generator) — use the GAN-synthesised DT log as well tie input

---

## 👤 Author

**Partha Sarathi Mitra**  
Petroleum Engineer | Geophysics | AI/ML

- GitHub: [github.com/ParthaMitra659](https://github.com/ParthaMitra659)
- LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com)

---

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- [Equinor](https://www.equinor.com) for open-sourcing the Volve dataset
- [segyio](https://github.com/equinor/segyio) — Equinor's own SEGY reading library
- [lasio](https://github.com/kinverarity1/lasio) for LAS file parsing
