# Sesame Sim2Real Lab · Week 2

> 主题：读懂仿真契约 + 一个参数实验 + 视频观察  
> 环境：Deepin 25 / CPU-only / torch 2.13.0+cpu / MuJoCo 3.6.0  
> 前置：Week 1 的 cpg baseline（6 个 MP4 + report.json）

## Week 2 做了什么

- 读了 `docs/getting-started.md`、`docs/simulation.md`、`docs/architecture.md`
- 找到 MJCF / URDF：`assets/mjcf/sesame.xml`、`assets/urdf/`
- 找到任务代码：`core.py` 的 Task / observation / reward / success
- 做了一次 base mass A/B：`0.280 → 0.380 kg`（总质量 `0.384 → 0.484 kg`），再还原
- 看了 6 个 baseline 视频，整理了 5 条现象
- 把结果归档到 `sesame-robot/week8/week2/`

## 关键结果：mass +0.1 kg

| 指标 | 0.384 kg | 0.484 kg | 变化 |
|---|---:|---:|---:|
| `validate` 稳定高度 | 0.046681 m | 0.046631 m | **−0.05 mm** |
| `validate` 最大关节误差 | 0.000306 rad | 0.000396 rad | **+0.005°** |
| Stand 成功率 | 100% | 100% | 不变 |
| Stand 摔倒率 | 0% | 0% | 不变 |
| Stand 平均能耗 | 0.016015 J | 0.016380 J | **+2.3%** |

**结论：** 质量 +26%，站立仍然成功；高度/关节误差的变化低于视频分辨率。  
站立时四个脚分担重量，粗略估算每个舵机只需 0.04–0.05 Nm，远低于 0.18 Nm 饱和，所以没有“托不住”。

这是一个有效的**零结果**：参数变化被系统余量吸收了。想看明显效果，需要更大质量、更弱舵机或动态任务。

## 目录

```text
week2/
├─ README.md
├─ notes/week2.md                  # 详细复盘 + 代码地图 + 视频观察
├─ docs/code-map.md                # observation/reward/success 位置
├─ labs/
│  ├─ parameter-mass.md            # mass 实验完整步骤
│  └─ video-observations.md        # 视频观察任务卡
├─ results/
│  ├─ mass-experiment/
│  │  ├─ before/                   # 0.384 kg 的 report + csv
│  │  ├─ after/                    # 0.484 kg 的 report + csv
│  │  └─ comparison.md
│  └─ contact-sheets/              # 3 个视频预览图
└─ NOTICE.md
```

完整 6 个 MP4 在 Week 1 仓库：https://github.com/where521/sesame-sim-week1  
本地归档：`sesame-robot/week8/week1/results/baseline-eval/videos/`

## 复现 mass 实验

见 [labs/parameter-mass.md](labs/parameter-mass.md)。核心命令：

```bash
cd /media/where/Data/github-project/sesame-sim/sesame-ml
source ~/sesame-env.sh

uv run sesame-ml validate-model --seconds 5
cp src/sesame_ml/assets/mjcf/sesame.xml /tmp/sesame.xml.bak
sed -i 's/mass="0.280"/mass="0.380"/' src/sesame_ml/assets/mjcf/sesame.xml
uv run sesame-ml validate-model --seconds 5
cp /tmp/sesame.xml.bak src/sesame_ml/assets/mjcf/sesame.xml
```

## 尚未做

- ❌ PPO smoke test（Week 3）
- ❌ Stand PPO 训练（Week 3）
- ❌ 真机 / sim2real 部署（以后）

## 上游与许可

- 上游仿真/训练栈：[lukehollis/sesame-ml](https://github.com/lukehollis/sesame-ml)（Apache-2.0）
- `core.py` 是社区重建版（PR #2），不是官方原文件
- `sesame.xml` 来自上游；本仓库只记录我改的参数和结果
