# 雨课堂页面契约（实测 2026-11-27）

> 全部选择器来自真实 DOM 探测，不是猜的。改选择器前先重跑本文件的 `readCatalog()` 验证。

## 1. URL 形态

```
https://www.yuketang.cn/ai-workspace/lms-graph/<classroom_id>/video/<video_id>?is_chapter=1&node_id=<node_id>
```

| 片段 | 含义 | 用途 |
|---|---|---|
| `classroom_id` | 班级/课程实例 id | 台账主键的一部分 |
| `video_id` | 当前视频 id | 判断是否切节成功 |
| `node_id` | 目录节点 id | 定位叶子 |

## 2. 目录结构

```
.nav-item                     一章/一节的分组
└─ .nav-item-node
   ├─ .nav-item-title         「第一章 改革开放的酝酿和起步」（is-expand = 已展开）
   └─ .nav-item-leaf-box
      └─ .leaf-item           叶子（is-active = 当前选中）
         ├─ .leaf-item-tag    类型：视频 / 作业 / 讨论 / 考试
         ├─ .leaf-item-title  标题（点击这里切节）
         └─ .leaf-item-status 完成状态
            └─ .status-pie    style="--p: 4"  → 本节完成度 4%
```

要点：

- `.leaf-item-tag` 是**唯一可靠的类型判据**；`.leaf-item-title` 里不含类型。
- 未开始/无进度的叶子 `.leaf-item-status` 只有 `<!---->`（Vue 空注释），没有 `.status-pie`。
- 已完成时 `.status-pie` 的 `--p` 接近或等于 100。
- 目录共 71 个 `.leaf-item`（本课程实测），其中视频约 50+。

## 3. 播放器结构

```
.xt_video_player
├─ video                                  ← 唯一 video 元素
├─ .xt_video_player_play_btn              播放/暂停按钮
├─ .xt_video_player_current_time_display  「00:04:11 / 00:08:02」
├─ .xt_video_player_speed                 倍速入口（文本「2.00X」）
├─ .xt_video_player_quality               清晰度（「标清」）
└─ .xt_video_player_fullscreen            全屏
```

`video` 属性实测：`duration 482.92`、`playbackRate 2`、`readyState 4`、
`src = https://ali-cdn.xuetangx.com/...mp4?auth_key=...`（带时效签名）。

## 4. 进度与完成度

| 指标 | 来源 | 含义 |
|---|---|---|
| 视频播放进度 | `video.currentTime / video.duration` | 本地播放位置 |
| 本节完成度 | `.status-pie` 的 `style --p` | 平台记录的本节百分比 |
| 课程完成度 | `.progress-num` 文本「完成度 0.06%」 | 整门课 |
| 播放器 tooltip | `.el-tooltip` 文本「完成度：64%」 | 常与 `--p` 一致，可交叉验证 |

**两者会不一致**：实测播放到 65.1% 时 tooltip 显示 64%，到 71.7% 时显示 64%（心跳滞后）。
判据用 `--p`，不要用 `currentTime/duration` 当完成度。

## 5. 探测函数（可直接跑）

### readCatalog()

```js
(() => {
  const leaves = [...document.querySelectorAll('.leaf-item')].map((el, i) => {
    const tag = (el.querySelector('.leaf-item-tag')?.innerText || '').trim();
    const title = (el.querySelector('.leaf-item-title')?.innerText || '').trim();
    const pie = el.querySelector('.status-pie');
    const p = pie ? parseInt(pie.style.getPropertyValue('--p') || '0', 10) : null;
    return { i, tag, title, pct: p, active: el.classList.contains('is-active') };
  });
  return { total: leaves.length, videos: leaves.filter(l => l.tag === '视频') };
})()
```

### startVideo()

```js
(() => {
  const v = document.querySelector('video');
  if (!v) return { ok: false, reason: 'no_video' };
  if (v.playbackRate !== 2) v.playbackRate = 2;
  if (v.paused) v.play().catch(() => {});
  return { ok: true, t: +v.currentTime.toFixed(1), dur: v.duration, paused: v.paused, rate: v.playbackRate };
})()
```

### probe()

```js
(() => {
  const v = document.querySelector('video');
  if (!v) return { ok: false, reason: 'no_video' };
  const pie = document.querySelector('.leaf-item.is-active .status-pie');
  const pct = pie ? parseInt(pie.style.getPropertyValue('--p') || '0', 10) : null;
  const quiz = [...document.querySelectorAll('[class*=dialog],[class*=modal],[class*=question],[class*=quiz]')]
    .filter(el => { const r = el.getBoundingClientRect(); return r.width > 200 && r.height > 100; })
    .map(el => (el.innerText || '').replace(/\s+/g, ' ').slice(0, 300));
  return {
    ok: true,
    t: +v.currentTime.toFixed(1),
    dur: v.duration,
    pct: pct,
    paused: v.paused,
    ended: v.ended,
    rate: v.playbackRate,
    quiz: quiz.length > 0,
    quizText: quiz,
    title: document.querySelector('.leaf-item.is-active .leaf-item-title')?.innerText?.trim() || ''
  };
})()
```

