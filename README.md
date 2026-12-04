# EffectWAM Large (s020000) · RoboDojo Sim

本仓库发布 EffectWAM Large 在 RoboDojo Sim 上的本地评测材料。使用同一份 `s020000` 权重完成 42 个任务、3 组环境 seed，共 6,300 个回合。按官方脚本汇总，平均成功率为 **33.86% ± 0.29 个百分点**，平均得分为 **40.31 ± 0.37**。[逐任务成绩](results/RoboDojo/_summary.md) · [评测权重](https://huggingface.co/haocui/xx-wam-mem-0.5-preview/tree/22b36d80aa5f439b79381b9b4875c908bd7ee80b)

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
