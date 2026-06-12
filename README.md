# The Geometric Origin of Scaling Laws: Manifold Expansion and Universal Phonetic Grounding in Self-Supervised Speech Models

This repository provides the complete experimental pipeline for investigating the internal representation dynamics of SSL (wav2vec2, XLS-R) across 24 Fleurs languages and one Chinese dialect---Rucheng.

---

## ⚡ Quick Start: Choose Your Environment

Before you begin, decide which environment fits your system. **Option 3 (Docker) is highly recommended** for cross-platform consistency.

| Method | Best For... | Prerequisites |
| :--- | :--- | :--- |
| **Option 1: Windows** | Native execution on Windows | WinPython 3.12.9.0, FFmpeg 7.1.1 |
| **Option 2: Linux/Mac** | Native execution on Unix | `pyenv` (Python 3.12.9), System FFmpeg |
| **Option 3: Docker** | **Recommended** (Any OS) | Docker Desktop / Engine |

---

## 📋 System Requirements

*   **Storage:** ~1TB free space recommended (Datasets + Inferred features).
*   **Memory:** 128GB RAM (Optimized for Large-Scale Hidden Layers).
    *   *Note:* If you have less RAM, decrease `BATCH_LAYERS` or `BATCH_LAYERS_OVERRIDE` in scripts `00_15_extract_xlsr-53_layers.py`, `00_16_extract_xls-r-300m_layers.py`, and `00_18_extract_xls-r-2b_layers.py`.

## 📋 Compute & Hardware Optimization

*   **Performance Baseline:** This pipeline is currently optimized for high-capacity CPU/NPU processing. On an **AMD Ryzen AI Max+ 395 (Strix Halo)**, the full analysis (scripts 00 - 14) completes in approximately **one day**.
*   **Hardware Acceleration:** Utilizing a properly configured ROCm/CUDA GPU environment will significantly reduce processing time.
*   **GPU Fallback:** If scripts `00_15*.py` – `00_18*.py` encounter stability issues due to GPU configurations or VRAM constraints, manually force CPU execution by updating the device logic:
    *   **From:** `device = torch.device("cuda" if torch.cuda.is_available() else "cpu")`
    *   **To:** `device = "cpu"`

---

## 🛠️ Environment Setup

