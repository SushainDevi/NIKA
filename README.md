# NIKA: Neuro-Symbolic Intrinsic Knowledge Architecture

![Neural Pathways](V4_Qwen_14B/visualizations/neural_pathways_20260324_071501.png)

## 🔬 Overview & Motivation
**NIKA (Neuro-Symbolic Intrinsic Knowledge Architecture)** is a comprehensive research framework focused on **Mechanistic Interpretability** and **Model Surgery**. 

The primary objective of this project is to decode how internal knowledge is represented across disparate neural architectures—from Large Language Models to Generative Media models—and to develop minimally invasive "surgical" techniques to manipulate these states. By mapping internal activations to symbolic logic, NIKA aims to improve model alignment, truthfulness, and reasoning reliability.

## 🧠 Architectures Studied
This repository contains targeted experiments, probing methodologies, and surgical adapter implementations across multiple state-of-the-art models:
- **Large Language Models (LLMs):** Deepseek-R1-Distil-Qwen32B, Mistral-7B, Qwen-14B, Qwen-32B
- **Generative Media:** Stable Diffusion XL (Visual), MusicGen (Audio)

## ⚙️ Key Research Methodologies
1. **Layer Probing & Truth Directions:** Training linear probes on residual stream activations to identify and isolate specific "truth" vectors within the network's latent space.
2. **Model Surgery:** Designing custom adapters (`.safetensors`) to surgically intervene at specific layers, steering model behavior without full fine-tuning.
3. **Resonance & Domino Analysis:** Mapping "dead zones," identifying "keystone layers" where reasoning crystallizes, and studying how interventions propagate (domino effect) or trigger over-corrections (rebound effect) in forward passes.

---

## 📂 Repository Navigation & Data Dictionary

Due to file size constraints, heavy artifacts (e.g., `.pkl` activations, `.npy` truth directions, and `.safetensors` model weights) are hosted externally. This repository contains the core logic (Jupyter Notebooks), quantitative results (`.csv`, `.json`), and qualitative visual evidence (`.png`).

### `V4_Mistral_7B/`
Focuses on baseline mechanistic analysis and surgical results for Mistral-7B.
* **Code:** `NIKAxMistral_7B.ipynb`
* **Data & Results:** Layer accuracy benchmarks (`.csv`), validation results, and surgical metrics.
* **Visuals:** Surgical intervention plans and comprehensive summary heatmaps (`nika_v4_comprehensive_summary.png`).

### `V4_Qwen_14B/` & `V4_Qwen_32B/`
Contains highly structured pipelines tracking the lifecycle of an intervention.
* **Code:** `nikaxqwen-3-14B.ipynb`, `nikaxqwen-3.ipynb`
* **Data Folders:** * `01_probes/`: JSON/CSV summaries of probe accuracy across layers.
  * `03_calibration/`: Optimal configuration matrices for surgical interventions.
  * `04_surgery/` & `06_rebound_effect/`: Metrics on how interventions improve performance vs. where they cause temporal rebounds.
* **Visuals (`09_visualizations/`):** 3D neural network mappings, PCA dimensional reductions of layer 24, and truth propagation graphs.

### `V4_Deepseek-R1-Distil-Qwen32B/`
Explores advanced continuous reasoning and meta-cognition.
* **Code:** `nika-v4.ipynb`
* **Data & Results:** Contains complex experimental logs including `escape_velocity`, `meta_cognition`, and `mobius` temperature testing. Maps baseline reasoning against forced reversals.
* **Visuals:** Meta-cognition reasoning maps, layer probe results, and behavioral signatures post-surgery.

### `V5_Diffusion/` & `V5_Diffusion_Controlled/`
Adapting LLM interpretability techniques to visual U-Net architectures.
* **Code:** `nikaxDiffusion.ipynb`
* **Data & Results:** JSON reports on extreme time-step interventions and rebound effects during the denoising process. Includes the complete `SDXL_NIKA_COMPLETE_REPORT.md`.
* **Visuals:** Visual proofs of U-Net compression zones, 3D architecture mappings, and the "three regimes" of diffusion denoising (`three_regimes_20260327_095937.png`).

### `V5_MusicGen/`
Translating NIKA's surgical framework into the audio generation domain.
* **Code:** `nikaxMusicGen.ipynb`
* **Data & Results:** Rigorous audio probe results, decoder rebound analysis, and structural layer info.
* **Visuals:** Audio truth geometry plots and decoder rebound analysis tracking waveform alignment.

### `Visuals/` (Root Directory)
The master collection of the most significant theoretical graphics developed during the research.
* Highlights include the **Dead Zone Atlas** (`figure1_dead_zone_atlas.png`), **Keystone Identification** (`figure2_keystone.png`), and **Domino Effect Heatmaps** (`figure4_domino.png`).

---

## 📊 Understanding the Data Formats
- **`.json` files:** Contain aggregated metrics, configuration parameters for model surgery, and behavioral validation scores.
- **`.csv` files:** Time-series data tracking truth propagation across layers and layer-by-layer probe accuracy.
- **`.png` files:** Auto-generated analytical plots validating the hypotheses (e.g., PCA projections, activation heatmaps, 3D network visualizations).

## 📥 Accessing Raw Weights & Activations
*Note: To reproduce these experiments, the heavy activation states and surgical adapter weights are required.*
*(Insert link to your HuggingFace / Google Drive / Zenodo here)*
- [Download Mistral-7B Adapters](#)
- [Download Qwen/Deepseek Activations](#)
- [Download Diffusion Checkpoints](#)

---
*Author: Sushain* *Developed as an independent research initiative for graduate studies in Artificial Intelligence and Machine Learning.*
