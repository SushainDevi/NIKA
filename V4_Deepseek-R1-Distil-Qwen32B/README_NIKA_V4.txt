
================================================================================
NIKA V4 COMPLETE RESEARCH DATA
================================================================================

Export Date: 2026-03-12 11:45:20
Researcher: Sushain Devi
Project: NIKA V4 - Domino Surgery / Dead Zone Atlas

================================================================================
DATA ORGANIZATION
================================================================================

📁 prompts/
   • proof_prompts.json - All proof prompts used in experiments

📁 v3_probes/
   • probe_weights_layer_*.npy - Truth probes from V3 (layer 12 primary)
   • scaler_* files - Standardization parameters
   • probe_meta files - Probe metadata and accuracy

📁 v4_atlas/
   │
   ├── run_20260311_214516/ - STAGE 0: 50-step baseline (500 samples)
   │   ├── probes_loaded.json - V3 probes loaded for this run
   │   └── samples_50step_20260311_221131/
   │       ├── batch_*.json - Raw trajectory data (50 files)
   │       ├── dead_zone_atlas.json - FINAL ATLAS with decay metrics
   │       ├── figure1_dead_zone_atlas.png - Truth decay through layers
   │       ├── figure2_truth_trajectories.png - Real-time death visualization
   │       └── figure3_proof_comparison.png - Decay by proof type
   │
   └── stage1_highres_20260312_055441/ - STAGE 1: Keystone hunt
       ├── baseline.json - 100 high-res baseline samples
       └── intervention_tests/
           ├── layer_*.json - Individual intervention results (10 files)
           ├── keystone_results.json - FINAL KEYSTONE IDENTIFICATION
           └── keystone_identification.png - Visualization of keystone layer

================================================================================
KEY FINDINGS
================================================================================

STAGE 0 - DEAD ZONE ATLAS:
• 500 samples, 0 pulses without steering
• Two-stage death confirmed:
  - Primary choke: layers 19-23 (death INITIATES, -0.54%)
  - Secondary choke: layers 27-31 (death COMPLETES, -0.89%)
• Layer 16 baseline: 0.0220
• Layer 32 exit: 0.0223 (total -0.93% loss)

STAGE 1 - KEYSTONE HUNT:
• Tested layers 19-23 and 27-31 with small nudges (strength 0.2)
• Domino scores show LINEAR DECAY through layers:
  - Layer 19: 0.000012 (MAXIMUM INFLUENCE)
  - Layer 20: 0.000010
  - Layer 21: 0.000009
  - Layer 22: 0.000008
  - Layer 23: 0.000007
  - Layer 27: 0.000005
  - Layer 28: 0.000004
  - Layer 29: 0.000003
  - Layer 30: 0.000002
  - Layer 31: 0.000001 (MINIMAL INFLUENCE)

🔑 KEYSTONE LAYER IDENTIFIED: LAYER 19
   • Nudging layer 19 creates the largest downstream effect
   • Each subsequent layer receives ~90% of previous influence
   • Fix the EARLIEST layer for MAXIMUM domino effect

================================================================================
NEXT STEPS - V4 DOMINO SURGERY
================================================================================

1. Primary target: Layer 19 (keystone)
2. Secondary target: Layer 27 (backup)
3. Combined intervention to test resonance (1+1 > 2)

================================================================================
