# EffectWAM Large (s020000) · RoboDojo Sim

EffectWAM Large（`s020000`）在 [RoboDojo 官方仿真评测](https://robodojo-benchmark.com/leaderboard#robodojo)中以 **EffectWAM-Preview** 上榜，XPolicyLab 策略名为 `XX_WAM_MEM`。评测覆盖五大能力维度、42 项任务、3 个随机种子，共 6,300 个回合。五个维度等权平均后的官方成绩为 **Overall SR（41.97 ± 0.22）%，Overall Score 47.45 ± 0.14**。

本仓库的[逐任务汇总](results/RoboDojo/_summary.md)、逐回合记录和视频均来自本地评测。[评测权重](https://huggingface.co/haocui/xx-wam-mem-0.5-preview/tree/6791123ac4ba235b2340b3918ff0aed35a69cec7/weights/robodojo_release_20K_44nodes_261123_s020000)

## 完整结果与视频

[下载完整结果归档 `results-s020000.tar`](https://huggingface.co/haocui/xx-wam-mem-0.5-preview/resolve/e968da089e3d23e9a9d6f1d2ad3f607739e51a4e/weights/results-s020000.tar)（42,869,196,800 字节）。归档包含 162 份原始 JSON、18,900 个头部及双腕视角 MP4 和官方脚本生成的汇总。也可以直接在本仓库浏览[逐回合记录和成绩](results/RoboDojo/)。

在本仓库根目录运行以下命令，可断点续传归档并校验 SHA-256。

```bash
curl -fL --retry 5 -C - -o results-s020000.tar 'https://huggingface.co/haocui/xx-wam-mem-0.5-preview/resolve/e968da089e3d23e9a9d6f1d2ad3f607739e51a4e/weights/results-s020000.tar'
sha256sum -c results-s020000.tar.sha256
```

## 复现材料

| 材料 | 内容 |
|---|---|
| [直接浏览适配器源码](policy/XX_WAM_MEM/) | 训练、推理、部署及运行说明 |
| [适配器补丁](xpolicylab-s020000.patch) | 将 `policy/XX_WAM_MEM/` 添加到 XPolicyLab，含推理和训练源码、配置及操作说明 |
| [适配器源码包](EffectWAM-Large-s020000-source.tar.gz) | 与补丁相同的源码，可直接解压到 XPolicyLab 根目录 |
| [模型卡](MODEL_CARD.md) · [技术报告](EffectWAM_v2.pdf) | 模型、输入与推理设置，以及方法说明 |
| [XPolicyLab PR 文案](PR.md) | 接口、资源需求与评测说明 |
| [验证记录](verification/) | 权重校验、环境安装、两种 debug 闭环和独立 Sim 复验 |
| [文件校验和](SHA256SUMS) | 下载完整归档后，在本仓库根目录运行 `sha256sum -c SHA256SUMS` |

复现时签出 XPolicyLab 的 `e17e8b0934d193374a1aa16d90c9f0c64ca46d2e`，应用补丁或解压源码包，再按 `policy/XX_WAM_MEM/README.md` 安装和下载权重。独立复验中，`stack_bowls` 标准场景 seed 0 完成 25 个布局，成功 23 次，得分 93.20。[XPolicyLab](https://github.com/XPolicyLab/XPolicyLab) · [复验结果](verification/sim-result.json)
