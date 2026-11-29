# Week 2 实验卡：改一个物理参数（mass）

> 目标：不是背命令，而是搞懂“改质量 → 仿真里发生了什么”。  
> 时间：20–30 分钟。  
> 做完标准：能不看本文回答最后的 6 个自测题。

---

## 0. 先理解：你要改的是什么

MuJoCo 用 `sesame.xml` 描述机器人。`base` 是躯干：

```xml
<body name="base">
  <inertial pos="0 0 0.006" mass="0.280" .../>
```

`mass="0.280"` = 躯干 0.280 kg。

整机总质量：

```text
base                 0.280 kg
4 个 upper link      4 × 0.020 = 0.080 kg
4 个 lower link      4 × 0.006 = 0.024 kg
-------------------------------------
total                0.384 kg
```

`validate-model` 会加载模型、摆成站立姿态、跑 5 秒物理，然后报告：

- `total_dynamic_mass_kg`：总质量
- `settled_height_m`：稳定后的机身高度
- `maximum_joint_error_rad`：目标关节角和实际关节角的差

它不训练、不走路；它只验证模型和物理。

---

## 1. 进目录 + 记录改前

```bash
cd /media/where/Data/github-project/sesame-sim/sesame-ml
source ~/sesame-env.sh

grep -n 'mass="0.280"' src/sesame_ml/assets/mjcf/sesame.xml
uv run sesame-ml validate-model --seconds 5
```

改前应看到：

```text
total_dynamic_mass_kg: 0.384
```

---

## 2. 备份 + 改 mass

```bash
cp src/sesame_ml/assets/mjcf/sesame.xml /tmp/sesame.xml.bak

sed -i 's/mass="0.280"/mass="0.380"/' \
  src/sesame_ml/assets/mjcf/sesame.xml

grep -n 'mass="0.380"' src/sesame_ml/assets/mjcf/sesame.xml
git diff -- src/sesame_ml/assets/mjcf/sesame.xml
```

`git diff` 应该只有一行：`0.280` → `0.380`。

---

## 3. 改后验证

```bash
uv run sesame-ml validate-model --seconds 5
```

应看到：

```text
total_dynamic_mass_kg: 0.484
```

如果还是 `0.384`：改错文件 / 没保存 / 改的不是 base 那一行。

同时观察：

- `settled_height_m` 是否变低
- `maximum_joint_error_rad` 是否变大

> 变重 → 重力负载变大 → 舵机需要更大扭矩；仿真里舵机有 0.18 Nm 饱和，所以可能下沉、误差变大。

---

## 4. 可选：看行为差异（推荐做一次）

`validate-model` 只跑站立姿态，不跑策略。想看“动作差异”，用 `--no-randomization` 隔离质量变量：

```bash
OUT=artifacts/mass-test-$(date +%Y%m%d-%H%M%S)

uv run sesame-ml evaluate \
  --env SesameStand-v0 \
  --policy cpg \
  --episodes 3 \
  --videos 1 \
  --no-randomization \
  --output "$OUT"
```

看 `$OUT/report.json` 里的 `success`、`fall`、`energy`、`height`，并打开视频。

> 更严谨的 A/B：改之前先跑一次同样的命令到 `mass-before`，改完再跑 `mass-after`。

---

## 5. 必须还原

```bash
cp /tmp/sesame.xml.bak src/sesame_ml/assets/mjcf/sesame.xml
# 或者只还原这个文件：
# git checkout -- src/sesame_ml/assets/mjcf/sesame.xml

uv run sesame-ml validate-model --seconds 5
```

应回到：

```text
total_dynamic_mass_kg: 0.384
```

再确认：

```bash
git diff -- src/sesame_ml/assets/mjcf/sesame.xml
```

没有输出 = 已还原。

---

## 6. 自测题（答案在最后，先别看）

1. base 的 mass 在哪一行？
2. 0.384 kg 是怎么加出来的？
3. 把 0.280 改成 0.380 后，总质量是多少？
4. 为什么 `validate-model` 看不到“走路”变化？
5. 为什么质量变大后，机身可能变低 / 关节误差变大？
6. 怎么只还原 XML，不碰其他文件？

---

## 7. 常见问题

- `grep` 找不到 `mass="0.280"`：文件可能已改过或不在当前目录；先 `pwd` 和 `git status`。
- `validate-model` 质量没变：确认改的是 `src/sesame_ml/assets/mjcf/sesame.xml`，不是 `core.py`。
- `git diff` 显示很多文件：你改到了别处；只对 XML 路径执行 `git checkout --`。
- `view` 黑屏：不用管，用 `evaluate --videos 1` 看 MP4。
- 不要直接 `git checkout .`，会把你其他改动也还原。

---

## 8. 完成标准

- [ ] 改前 0.384，改后 0.484
- [ ] `git diff` 只有 mass 一行
- [ ] 至少看过一次 validate 输出（或 mass-test 视频）
- [ ] 已还原，`git diff` 为空
- [ ] 能回答 6 个自测题

---

## 自测题答案

1. 第 79 行（当前版本；行号可能随更新变化，用 `grep -n` 查）。
2. `0.280 + 4×0.020 + 4×0.006 = 0.384`。
3. `0.380 + 0.080 + 0.024 = 0.484`。
4. `validate-model` 只加载模型、摆站立姿态、跑物理；它不创建策略、不执行 action。
5. 重力负载 `mg` 变大，舵机需要更大扭矩；仿真舵机有 0.18 Nm 饱和，可能托不住，导致高度下降、关节误差变大。
6. `git checkout -- src/sesame_ml/assets/mjcf/sesame.xml`，只还原这一个路径。

---

## 附：我这次实测的结果（供复盘）

用 `--no-randomization`、`SesameStand-v0`、cpg、5 episodes 做的受控对比：

| 指标 | 0.384 kg | 0.484 kg | 变化 |
|---|---:|---:|---:|
| `validate` 总质量 | 0.384 | 0.484 | +0.100 kg |
| `validate` 稳定高度 | 0.046681 m | 0.046631 m | **−0.00005 m（−0.05 mm）** |
| `validate` 最大关节误差 | 0.000306 rad | 0.000396 rad | **+0.00009 rad（+0.005°）** |
| Stand 成功率 | 1.0 | 1.0 | 不变 |
| Stand 摔倒率 | 0.0 | 0.0 | 不变 |
| Stand 平均能耗 | 0.016015 J | 0.016380 J | **+2.3%** |

### 结论

- 质量 +26%，站立仍然成功，视频几乎看不出差别。
- 高度只降了 **0.05 mm**，关节误差只增加 **0.005°**；这低于肉眼/视频分辨率。
- 原因是站立时四个脚分担重量，粗略估算每个舵机只需约 **0.04–0.05 Nm**，远低于 0.18 Nm 饱和；所以没有“托不住”。
- 唯一稳定可见的是**能耗 +2.3%**，但视频也看不出来。

**这不是实验失败，而是一个有效的“零结果”：**
> 在当前质量范围和站立任务下，质量变化被舵机余量吸收了；想看明显效果，需要更大质量、更弱舵机，或换成动态任务（Locomotion/Recovery）。

### 这次学到的实验方法

1. 先写假设：质量 +0.1 kg → 高度下降 / 关节误差变大。
2. 用 `--no-randomization` 隔离变量。
3. 用数字（validate/report）判断，不靠视频肉眼。
4. 如果变化小于测量/视觉分辨率，就承认“在这个范围内不敏感”，不要硬编一个明显结论。
5. 想看到现象，就增大扰动或换更敏感的任务。
