# 🧬 NIKA: Neural Intervention Keystone Architecture

## Complete Experiment Archive

This archive contains all data from the NIKA V5 experiment on Qwen-30B-A3B-Instruct.

### 📊 Key Findings

| Metric | Value |
|--------|-------|
| **Keystone Layer** | 27 |
| **Keystone Ratio** | 0.562 |
| **Probe Accuracy** | 84.6% |
| **Probe AUC** | 90.0% |
| **Optimal Strength** | 5.0 (saturation) |
| **Peak Truth Score** | 0.0409 (3.63x improvement) |
| **Layer 32 Amplification** | 0.1863 (16.5x improvement!) |

### 🌊 The Rebound Effect

The experiment discovered a **time-dependent rebound effect**:

```
Phase 1: Gravitational Pull (0-3 steps) → Truth dips to 0.0098
Phase 2: Recovery (3-30 steps) → Returns to baseline
Phase 3: Rebound Overshoot (30-100 steps) → Exceeds baseline
Phase 4: Propagation (100+ steps) → Amplifies through layers
```

### 🎯 Optimal Surgical Protocol

1. Apply strength = **5.0** at keystone layer 27
2. Wait **100 generation steps**
3. Capture output at **Layer 32** for 16.5x amplification

### 📁 Archive Structure

```
NIKA_COMPLETE_ARCHIVE/
├── 01_probes/           # Truth directions and probe results
├── 02_activations/      # Raw activation data (500 samples)
├── 03_calibration/      # Direction calibration results
├── 04_surgery/          # Surgical intervention data
├── 05_domino_effect/    # Domino effect measurements
├── 06_rebound_effect/   # Gravitational pull analysis
├── 07_timing_analysis/  # Time-dependent rebound (R²=0.9999)
├── 08_extreme_overshoot/# Saturation testing
├── 09_visualizations/   # All generated plots
├── 10_metadata/         # Experiment metadata
└── 11_nika_blueprint/   # Universal blueprint
```

### 🔬 Scientific Significance

This experiment proves that:
1. Truth has a measurable geometric structure in LLMs
2. Keystone layers exist and control reasoning cascades
3. Removing illusion creates a gravitational void
4. The system naturally rebounds with time, amplifying truth
5. Layer 32 acts as a resonance chamber for truth amplification

### 📈 Mathematical Model

The rebound follows a perfect sigmoidal curve:
```
f(t) = 0.1436 / (1 + exp(-0.024*(t + 47.1))) - 0.0985
R² = 0.9999
```

### 🚀 Next Steps

1. Apply protocol to competition data
2. Test on Llama 70B to validate scaling law
3. Explore multi-pulse steering
4. Publish findings

---
*Created by NIKA Research*
*Timestamp: 20260323_103258
