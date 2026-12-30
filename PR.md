## Policy

**EffectWAM Large (s020000)** from iFLYTEK and LindenBot. The adapter is `policy/XX_WAM_MEM/`. The implementation under `upstream/` includes the inference model, data preparation, and training code. [Technical report](https://arxiv.org/abs/2611.32053)

- Benchmark and embodiment — RoboDojo Sim, `arx_x5`, absolute bimanual end-effector actions (`ee`, 16 values per action).
- Model types — WAM with a VLM encoder. EffectWAM learns visual change relative to the current observation and jointly predicts that change and an executable action chunk through flow matching. Action Grounding adds supervision from measured end-effector and gripper changes.
- Training support — preprocessing and distributed training entry points are included. Reproducing the joint training run requires the initializers and full Wan preprocessing assets listed in the policy README.
- Policy inputs — three RGB views, end-effector state and the task instruction. RynnBrain encodes the first head-camera observation and instruction online on CPU. The released configuration uses a 32-action horizon and executes up to 16 actions before replanning.

## Components

- [x] Installation script and version constraints, with isolated dependencies for the RynnBrain encoder.
- [x] Model wrapper and package initializer. The adapter consumes the RGB arrays supplied by XPolicyLab. Shared helpers pack state and unpack actions in the robot's declared order.
- [x] WebSocket deployment configuration, combined evaluation launcher, and separate policy-server and environment-client launchers.
- [x] The deployment loop records an observation for every executed action and truncates the chunk when the episode ends.
- [x] Data preparation, training launcher, and policy README with runnable examples.

## Testing

- [x] The installer ran from an empty Python 3.10 virtual environment, with isolated site packages. Dependency checks passed, and the resulting policy server completed the encoded-image debug run.
- [x] Shell syntax, Python compilation, and both EE-action regression tests passed. The tests cover a client with an omitted action type, an explicitly incompatible action type, and episode history.
- [x] The adapter uses XPolicyLab's server-side image decoding. Vendored offline readers consume LeRobot media and standalone images. Raw and encoded debug inputs each completed 10 episodes with the released weights. Both clients logged the following tail.

```text
[TestEnv] Action Step: 19 / 20 (step_limit)
[TestEnv] Check Episode End: True
[TestEnv] Check Episode End: True
[TestEnv] Episode finished
[MAIN] eval finished
```

- [x] A fresh cross-machine replay of `stack_bowls` with the official simulator client completed all 25 native layouts of the standard variant at seed 0. Success was **23/25 (92%)**, with score **93.20**. All 75 videos matched the episode results.

## Checkpoint

From `policy/XX_WAM_MEM/` in the policy environment, run the following. The downloader verifies 25 files against revision `6791123ac4ba235b2340b3918ff0aed35a69cec7`, including the action expert, grounding export, configuration, normalization statistics, model manifest, Wan deployment assets, and RynnBrain. [Hugging Face release](https://huggingface.co/haocui/xx-wam-mem-0.5-preview/tree/6791123ac4ba235b2340b3918ff0aed35a69cec7/weights/robodojo_release_20K_44nodes_261123_s020000)

```bash
export EFFECTWAM_ASSETS="$PWD/checkpoints/s020000"
bash download_checkpoint.sh "$EFFECTWAM_ASSETS"
```

## Official RoboDojo Sim Evaluation

The [official RoboDojo Sim leaderboard](https://robodojo-benchmark.com/leaderboard#robodojo) lists this model as **EffectWAM-Preview**. The evaluation covered 42 tasks across three simulator seeds (126 task–seed combinations and 6,300 episodes). Overall metrics weight the five capability dimensions equally. The final row reports the mean and population standard deviation across the three simulator seeds.

| Simulator seed | Overall success rate (%) | Overall score |
|---|---:|---:|
| 0 | 42.23 | 47.50 |
| 1 | 41.98 | 47.59 |
| 2 | 41.68 | 47.25 |
| Mean ± SD | **41.97 ± 0.22** | **47.45 ± 0.14** |

## Local evaluation archive

The submission archive `results-s020000.tar` contains the local evaluation summary (`_summary.md`), 162 original result JSON files and 18,900 videos covering all three views. Its digest is supplied in `results-s020000.tar.sha256`.

The archived runs used the project's pinned RoboDojo runtime, based on `08b7ee46034c3d0c8a389b2b7bfc138f4d55ee4d`, with its recovery and result-output patches and XPolicyLab `bb9a0b5f5136a74503b679af830bfd0a3a837d5c`. This integration targets XPolicyLab `e17e8b0934d193374a1aa16d90c9f0c64ca46d2e`. The two model exports, normalization statistics and inference settings were verified against the archived run's checkpoint bundle.

## Release commitment

We commit to releasing the evaluated checkpoint, training and deployment code, configurations, model loading and inference instructions, and evaluation instructions through XPolicyLab within three days of leaderboard listing. We will also make the evaluation videos available for community inspection. [RoboDojo publication protocol](https://robodojo-benchmark.com/leaderboard/protocol?lang=en)

## Resources and limitations

The policy process used one NVIDIA A40 and reached approximately 39.2 GiB of GPU memory in the validation run. The server's peak resident set was about 62 GiB on this host, and the online BF16 encoder used an eight-thread OpenMP/MKL configuration. The simulator ran separately on an RTX 4090. The verified deployment uses one environment per client. Training configuration and CLI entry points were checked.
