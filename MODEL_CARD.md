---
language: en
tags:
- robotics
- robodojo
- world-action-model
---

# EffectWAM Large (s020000)

EffectWAM Large is a 26.7B world-action model from iFLYTEK and LindenBot. For RoboDojo simulation, it uses RynnBrain-8B on CPU to encode the first head-camera image and instruction. The GPU action policy consumes RGB observations and bimanual Cartesian state and generates absolute EE16 actions for ARX X5. [Technical report](https://arxiv.org/abs/2611.32053)

## Release and evaluation

The release is pinned at Hub revision `22b36d80aa5f439b79381b9b4875c908bd7ee80b`. The XPolicyLab adapter is `policy/XX_WAM_MEM`. Run its `install.sh` and `download_checkpoint.sh` as described in the adapter README. The download includes the two policy exports, dataset statistics, the model manifest, Wan inference assets and RynnBrain.

| Environment seed | Overall SR (%) | Overall Score |
|---|---:|---:|
| 0 | 34.05 | 40.31 |
| 1 | 33.45 | 39.86 |
| 2 | 34.08 | 40.77 |
| Mean ± population SD | 33.86 ± 0.29 | 40.31 ± 0.37 |

These are local results for the release, with 6,300 episodes across 42 tasks and three simulator seeds. Overall metrics weight the five capability dimensions equally. Inference uses BF16, sampler seed 1, 10 steps, shift 1, prediction horizon 32, replanning interval 16 and history stride 25. [RoboDojo protocol](https://robodojo-benchmark.com/leaderboard/protocol?lang=en)
