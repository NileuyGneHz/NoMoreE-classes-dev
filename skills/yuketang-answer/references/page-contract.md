# 雨课堂作业 / 讨论页契约（实测 2026-11-28）

> 全部选择器来自真实 DOM 探测。改选择器前先重跑本文件的探测函数验证。

## 1. URL 形态

### 作业 / 考试

```
https://www.yuketang.cn/ai-workspace/lms-graph/<classroom_id>/exercise/<exercise_id>?is_chapter=1&node_id=<node_id>
```

题目在 iframe 内：

```
https://www.yuketang.cn/v2/web/iframe-exercise/<classroom_id>/<exercise_id>?noLeftMenu=1&is_chapter=1&node_id=<node_id>
```

### 讨论

```
https://www.yuketang.cn/ai-workspace/lms-graph/<classroom_id>/forum/<forum_id>?is_chapter=1&node_id=<node_id>
```

讨论题**不在 iframe 里**，直接用 `document`。

## 2. iframe 访问

```js
const f = document.getElementById('iframeExerciseId');
const doc = f.contentDocument;
const win = f.contentWindow;
```

同源（都是 `yuketang.cn`），可直接访问。`browser_snapshot {frame: 0}` **不指向这个 iframe**，
不要用它。

## 3. 作业页结构

```
.container-problem                    题目主体（单节点复用，切题时内容替换）
├─ .item-type                         「1.单选题 (1分)」
├─ .problem-body
│  └─ .custom_ueditor_cn_body
│     └─ span.xuetangx-com-encrypted-font   ← 题干（加密）
└─ ul.list-unstyled
   └─ li
      └─ label.el-radio / label.el-checkbox
         ├─ input[type=radio|checkbox]   value = A / B / C / D 或 true / false
         └─ .el-radio__label
            └─ span.xuetangx-com-encrypted-font   ← 选项文本（加密）
```

题号导航：

```
.subject-item[data-order="1"]          题号按钮
.subject-item.active                   当前题
```

进度：`doc.body.innerText.match(/(\d+\/\d+)\s*题/)` → `0/4`。

提交按钮：

```
.student-action-button                 文本「提交」/「已提交」
```

弹窗（多题未答时）：

```
.el-dialog__wrapper
└─ .homework-problem-batch-submit-dialog
   ├─ 「仅提交本题」   .rain-btn.size-small.type-3
   └─ 「帮我提交」     .homework-problem-batch-submit-dialog__primary-action
```

**选「仅提交本题」**，否则会连带提交其他未答题目。

## 4. 提交后的判分区

提交成功后 `.container-problem` 内出现：

```
本题得分：1
正确答案：B
```

文本可能被加密字体影响（如「正确答案」显示成「正确略案」），用正则容错：

```js
const score = t.match(/本题得分：(\d+)/)?.[1]
           ?? t.match(/本个现分：(\d+)/)?.[1]
           ?? t.match(/本题兴分：(\d+)/)?.[1];
const correct = (t.match(/正确答案：\s*([^\n]+)/)?.[1]
              ?? t.match(/正确略案：\s*([^\n]+)/)?.[1]
              ?? t.match(/正确家案：\s*([^\n]+)/)?.[1]
              ?? '').trim();
```

## 5. 讨论区结构

```
.scroll-container                      讨论区容器
├─ 题目段落（第一个问句）
├─ 讨论区（N）                         帖子计数
├─ textarea.el-textarea__inner         placeholder「发表你的观点...」
├─ .prompt-send-btn                    发送按钮（内容为空时 disabled）
└─ 帖子列表
   ├─ 姓名
   ├─ 时间 YYYY-MM-DD HH:MM
   └─ 正文
```

发送成功判据（三者都要满足）：

1. `讨论区（N）` 的 N 增加 1
2. `textarea.value` 清空
3. 列表顶部出现自己的姓名 + 当前时间

## 6. 探测函数

### readQuestion()

```js
(() => {
  const f = document.getElementById('iframeExerciseId');
  const doc = f.contentDocument;
  const box = doc.querySelector('.container-problem');
  if (!box) return null;
  const dec = window.__DEC__ || (x => x);
  const stemEl = box.querySelector('.custom_ueditor_cn_body, .problem-body');
  const opts = [...box.querySelectorAll('.el-radio, .el-checkbox')]
    .filter(e => !e.hasAttribute('data-risk-target'))
    .map((e, i) => ({
      i,
      value: e.querySelector('input')?.value,
      checked: e.querySelector('input')?.checked,
      text: dec(e.innerText.replace(/\s+/g, ' ').trim())
    }));
  return {
    type: (dec(box.innerText).match(/(单选题|多选题|判断题)/) || [])[1],
    stem: dec(stemEl?.innerText?.trim() || ''),
    options: opts
  };
})()
```

### pick(values)

