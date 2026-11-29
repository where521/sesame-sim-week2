# Week 2 复盘 · 读懂仿真契约

> 日期：2026-11-29  
> 前置：Week 1 的 cpg baseline（30 episodes / 6 视频）  
> 本周没有训练 PPO；PPO 是 Week 3。

## 1. 本周完成

- [x] 读 `docs/simulation.md`、`docs/architecture.md`（配合翻译，不逐字）
- [x] 找到 MJCF / URDF：`assets/mjcf/sesame.xml`、`assets/urdf/`
- [x] 找到任务代码：`core.py` 的 Task / observation / reward / success
- [x] 做 mass A/B：0.384 kg → 0.484 kg → 还原
- [x] 看 6 个 baseline 视频，写 5 条现象
- [x] 归档到 `week8/week2/`

## 2. 系统理解

```text
MuJoCo 500Hz
  → observation（43 维）
  → policy（cpg / ppo，50Hz）
  → action（8 维）
  → 舵机延迟/限速/饱和
  → 下一帧 MuJoCo
```

- 物理 500Hz，策略 50Hz，相机 15Hz。
- action 顺序：`R1,R2,L1,L2,R4,R3,L3,L4`。
- 站立角：`[135,45,45,135,0,180,0,180]` 度。
- MG90S 不反馈角度；策略看到的是“指令角”，不是真实关节角。
- 43 维 observation：up / accel / gyro / 指令角 / 关节速度（0）/ 上一帧 action / command / contact（0）/ goal（0）。

## 3. 任务代码地图

四个任务共用 `SesameEnv`，不是四个文件。

| 内容 | 位置 |
|---|---|
| `Task` 枚举 | `core.py:72–98` |
| `SesameEnvConfig` | `core.py:100–171` |
| `SesameEnv` | `core.py:205` |
| `_advance()` | `core.py:746` |
| fall 判定 | `core.py:819` |
| stable / recovered | `core.py:823–828` |
| success | `core.py:833–846` |
| reward | `core.py:847–870` |
| `_observation()` | `core.py:955–988` |
| 环境注册 | `envs/__init__.py:9–25` |

### 为什么 Recovery 是 `fall=0` 但 `success=0`

第 819 行：

```python
fall = ... (self.task is not Task.RECOVERY and ...)
```

Recovery 不用高度/倾角判 fall，因为它从倒地开始。  
成功要求：

```python
stable = height > 0.035 and upright > 0.9 and norm(gyro) < 0.5
recovered = stable 连续 >= 0.5 秒
```

cpg 一直躺着 → 没“再摔”（fall=0），但没稳定直立（success=0）。

## 4. mass A/B 实验

- 文件：`src/sesame_ml/assets/mjcf/sesame.xml:79`
- 改前：base 0.280 kg（总 0.384 kg）
- 改后：base 0.380 kg（总 0.484 kg）
- 评估：`SesameStand-v0` + cpg + `--no-randomization` + 5 episodes

| 指标 | 0.384 kg | 0.484 kg | 变化 |
|---|---:|---:|---:|
| 稳定高度 | 0.046681 m | 0.046631 m | −0.05 mm |
| 最大关节误差 | 0.000306 rad | 0.000396 rad | +0.005° |
| 成功率 | 100% | 100% | 不变 |
| 摔倒率 | 0% | 0% | 不变 |
| 能耗 | 0.016015 J | 0.016380 J | +2.3% |

**结论：** 质量 +26%，站立仍成功；视频看不出差别。  
站立时四个脚分担重量，每个舵机约 0.04–0.05 Nm，远低于 0.18 Nm 饱和。  
这是一个有效的“零结果”：变化被系统余量吸收。

## 5. 五条视频观察

1. **Stand seed0，0–3s**：机身直立，四脚接近地面；有轻微左右漂移，但没摔。
2. **Recovery seed0，0–3s**：机身侧躺/仰躺，腿朝上；没有翻身动作。
3. **Recovery seed0，3–12s**：仍保持躺姿，没有“短暂站起又倒”。
4. **Locomotion seed0，0–5s**：机身基本在原地，脚交替抬起/落下，没有持续前进。
5. **Locomotion seed1，5–20s**：朝向轻微漂移，脚有滑移，位置变化很小。

对应指标：

- Stand：success 1.0，fall 0
- Recovery：success 0，fall 0
- Locomotion：linear RMSE 0.145，yaw RMSE 1.17

## 6. 我学到的

- 参数实验不是“改完看视频”，而是**先假设 → 用数字验证 → 接受零结果**。
- 视频是低灵敏度工具；`validate` / `report.json` 才有小数级变化。
- `--no-randomization` 可以隔离变量；默认域随机化会掩盖单个参数的影响。
- 四个任务共用一个环境类，关键是 `Task` 和 `_advance()` 的分支。
- Recovery 的 `fall` 和 `success` 是两套逻辑，不能混。
- 当前 mass 变化没有超过舵机余量，所以站立不受影响。

## 7. 之前的困惑：PPO 是什么

之前在 `week1-growth-record` 里把 PPO 写在 Week 2，是记录错误。  
**PPO 是 Week 3 的任务**；Week 2 只做“读懂 + 改参数 + 看视频”。

Week 3 会做两件事：

1. **PPO smoke test（50k 步）**：只确认训练能启动、日志/checkpoint 能写；不要求学会。
2. **Stand PPO（200k 步）**：训练后和 cpg 对比 success / energy / 视频。

命令长这样：

```bash
uv run sesame-ml train-ppo \
  --env SesameStand-v0 \
  --steps 50000 \
  --num-envs 4 \
  --output runs/stand-smoke
```

先不用做；等 Week 3 再解释每个参数。

## 8. 仍未完成

- [ ] PPO smoke test（Week 3）
- [ ] Stand PPO 训练与对比（Week 3）
- [ ] 真机 / sim2real 部署（以后）

## 9. 下一步

Week 3 第一天只做三件事：

1. 搞清 `--steps / --num-envs / --output` 分别控制什么
2. 跑 50k smoke，确认 `runs/stand-smoke/` 有日志
3. 再决定是否跑 200k Stand PPO

不要直接上 2M 步 / 8 envs；CPU 用 4 envs。