### clickNextVideo()

```js
(() => {
  const items = [...document.querySelectorAll('.leaf-item')];
  const cur = items.findIndex(el => el.classList.contains('is-active'));
  for (let i = cur + 1; i < items.length; i++) {
    const tag = (items[i].querySelector('.leaf-item-tag')?.innerText || '').trim();
    if (tag !== '视频') continue;
    const title = (items[i].querySelector('.leaf-item-title')?.innerText || '').trim();
    const before = document.querySelector('video')?.src || '';
    items[i].querySelector('.leaf-item-title').click();
    return { clicked: title, from: cur, to: i, srcChanged: (document.querySelector('video')?.src || '') !== before };
  }
  return { clicked: null, reason: 'no_more_videos' };
})()
```

## 6. 弹题（防挂机）

- 雨课堂会在播放途中弹出题目，**未作答会暂停计时**；这是平台设计，不是 bug。
- 选择器：`[class*=dialog]` / `[class*=modal]` / `[class*=question]` / `[class*=quiz]` 中
  尺寸 > 200×100 的可见元素。
- 实测本次播放 8 分钟视频全程**未触发**弹题（可能按课程/教师配置开关）。
- 一旦触发：**停手、把 `quizText` 原文交用户**，不要尝试作答（答案对错不由代理裁决）。

## 6a. 静音（必须锁，否则会被重置）

播放器每次重渲染都会把 `muted` 改回 `false`、`volume` 改回 0.8。
单纯 `video.muted = true` 只能撑几秒。**用属性描述符锁死**（实测稳定）：

```js
(() => {
  const v = document.querySelector('video');
  if (v.__muteLocked) return { already: true };
  const proto = HTMLMediaElement.prototype;
  const mD = Object.getOwnPropertyDescriptor(proto, 'muted');
  const vD = Object.getOwnPropertyDescriptor(proto, 'volume');
  Object.defineProperty(v, 'muted',  { configurable: true, get(){ return true; }, set(_){ mD.set.call(this, true); } });
  Object.defineProperty(v, 'volume', { configurable: true, get(){ return 0; },    set(_){ vD.set.call(this, 0); } });
  mD.set.call(v, true); vD.set.call(v, 0);
  v.__muteLocked = true;
  return { locked: true, muted: v.muted, volume: v.volume };
})()
```

注意：切节后 video 元素会重建，`__muteLocked` 标记随之丢失，**每节都要重新锁一次**。

## 6b. 窗口前台（否则播放会停）

实测：`document.hidden === true` 时 Chromium 会暂停 `<video>`，进度停止。
表现为 `paused=true` 但 `networkState=1`、`readyState=4`（不是网络问题，是页面不可见）。

处理：

1. `browser_follow_tab {activate:true}` 把窗口拉到前台；
2. 装一个每 2s 的保活循环：

```js
(() => {
  if (window.__ytLoop) clearInterval(window.__ytLoop);
  window.__ytLoop = setInterval(() => {
    const vv = document.querySelector('video');
    if (!vv) return;
    if (!vv.__muteLocked) { vv.muted = true; vv.volume = 0; }
    if (vv.paused && !vv.ended && !document.hidden) { try { vv.play(); } catch (e) {} }
  }, 2000);
  return { loop: true };
})()
```

## 6c. 倍速：本课程实测被平台压回 1.00X

- `video.playbackRate = 2` 会在几百毫秒内被平台重置回 1（连设 12 次仍被压回）。
- 倍速菜单 `xt-speedlist` 的 `display: none`，hover / click 都打不开。
- 仅极偶然（切节瞬间）能生效一次，随后又回到 1。
- **结论**：按 1X 排时间预算；不要为倍速反复重试，浪费时间。
- 若某门课允许倍速，正确入口是 `xt-speedlist li[data-speed="2"]`（不是 `xt_video_player_speed` 本身）。

## 7. 网络接口（**只读，不得调用**）

| 接口 | 作用 | 允许 |
|---|---|---|
| `video-log/heartbeat/` | 播放心跳上报 | ❌ 禁止 |
| `video-log/log/track/` | 行为埋点 | ❌ 禁止 |
| `video-log/get_video_watch_progress/` | 读进度 | ⚠️ 只读可观察，不建议主动调 |
| `mooc-api/v1/lms/learn/video/drag` | 拖拽上报 | ❌ 禁止 |
| `api/open/audiovideo/playurl` | 取播放地址 | ✅ 页面自动发起，无需干预 |
