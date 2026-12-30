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

The [release](https://huggingface.co/haocui/xx-wam-mem-0.5-preview/tree/6791123ac4ba235b2340b3918ff0aed35a69cec7/weights/robodojo_release_20K_44nodes_261123_s020000) is pinned at Hub revision `6791123ac4ba235b2340b3918ff0aed35a69cec7`. The XPolicyLab adapter is `policy/XX_WAM_MEM`. Run its `install.sh` and `download_checkpoint.sh` as described in the adapter README. The 25 downloaded files include the two policy exports, configuration, dataset statistics, the model manifest, Wan inference assets and RynnBrain.

The [official RoboDojo Sim leaderboard](https://robodojo-benchmark.com/leaderboard#robodojo) lists this model as **EffectWAM-Preview**. The evaluation covered 42 tasks across three simulator seeds (6,300 episodes). Overall metrics weight the five capability dimensions equally.

| Environment seed | Overall SR (%) | Overall Score |
|---|---:|---:|
| 0 | 42.23 | 47.50 |
| 1 | 41.98 | 47.59 |
| 2 | 41.68 | 47.25 |
| Mean ± population SD | 41.97 ± 0.22 | 47.45 ± 0.14 |

Inference uses BF16, sampler seed 1, 10 steps, shift 1, prediction horizon 32, replanning interval 16 and history stride 25. [RoboDojo protocol](https://robodojo-benchmark.com/leaderboard/protocol?lang=en)
