# Week 2 代码地图

> 当前 `core.py` 是社区重建版，行号可能随更新变化；用 `grep -n` 复核。  
> 文件：`src/sesame_ml/envs/core.py`

| 内容 | 位置 |
|---|---|
| `Task` 枚举（STAND/RECOVERY/LOCOMOTION/NAVIGATION） | 第 72–98 行 |
| `SesameEnvConfig` | 第 100–171 行 |
| `SesameEnv` 主类 | 第 205 行 |
| `_advance()`：servo → physics → reward/success | 第 746 行 |
| fall 判定（Recovery 特殊） | 第 819 行 |
| stable / recovered（Recovery 0.5s） | 第 823–828 行 |
| success 判定 | 第 833–846 行 |
| reward 计算 | 第 847–870 行 |
| `_observation()` | 第 955–988 行 |
| 四个环境注册 | `src/sesame_ml/envs/__init__.py` 第 9–25 行 |

## 四个任务不是四个文件

```python
class Task(StrEnum):
    STAND = "stand"
    RECOVERY = "recovery"
    LOCOMOTION = "locomotion"
    NAVIGATION = "navigation"
```

所有任务共用 `SesameEnv`，在 `_advance()` 里根据 `self.task` 分支。

## 关键观察

- 43 维 observation 在 `_observation()` 里拼：
  - `0:3` up vector
  - `3:6` accel
  - `6:9` gyro
  - `9:17` servo target − stand
  - `17:25` joint velocity（非 privileged 为 0）
  - `25:33` previous action
  - `33:36` command
  - `36:40` contacts（非 privileged 为 0）
  - `40:43` goal-relative（非 privileged 为 0）
- reward 没有单独的 `def reward()`；在 `_advance()` 里内联计算。
- Recovery 的 `fall` 不使用高度/倾角（第 819 行），所以会 `fall=0` 但 `success=0`。
