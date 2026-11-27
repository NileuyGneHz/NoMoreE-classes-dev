# 行为策略（红线与判据）

> 本文件回答一个问题：**这一步到底能不能做**。不确定时按「不能」处理。

## 1. 允许清单

| 动作 | 条件 |
|---|---|
| `video.play()` | 当前节是 `视频` 类型且未完成 |
| 设 `video.playbackRate = 2` | 平台档位上限就是 2.00X |
| `video.muted = true` | 仅在 `play()` 被自动播放策略拒绝时 |
| 点 `.leaf-item-title` 切下一节 | 目标是 `视频` 类型 |
| 点 `.nav-item-title` 展开章节 | `is-expand` 为 false 时 |
| 读 DOM / 读 `performance.getEntriesByType` | 只读，用于判定 |

## 2. 禁止清单（做了就回滚）

| 动作 | 原因 |
|---|---|
| `fetch`/`XHR` 任何 `video-log/*` | 伪造进度，等同作弊 |
| 调 `mooc-api/.../video/drag` | 伪造拖拽进度 |
| 改 `video.currentTime` 跳跃 | 页面会记录 seek，且跳过内容 |
| 设 `playbackRate > 2` | 超出平台档位，可能被判异常 |
| 替人答弹题 / 作业 / 讨论 / 考试 | 主观内容，答案对错不由代理裁决 |
| 点「自动播放」「继续学习」等批量入口 | 会跨节推进，绕过逐节核对 |
| 点下载 / 分享 / 详情里的外部链接 | 触发额外请求与隐私暴露 |

## 3. 完成判据

按优先级：

1. `.leaf-item.is-active .status-pie` 的 `--p >= 95` → 达标；
2. `video.ended === true` 且 tooltip「完成度」≥ 95% → 达标；
3. 两者都不到 → 未达标，**不许**记成完成。

**不要**用 `currentTime/duration >= 0.95` 判达标：实测 71.7% 播放进度时平台只记 64%。

## 4. 停滞处理

| 现象 | 判定 | 处置 |
|---|---|---|
| `paused=true` 且 `quiz=true` | 弹题 | 交人，等答完 |
| `paused=true` 且 `quiz=false` | 播放器被拦或已停 | 先 `muted` 再 `play()`；仍失败交人 |
| `t` 30s 不涨且 `paused=false` | 缓冲/网络 | 等 30s 再判，连续 3 次不动 → 交人 |
| `pct` 不涨但 `t` 在涨 | 心跳滞后 | 等到 `ended` 后再读一次 |
| `ended` 但 `pct < 95` | 平台未记满 | 从末尾前 60s 重播一次，再读 |

## 5. 重试上限

- 单节 `play()` 重试：**2 次**，超过就交人。
- 单节「重播补进度」：**1 次**。
- 单节总停留：**视频时长 × 1.5 + 5 分钟**，超过就跳过并记 `stalled`。
- 连续 3 节失败 → 整体停止，报告用户。

## 6. 台账格式

`yuketang-results.jsonl`，一行一节，只追加：

```json
{"at":"2026-11-27T12:00:00.000Z","classroom":"33188341","videoId":"89970205","title":"0.1 绪论","tag":"视频","dur":482.92,"pct":100,"status":"done","note":""}
```

`status` 取值：`done` / `partial` / `stalled` / `skipped`（作业/讨论）/ `human`（弹题交人）。

## 7. 与门禁的关系

本技能只在 `site_gate({url})` 返回 `allow` 且 `site=yuketang` 时执行。
`yuketang` 需先在 `gate/sites.json` 登记；未登记时门禁返回 `ask_user`，本技能不得运行。
