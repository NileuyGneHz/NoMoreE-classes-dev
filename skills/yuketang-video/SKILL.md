---
name: yuketang-video
description: 消费雨课堂（yuketang.cn）学习空间课程目录与视频播放页 → 产出真实播放至 100% 的视频单元台账（章节/节点/时长/完成度），并按目录顺序推进下一节；绝不调用进度上报接口，弹题一律交人
domain: webclass
stage: 2
version: 0.1.0
---

# yuketang-video

## 1. 用途

消费 **雨课堂 `www.yuketang.cn` 学习空间（`/ai-workspace/lms-graph/...`）的课程目录 + 视频播放页** →
产出 **逐节真实播放完成的台账（`yuketang-results.jsonl`）、每节完成度与视频时长、下一节定位** →
在 stage **2** 被调用。

**什么时候用**：

- 一门雨课堂网课的视频单元要按目录顺序真实播完（可 2.0X 倍速），并记录每节完成度。
- 需要在「视频 / 作业 / 讨论 / 考试」混合的目录里**只挑视频**推进，跳过作业与讨论。
- 需要判断某节是否已达标（完成度 ≥ 95% 或平台显示已完成），避免重复刷。

**什么时候别用**：

- 页面不是 `yuketang.cn`（智慧树走 `webclass-zhs-answer`）。
- 要替人做作业、考试、讨论（本技能只处理视频，主观题一律交人）。
- 想伪造进度：本技能**只**通过真实播放产生进度，没有任何上报通路。

## 2. CRITICAL

> 每条都是「做了就会坏」。没有证据不许改这一节。

1. **绝不调用进度上报接口**。页面存在 `video-log/heartbeat/`、`video-log/log/track/`、
   `mooc-api/v1/lms/learn/video/drag` 等接口；本技能**只允许** `video.play()` / 改 `playbackRate`，
   不得 `fetch`/`XHR` 任何上报 URL，不得改 `video.currentTime` 跳跃。
   出现这类代码即为越界，按回滚处理。
2. **窗口必须保持前台**。实测 `document.hidden === true`（窗口最小化 / 切到别的应用）时，
   Chromium 会**暂停 `<video>`**，进度停止且平台不记时。
   每轮推进前先 `browser_follow_tab {activate:true}`；探测到 `hidden=true` 立即停手重新激活，
   不要在后台硬等——等多久都不涨。
3. **倍速会被平台重置回 1.0X**。每次切节、每次播放器重渲染后 `playbackRate` 都可能被改回 1。
   处理方式：用属性描述符把 `playbackRate` 固定为 2（仍在平台档位内），
   或每 2s 轮询重设。**不要**超过 2.0X。
4. **弹题一律交人**。雨课堂会在播放中途弹题，未答会暂停计时。检测到弹窗（见
   `references/page-contract.md` 的弹题选择器）立刻停止自动推进，把题目原文交用户。
   **没有超时**——这是保证不瞎点的唯一手段。
3. **只处理 `视频` 类型的叶子**。目录 `.leaf-item-tag` 取值有 `视频 / 作业 / 讨论 / 考试`；
   作业与讨论一律跳过并记入台账 `skipped`，不许点进去。
4. **推进前必须核对当前节**。点下一节前读 `.leaf-item.is-active` 的标题与 `node_id`，
   与台账里的 `current` 比对；不一致说明页面被手动切过，以页面为准重新定位。
5. **完成度只认页面值**。判据是播放器 tooltip 的「完成度：NN%」或刷新后叶子变「已完成」；
   **不要**用 `currentTime/duration`（平台按心跳计，实测播放 80% 时平台只记 76%）。
   **`.status-pie` 的 `--p` 不可靠**：它只在页面加载时渲染，播放中不刷新（实测全程停在 4）。
6. **倍速上限 2.0X**。页面档位实测 2.00X；不要尝试 4X 或改 `video.playbackRate` 超过平台档位。
7. **每节必须落台账**。字段见 §3，只追加不改写；重跑写新行。
8. **不点「定位到讲稿」以外的侧栏入口**，不点「详情」里的下载/分享，避免触发额外请求。

## 3. 工作流

1. **定位**：`browser_snapshot` 读标题与 URL，确认 host 是 `www.yuketang.cn` 且路径含 `/lms-graph/`。
   从 URL 记 `classroom_id`（`/lms-graph/<id>/`）与 `node_id`（query）。
2. **读目录**：一次 `browser_console_eval` 取全部叶子（见 `references/page-contract.md` 的 `readCatalog`），
   产出 `[{tag,title,nodeId?,done,active}]`；只保留 `tag === '视频'`。
3. **播当前节**：`video.play()` → 确认 `paused === false`；读 `playbackRate`，非 2 则设 2。
4. **轮询**：每 15–30s 读一次 `{currentTime, duration, ended, paused, 弹题}`。
   - 弹题出现 → 停，交人（CRITICAL 2）；
   - `paused` 且未 `ended` → 可能是弹题或播放器被拦，截图判定；
   - `ended === true` 或完成度 ≥ 95% → 记台账，进下一节。
5. **切下一节**：在目录里点下一个 `视频` 叶子的 `.leaf-item-title`，等 `video` 的 `src` 变化，
   再回到第 3 步。**不要**点「自动播放」之类的开关。
6. **收尾**：全部视频播完 → 汇总台账（总数/已完成/跳过），报告给用户。

## 4. 示例

```text
browser_console_eval  readCatalog()          # 取全部叶子，筛 tag === '视频'
browser_console_eval  startVideo()           # play() + rate=2，返回 {t,dur,paused}
browser_wait {ms: 25000}
browser_console_eval  probe()                # {t,dur,ended,paused,quiz:false,pct}
browser_console_eval  clickNextVideo()       # 点下一个视频叶子，返回新标题
```

`probe()` 返回 `quiz: true` 时**立即停手**，把弹窗文本交给用户。

## 5. 故障排除

| 症状 | 根因 | 处置 |
|---|---|---|
| `paused` 一直为 true，`play()` 无效果 | 页面在后台（`document.hidden=true`） | `browser_follow_tab {activate:true}` 把窗口拉到前台再 play |
| 倍速自动跳回 1.00X | 平台监听 `ratechange` 重置 | 用 `Object.defineProperty` 锁定 playbackRate=2，或每 2s 重设 |
| 进度涨但完成度不涨 | 平台按心跳计，末段还没上报 | 等 10–20s 再读；不要跳 `currentTime` |
| `ended` 后完成度仍 < 95% | 平台未记满 | 从末尾前 1min 重播一次，再读 |
| 切节后 `video.src` 没变 | 点击落在节点而非叶子 | 改点 `.leaf-item-title`，确认 `.leaf-item.is-active` 换人 |
| 目录里找不到某节 | 章节未展开 | 点 `.nav-item-title` 展开（`is-expand` 为 true 即已展开） |
| 出现弹题 | 平台防挂机 | 交人；答完后重新 `play()` |
| `--p` 播放中不刷新 | 只在页面加载时渲染 | 以 tooltip「完成度：NN%」为准；或播完刷新看「已完成」 |

## 6. 按需加载

| 文件 | 何时读 |
|---|---|
| `references/page-contract.md` | 要写/改选择器、确认目录与播放器结构、或新增探测函数时 |
| `references/policy.md` | 要判断某动作是否越界（进度上报、跳转、弹题、倍速）时 |

> 每个 `references/` 文件都必须在这里被点名，否则等于不存在。
