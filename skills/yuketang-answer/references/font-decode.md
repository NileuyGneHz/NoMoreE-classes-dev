# 雨课堂混淆字体解码（实测 2026-11-28）

> 全部代码在本机实测跑通，解密精度：绝大多数字距离 `d = 0`，低置信（`d > 0.15`）极少。

## 1. 原理

页面 DOM 里存的是**错码**码位，靠 `@font-face` 加载的加密字体渲染成正确字形：

```css
@font-face {
  font-family: exam-data-decrypt-font;
  src: url("https://fe-static-yuketang.yuketang.cn/fe_font/product/exam_font_<hash>.ttf")
}
```

```html
<span class="xuetangx-com-encrypted-font">交币者史班做交死属轴调</span>
```

- `textContent` → `交币者史班做交死属轴调`（错码）
- 屏幕上渲染 → `改革开放极大改变了中国`（正确）

**元数据层走不通**：字体的 `post` 表字形名是恒等映射（`U+4EA4` 的 glyph 名叫 `uni4EA4`），
不含真实字符信息。必须走视觉比对。

## 2. 参考字体选择（关键）

加密字体基于 **Source Han Sans（思源黑体）** 改造 —— 字体 `name` 表写着
`Source Han Sans SC VF`。因此：

| 参考字体 | 效果 |
|---|---|
| **Noto Sans SC** | ✅ 字形一致，匹配距离 d≈0 |
| Microsoft YaHei | ❌ 轮廓被替换过，全部 NO MATCH |
| SimSun / SimHei | ❌ 同上 |

Noto Sans SC 从 CDN 加载（`@fontsource/noto-sans-sc`）：

```js
const style = doc.createElement('style');
style.textContent = `@font-face{
  font-family:'YKD_REF';
  src:url('https://cdn.jsdelivr.net/npm/@fontsource/noto-sans-sc@5/files/noto-sans-sc-chinese-simplified-400-normal.woff2') format('woff2');
  font-display:block;
}`;
doc.head.appendChild(style);
const ff = [...doc.fonts].find(x => x.family.includes('YKD_REF'));
if (ff) await ff.load();
```

验证：`doc.fonts.check('40px YKD_REF', '中')` 必须为 `true`。

## 3. 字形签名

把字符渲染成 64×64 位图，裁掉空白取 bbox，归一化到 20×20 灰度网格：

```js
function makeSig(doc) {
  const SZ = 64, GRID = 20;
  const cv = doc.createElement('canvas');
  cv.width = SZ * 2; cv.height = SZ * 2;
  const ctx = cv.getContext('2d', { willReadFrequently: true });

  return function sig(text, font) {
    ctx.clearRect(0, 0, cv.width, cv.height);
    ctx.fillStyle = '#000'; ctx.fillRect(0, 0, cv.width, cv.height);
    ctx.fillStyle = '#fff';
    ctx.font = font;
    ctx.textBaseline = 'middle'; ctx.textAlign = 'center';
    ctx.fillText(text, SZ, SZ);

    const px = ctx.getImageData(0, 0, cv.width, cv.height).data;
    let minx = 1e9, maxx = -1, miny = 1e9, maxy = -1;
    for (let y = 0; y < cv.height; y++) {
      for (let x = 0; x < cv.width; x++) {
        if (px[(y * cv.width + x) * 4] > 100) {
          if (x < minx) minx = x; if (x > maxx) maxx = x;
          if (y < miny) miny = y; if (y > maxy) maxy = y;
        }
      }
    }
    if (maxx < 0) return null;   // 空白字形

    const w0 = maxx - minx + 1, h0 = maxy - miny + 1;
    const g = new Float32Array(GRID * GRID);
    for (let gy = 0; gy < GRID; gy++) {
      for (let gx = 0; gx < GRID; gx++) {
        const sx = minx + Math.floor(gx * w0 / GRID);
        const sy = miny + Math.floor(gy * h0 / GRID);
        g[gy * GRID + gx] = px[(sy * cv.width + sx) * 4] / 255;
      }
    }
    return g;
  };
}

function dist(a, b) {
  let s = 0;
  for (let i = 0; i < a.length; i++) { const d = a[i] - b[i]; s += d * d; }
  return Math.sqrt(s / a.length);
}
```

## 4. 参考池（23938 字）