### Option 1: Windows (Native)
1.  **Python:** Download [WinPython 3.12.9.0](https://github.com/winpython/winpython/releases/download/13.1.202502222final/Winpython64-3.12.9.0dot.exe) and extract to a directory with sufficient free space (~3TB to host experimental output).
2.  **FFmpeg:** Extract [FFmpeg 7.1.1 Shared Build](https://github.com/GyanD/codexffmpeg/releases/download/7.1.1/ffmpeg-7.1.1-full_build-shared.7z) so binaries are at: `.../ffmpeg-7.1.1-full_build-shared/bin`. Note: `.../` refers to your WinPython `notebooks/` folder.
3.  **Scripts:** Place all files from `scripts.zip` into your WinPython `notebooks/` folder.

### Option 2: Linux / macOS (Native)
1.  **Dependencies:** Install `pyenv` and `ffmpeg` via your package manager (`apt`, `pacman`, or `brew`).
2.  **Python Setup:**
    ```bash
    pyenv install 3.12.9
    pyenv local 3.12.9 
    # Run `python --version` inside the project folder to ensure 3.12.9 is active. 
    # If the version is incorrect, please consult pyenv guides to configure your shell (bash/zsh) settings.
    ```
3.  **Scripts:** 
    ```bash
    mkdir ~/nyquist && cd ~/nyquist
    unzip scripts.zip
    ```

### Option 3: Docker (Recommended)
Please refer to [DOCKER_GUIDE.md](./DOCKER_GUIDE.md) for automated image building and container execution instructions.

---

## 🐍 Python Virtual Environments
Regardless of the OS chosen above, you may use virtual environment to handle dependency conflicts:

### `geometry_env`
Used across uses of all scripts.
*   **Installation (Linux/Mac):**
    ```bash
    python3 -m venv geometry_env && source geometry_env/bin/activate
    pip install -r environment_geometry_winpython3.12.9.0.txt
    ```
*    **Actication (Linux/Mac):**
    ```bash
    source geometry_env/bin/activate
    ```
*    **Actication (Windows-WinPython):**
    ```cmd
    geometry_env/Scripts/activate
    ```
	or,
    ```powershell
    geometry_env/Scripts/activate
    ```
---

## 🚀 Execution Pipeline

### Project Folder File Check
Your root directory (`$DRIVE$\WPy64-31290\notebooks` on Windows, `~/nyquist/` on Linux/Mac/Docker) should contain:
```text
│  00_00_dl_models.py
│  00_01_download_fleurs.py
│  00_02_copy_hn_rucheng.py
│  ...
│  14_rebuttal_problem_03_intrinsic_dimension_compare_plot_langs_Fig13_fig-id_language_paths.py
│  environment_geometry_winpython3.12.9.0.txt
│  hn_rucheng_1_hours_merged.wav
│  README.md
└─.../
```

Execute scripts in **strict numerical order** (`00` to `14`).

### Phase 1: Data Acquisition
1.  **Download Models:** Run `python 00_00_dl_models.py` (`geometry_env`).
2.  **Download Datasets:** 
    *   **FLEURS:** `00_01_download_fleurs.py` (`geometry_env`).
    *   **Rucheng Dialect:** Ensure `hn_rucheng_1_hours_merged.wav` is in the root directory, then run `00_02_copy_hn_rucheng.py` (Source link for Rucheng dialect: https://www.bilibili.com/video/BV1uX4y1K78X/).

### Phase 2: Inference (Feature Extraction, 12 hours on CPU)

This stage extracts high-dimensional activations (stored as $X\_flat\_stable\_1hours.npy$) from the hidden layers of the selected models.

*   **Manual Execution:** Run `python 00_1x_extract_xxxx_layers.py natural` for individual models.
*   **Automated Execution:** Run `00_15-18_infer.bat` (Windows) or `00_15-18_infer.sh` (Linux) to process the entire suite.

> [!CAUTION]
> **⚠️ Low-Memory Warning:** These scripts are optimized for **128GB RAM**. If your host machine has less than this, you **must** manually decrease the `BATCH_LAYERS` or `BATCH_LAYERS_OVERRIDE` variables within scripts `00_15_*.py` through `00_18_*.py`. Failure to do so will likely cause the Python process to be terminated by the system's Out-Of-Memory (OOM) killer.
	
### Phase 3: Data Re-organization
Initially, data is language-centric. Reorganize it to facilitate across-layer metrics:
*   **Manual Example:** `python 00_21_data_copy_reorganize.py natural wav2vec2-xls-r-2b`
*   **Automated:** Run `00_23_re-organize.bat` or `00_23_bash re-organize.sh` (`geometry_env`).

*To revert to language-wise structure, use `00_23_re-organize_reverse.py` or the provided `00_23_re-organize_reverse.sh` shell scripts.*

### Phase 4: Analysis & Visualization (15 hours on CPU)
Ensure `geometry_env` is active.
*   **Ground Truth (WALS & PHOIBLE):** Scripts `00_98_*.py` and `00_99_*.py`.
*   **Mantel Correlation Analysis (Figure 1):** Script `01_*.py`.
*   **Manifold_Comparison (Figure 2):** Scripts `02_*.py`.
*   **Temporal Entropy (Figure 3):** Scripts `03_*.py`.
*   **Manifold Alignment (Figure 4):** Scripts `04_*.py`.
*   **Meanshift Calculation:** Script `05_*.py`.
*   **Functional Hierarchy Comparison (Figure 5):** Script `06_*.py`.
*   **Functional Disentanglement of Tone and Syllable (Figure 6):** Script `07_*.py`.
*   **LDA Dimensions & Projection (Figures 7 & 8):** Script `08_*.py`.
*   **Neuron 1815 Phase-Locked Synchronization (Figure 9):** Script `09_*.py`.
*   **Conspiracy Matrix at Layer 38 (Figure 10):** Script `10_*.py`.
*   **Universal Phonetic Grounding at Layer 38 (Figure 11):** Scripts `11_*.py`.
*   **Triple Convergence of the Rucheng Dialect (Figure 12):** Scripts `12_*.py`.
*   **Tables 2 ~ 5:** Scripts `13_*.py`.
*   **Intrinsic Dimension Trajectories (Figure 13):** Script `14_*.py`.

*   **Automated Execution:** Run `run_all.bat` (Windows) or `run_all.sh` (Linux) to process the entire suite. You need to close the plotted figures (at the time when they pop up) to have the automation to continue in the process.

---

## 📝 Important Notes
*   **Pathing:** Windows scripts expect the WinPython `notebooks/` structure. On Linux, ensure scripts remain in the project root.
*   **Numerical Precision:** Discrepancies may occur due to CPU floating-point variations (IEEE 754). This is expected behavior.

---
