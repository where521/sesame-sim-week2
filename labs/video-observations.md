# Week 2 任务卡：看 baseline 视频找失败

> 目标：练“观察”，不是“解释”。  
> 时间：20–30 分钟。  
> 产出：5 条具体现象，写进 `notes/week1.md` 第 4 节。

---

## 1. 视频在哪

```bash
cd /media/where/Data/github-project/sesame-sim/sesame-ml/artifacts/baseline-eval/videos
ls -lh
```

6 个视频：

- `stand-seed0-episode0.mp4`
- `stand-seed1-episode0.mp4`
- `recovery-seed0-episode0.mp4`
- `recovery-seed1-episode0.mp4`
- `locomotion-seed0-episode0.mp4`
- `locomotion-seed1-episode0.mp4`

打开：

```bash
xdg-open stand-seed0-episode0.mp4
xdg-open recovery-seed0-episode0.mp4
xdg-open locomotion-seed0-episode0.mp4
```

视频长度（50 Hz）：

- Stand：500 步 ≈ 10 秒
- Recovery：600 步 ≈ 12 秒
- Locomotion：1000 步 ≈ 20 秒

---

## 2. 观察 vs 解释：先别混

| 观察（可以写） | 解释（先别写） |
|---|---|
| 机身侧躺，四条腿朝上，持续到结尾 | 因为 cpg 不会恢复 |
| 脚在原地交替抬起，机身位置几乎不变 | 因为 cpg 不是速度跟踪策略 |
| 机身高度比站立时低，没有回到 0.047 m | 因为舵机扭矩不够 |
| 朝向慢慢偏转，位置只移动了一点 | 因为 yaw 控制没有闭环 |

**规则：观察栏只写“你眼睛看到的”，原因留到下一步。**

---

## 3. 怎么看：三遍法

**第一遍：看整体**

- 它有没有摔倒？
- 机身是在原地、前进，还是侧移？
- 朝向有没有明显转动？

**第二遍：看脚**

- 四只脚是否着地？
- 有没有脚一直悬空？
- 抬腿幅度够不够？
- 脚有没有打滑/拖地？

**第三遍：对指标**

- Stand：success / fall
- Recovery：是否稳定直立 0.5 秒
- Locomotion：linear RMSE / yaw RMSE

---

## 4. 记录表（填 5 行）

| # | 视频 | 时间段 | 只写看到的现象 | 对应指标 |
|---|---|---|---|---|
| 1 | stand-seed0 | 0–3s | 机身直立，四脚接近地面；有轻微左右漂移，但没摔 | success 1.0；fall 0 |
| 2 | recovery-seed0 | 0–3s | 机身侧躺/仰躺，腿朝上；没有翻身动作 | success 0；fall 0 |
| 3 | recovery-seed0 | 3–12s | 仍保持躺姿，没有出现“短暂站起又倒” | success 0 |
| 4 | locomotion-seed0 | 0–5s | 机身基本在原地，脚交替抬起/落下，没有持续前进 | linear RMSE 0.145 |
| 5 | locomotion-seed1 | 5–20s | 朝向轻微漂移，脚有滑移，位置变化很小 | yaw RMSE 1.17 |

> 上面是示例。你要自己看一遍，把“时间段/现象”改成你实际看到的；如果不一样，以你的视频为准。

---

## 5. 写进笔记

把 5 条贴到：

```text
/media/where/Data/github-project/sesame-sim/sesame-ml/notes/week1.md
```

第 4 节“视频观察”，每条至少包含：

- 哪个视频、哪个时间段
- 身体哪个部位
- 做了什么/没做什么
- 和哪个指标对得上

---

## 6. 看完再解释（可选，下一步再做）

可以先想，但不要写进“观察”栏：

1. 为什么 Recovery 的 `fall_rate=0`，`success=0`？
   - 提示：看 `core.py` 第 819 行，Recovery 不用“高度/倾角”判 fall；成功要求稳定直立 0.5 秒。
2. 为什么 Locomotion 的线速度 RMSE 是 0.145，但视频里“没怎么动”？
   - 提示：cpg 不是速度跟踪策略；它没有按 command 前进。
3. 为什么 Stand 能 100%，但视频里仍有轻微漂移？
   - 提示：success 只要求不摔到 episode 结束，不要求零漂移。

---

## 7. 完成标准

- [ ] 6 个视频至少各看一遍（可以只看 seed0 + seed1 各一次）
- [ ] 记录 5 条具体现象，含时间段
- [ ] 观察栏没有“因为……”
- [ ] 每条能对应一个指标
- [ ] 写进 `notes/week1.md` 第 4 节
- [ ] 页面上勾掉“看 baseline 视频找失败”

做完这个，Week 2 的“看视频找失败”就完成了。下一步才是解释原因。