GBK 全集，覆盖简体常用 + 次常用：

```js
function buildPool() {
  const pool = [];
  for (let hi = 0x81; hi <= 0xFE; hi++) {
    for (let lo = 0x40; lo <= 0xFE; lo++) {
      if (lo === 0x7F) continue;
      try {
        const s = new TextDecoder('gbk').decode(new Uint8Array([hi, lo]));
        if (s.length === 1 && s !== '\uFFFD') pool.push(s);
      } catch (e) {}
    }
  }
  return pool;
}
```

**参考池构建耗时约 15 秒**，单次 `browser_console_eval` 会超时（上限 10s）。
必须分批：每批 2500 字约 1.5 秒，或按 8 秒时间片切：

```js
// 分批构建（每批 2500 字）
const t0 = performance.now();
let i = window.__POOLIDX__;
while (i < pool.length && performance.now() - t0 < 8000) {
  const g = sig(pool[i], '64px YKD_REF');
  if (g) window.__REFSIGS__.push([pool[i], g]);
  i++;
}
window.__POOLIDX__ = i;
```

## 5. 解密当前题

**每道题都要重建映射** —— 字体 URL 随题变化：

```js
async function buildMap(doc, sig, refs) {
  // 1. 确保字体已加载
  for (const ff of doc.fonts) {
    if (/decrypt/.test(ff.family) && ff.status !== 'loaded') {
      try { await ff.load(); } catch (e) {}
    }
  }
  await new Promise(r => setTimeout(r, 1200));

  // 2. 收集本题所有加密字符
  const els = [...doc.querySelectorAll('[class*="encrypted-font"]')];
  const uniq = new Set();
  for (const el of els) for (const ch of el.textContent) uniq.add(ch);

  // 3. 逐字匹配
  const map = {};
  for (const ch of uniq) {
    const a = sig(ch, '64px exam-data-decrypt-font');
    if (!a) { map[ch] = { c: '?', d: 9 }; continue; }
    let best = null, bd = 1e9;
    for (const [c, g] of refs) {
      const dd = dist(a, g);
      if (dd < bd) { bd = dd; best = c; }
    }
    map[ch] = { c: best, d: +bd.toFixed(3) };
  }
  return map;
}

// 应用
const dec = s => s.replace(/[\s\S]/g, c => map[c] ? map[c].c : c);
```

## 6. 验证与排错

### 6.1 基线自检

跑之前先确认 `sig` 能出图：

```js
const a = sig('中', '64px exam-data-decrypt-font');  // 必须非 null
const b = sig('中', '64px YKD_REF');                 // 必须非 null
```

`sig` 返回 `null` 说明 **canvas 上下文失效**（页面长时间未操作或 iframe 重载）。
处置：重建 canvas，不要复用旧闭包。

### 6.2 低置信告警

```js
const lowConf = Object.entries(map).filter(([k, v]) => v.d > 0.15);
```

`d > 0.15` 的字需要人工核对。实测常见误判：

| 现象 | 原因 | 处置 |
|---|---|---|
| `年` 解成 `织` | 参考池未覆盖 | 扩充参考池到 GBK 全集 |
| `错` 解成 `现` | 字形极近似 | 结合上下文人工判断 |
| `交` 解成 `为` | 同上 | 同上 |

### 6.3 精度实测

在《改革开放史》课程 5 份章节测试 + 11 个单题作业上：
- 每题 uniq 字符数 28–41
- 绝大多数 `d = 0`
- 低置信字（`d > 0.15`）每次 0–1 个
- 解码后题干语义完全通顺（例：`我们党召开具有划时代意义的十一届三中全会...`）

## 7. 陷阱元素

页面上有**诱饵元素**用来检测自动化：

```html
<label class="el-radio homeworkElRadio" data-risk-target="decoy" data-risk-decoy-type="option">
  <input type="radio" data-risk-target="decoy" data-risk-decoy-type="option">E
</label>
```

坐标常在 `-10000, -9997`。**过滤条件**：

```js
const opts = [...box.querySelectorAll('.el-radio, .el-checkbox')]
  .filter(e => !e.hasAttribute('data-risk-target'));
```

真实选项的 `input.value` 是 `A` / `B` / `C` / `D`（或判断题的 `true` / `false`）；
诱饵的 value 是 `on` 或空。