```js
(async () => {
  const f = document.getElementById('iframeExerciseId');
  const doc = f.contentDocument, win = f.contentWindow;
  const box = doc.querySelector('.container-problem');
  const sel = box.querySelectorAll('.el-checkbox').length ? '.el-checkbox' : '.el-radio';
  const state = () => [...box.querySelectorAll('input')].filter(x => x.checked).map(x => x.value).sort();

  const click = el => {
    const r = el.getBoundingClientRect();
    el.dispatchEvent(new win.MouseEvent('click', {
      bubbles: true, cancelable: true, view: win,
      clientX: r.x + 8, clientY: r.y + r.height / 2, button: 0, detail: 1
    }));
  };

  for (const v of values) {
    const el = [...box.querySelectorAll(sel)]
      .filter(e => !e.hasAttribute('data-risk-target'))
      .find(o => o.querySelector('input')?.value === v);
    if (el && !el.querySelector('input').checked) {
      click(el);
      await new Promise(r => setTimeout(r, 600));
    }
  }
  return { sel, state: state() };
})()
```

### submit()

```js
(async () => {
  const f = document.getElementById('iframeExerciseId');
  const doc = f.contentDocument, win = f.contentWindow;
  const sub = [...doc.querySelectorAll('.student-action-button')]
    .filter(e => /提交/.test(e.innerText) && e.getBoundingClientRect().width > 0)[0];
  if (!sub) return { err: 'no_submit_button' };

  const r = sub.getBoundingClientRect();
  // 提交按钮偶尔需要完整事件序列
  for (const ev of ['pointerdown', 'pointerup', 'mousedown', 'mouseup', 'click']) {
    const Ev = ev.startsWith('pointer') ? win.PointerEvent : win.MouseEvent;
    sub.dispatchEvent(new Ev(ev, {
      bubbles: true, cancelable: true, view: win,
      clientX: r.x + r.width / 2, clientY: r.y + r.height / 2, button: 0, detail: 1
    }));
  }
  await new Promise(res => setTimeout(res, 2200));

  const dec = window.__DEC__ || (x => x);
  const t = dec(doc.querySelector('.container-problem')?.innerText || '');
  return {
    score: t.match(/本题得分：(\d+)/)?.[1] ?? null,
    correct: (t.match(/正确答案：\s*([^\n]+)/)?.[1] || '').trim(),
    submitted: /已提/.test(t)
  };
})()
```

### nextQuestion()

```js
(async () => {
  const f = document.getElementById('iframeExerciseId');
  const doc = f.contentDocument, win = f.contentWindow;
  const dec = window.__DEC__ || (x => x);

  // 确认当前题已提交
  const before = dec(doc.querySelector('.container-problem')?.innerText || '');
  if (!/已提|已交/.test(before)) return { err: 'not_submitted' };

  const navs = [...doc.querySelectorAll('[data-order]')];
  const cur = navs.findIndex(e => e.className.includes('active'));
  if (cur + 1 >= navs.length) return { done: true };

  navs[cur + 1].dispatchEvent(new win.MouseEvent('click', {
    bubbles: true, cancelable: true, view: win, detail: 1
  }));

  // 轮询等题干变化
  let text = '';
  for (let i = 0; i < 12; i++) {
    await new Promise(r => setTimeout(r, 400));
    text = dec(doc.querySelector('.container-problem')?.innerText || '');
    if (!/已提|已交/.test(text)) break;
  }
  return { from: cur + 1, to: cur + 2, text: text.slice(0, 100) };
})()
```

### fillPost(text) / sendPost()

```js
(async () => {
  const ta = document.querySelector('textarea');
  ta.focus();
  ta.value = text;
  ta.dispatchEvent(new Event('input', { bubbles: true }));
  ta.dispatchEvent(new Event('change', { bubbles: true }));
  await new Promise(r => setTimeout(r, 600));
  return { len: text.length, disabled: document.querySelector('.prompt-send-btn')?.className.includes('disabled') };
})()
```

```js
(async () => {
  const win = window;
  const btn = document.querySelector('.prompt-send-btn');
  const r = btn.getBoundingClientRect();
  for (const ev of ['pointerdown', 'pointerup', 'mousedown', 'mouseup', 'click']) {
    const Ev = ev.startsWith('pointer') ? win.PointerEvent : win.MouseEvent;
    btn.dispatchEvent(new Ev(ev, {
      bubbles: true, cancelable: true, view: win,
      clientX: r.x + r.width / 2, clientY: r.y + r.height / 2, button: 0, detail: 1
    }));
  }
  await new Promise(r => setTimeout(r, 3000));
  const sc = document.querySelector('.scroll-container');
  const t = sc?.innerText || '';
  return {
    count: t.match(/讨论区（(\d+)）/)?.[1],
    taLen: document.querySelector('textarea')?.value?.length,
    hasMe: /郑越麟|你的姓名/.test(t.slice(0, 600)),
    blocked: /敏感信息/.test(t)
  };
})()
```

## 7. 目录侧（外层页面）

作业状态在 `.leaf-item`：

```
.leaf-item
├─ .leaf-item-tag       视频 / 作业 / 讨论 / 考试
├─ .leaf-item-title     标题（点击进入）
└─ .leaf-item-status
   └─ .status-pie       style="--p: N"
   └─ .icon-suoding     锁图标（未发布）
```

**作业项没有 `.status-pie`**（只有视频有）。作业是否完成要看进入后的「已提交」。

锁定的单元：

```js
// hover 锁图标读 tooltip
const icon = exam.querySelector('.icon-suoding');
icon.dispatchEvent(new MouseEvent('mouseenter', { bubbles: true }));
// 读 .el-tooltip__popper 的文本
// → 「该单元未发布，发布时间:2026-12-01/09:00」
```

课程完成度：`.progress-num` → `完成度 92.96%`。
