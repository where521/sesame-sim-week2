# mass A/B 对比

- 环境：`SesameStand-v0`
- 策略：`cpg`
- 评估：`--episodes 5 --no-randomization`
- 改前：base mass 0.280 kg（总 0.384 kg）
- 改后：base mass 0.380 kg（总 0.484 kg）

| 指标 | 改前 | 改后 | 变化 |
|---|---:|---:|---:|
| 总质量 | 0.384 kg | 0.484 kg | +0.100 kg |
| `validate` 稳定高度 | 0.046681 m | 0.046631 m | −0.00005 m（−0.05 mm） |
| `validate` 最大关节误差 | 0.000306 rad | 0.000396 rad | +0.00009 rad（+0.005°） |
| Stand 成功率 | 1.0 | 1.0 | 不变 |
| Stand 摔倒率 | 0.0 | 0.0 | 不变 |
| Stand 平均能耗 | 0.016015 J | 0.016380 J | +2.3% |
| Stand return | 7.499495 | 7.499506 | 约不变 |

## 结论

质量 +26%，站立仍成功；高度/关节误差的变化远低于视频分辨率。  
站立时四个脚分担重量，估算每个舵机约 0.04–0.05 Nm，低于 0.18 Nm 饱和，因此没有明显下沉。

这是一个有效的“零结果”：参数变化被系统余量吸收了。  
想看明显效果，需要更大质量、更弱舵机，或换成 Locomotion/Recovery 等动态任务。

## 文件

- `before/report.json`、`before/episodes.csv`
- `after/report.json`、`after/episodes.csv`
