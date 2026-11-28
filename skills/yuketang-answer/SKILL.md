---
name: yuketang-answer
description: 消费雨课堂（yuketang.cn）作业页 / 考试页 / 讨论区 → 解密混淆字体、逐题作答提交、发表讨论帖，产出逐份得分台账；只做确定性点击，答案由调用方裁决，不点「重新作答」
domain: webclass
stage: 2
version: 0.1.0
---

# yuketang-answer

## 1. 用途

消费 **雨课堂学习空间（`/ai-workspace/lms-graph/...`）里的作业页、考试页、讨论区** →
产出 **逐份作业的得分台账（`exercise-results.jsonl`）、每题正确答案与我的答案、讨论帖发表确认** →
在 stage **2** 被调用。

**什么时候用**：

- 一门雨课堂课程的作业（章节测试 / 单题作业）、讨论题要逐份做完并提交。
- 题目文字是乱码（`xuetangx-com-encrypted-font`），需要先解密才能判断答案。
- 需要提交后核对「本题得分 / 正确答案」，判断哪些答错了。

**什么时候别用**：

- 页面是视频播放页 → 走 `yuketang-video`。
- 页面不是 `yuketang.cn`（智慧树走 `webclass-zhs-answer`）。
- 想伪造提交或跳过解密直接猜答案 —— 本技能要求先解密再作答。

## 2. CRITICAL

> 每条都是「做了就会坏」。没有证据不许改这一节。

1. **题目文字必须先解密**。作业/考试页的题干与选项都包在
   `<span class="xuetangx-com-encrypted-font">` 里，DOM 存的是**错码**，靠 `@font-face`
   渲染成正确字形。直接 `innerText` 读到的是乱码，**据此作答必然错**。
   解密方法见 `references/font-decode.md`。
2. **每道题的字体实例不同**。切题后 `@font-face` 的 `src` URL 会变
   （实测 `exam_font_90fd3dcc...` → `239fdcc4...` → `72452e4a...`），
   **必须按题重建映射**，不能复用上一题的 `map`。
3. **多选题只能派发一次 `click`**。实测派发
   `pointerdown + pointerup + mousedown + mouseup + click` 五个事件会让 Vue 多选组件
   重复触发，勾了 ABCD 只记录 ABC（提交判 0 分）。**只发 `click` 一个事件**：

   ```js
   el.dispatchEvent(new MouseEvent('click', { bubbles: true, cancelable: true, view: win, button: 0, detail: 1 }))
   ```

   单选 / 判断题两种方式都可用，但统一用单次 click 最稳。
4. **未提交就切题会丢状态**。题目是**单节点复用渲染**（DOM 里只有一个 `.container-problem`），
   切题会覆盖未提交的勾选。**必须**：勾选 → 验证 `checked` → 提交 → 等「提交成功」→ 再切下一题。
5. **提交后不可改**。提交后选项锁定、按钮变「已提交」，没有「重新作答」入口。
   答错就是答错，**不要**尝试刷新绕过（会浪费提交机会）。
6. **提交后必须读「正确答案」**。页面会显示「本题得分：N」和「正确答案：X」，
   这是唯一可靠的对错判据。据此更新台账。
7. **讨论题有敏感词过滤**。平台会拒绝含敏感词的提交并提示
   「输入内容中包含敏感信息：「xxx」，请修改后再提交」。被拦的词见
   `references/sensitive-words.md`，**改写而不是硬闯**。
8. **讨论题提交成功判据**：讨论区计数 `+1`、textarea 清空、列表顶部出现自己的名字。
   三者任一不满足就是没发出去，不要当成成功。
9. **只点技能内的入口**。不点「重新作答」「错题反馈」「帮我提交」（会连带提交其他未答题目）。
   提交弹窗出现「N 道未作答习题未提交，需要一起提交吗？」时，选 **「仅提交本题」**。
10. **题目/选项读取用 `innerText` 会被字体欺骗**，但 `textContent` 读到的是错码 ——
    两者都不能直接用。唯一可靠路径是 Canvas 渲染 + 字形比对。

## 3. 工作流

### 3.1 作业 / 考试（客观题）

1. **门禁**：`site_gate({url})`，`decision=allow` 才继续。
2. **定位**：`browser_snapshot` 确认 URL 含 `/exercise/`，记下 `node_id`。
   题目在 `iframe#iframeExerciseId` 内，用 `contentDocument` 访问。
3. **等字体**：切题后 `@font-face` 需时间加载。轮询 `doc.fonts` 直到
   `exam-data-decrypt-font` 状态为 `loaded`，再等 1–1.5s。
4. **建映射**：按 `references/font-decode.md` 的 `buildMap()` 解密当前题的全部字符。
5. **读题**：提取题干 + 选项（`.container-problem` 内的 `.el-radio` / `.el-checkbox`，
   过滤掉带 `data-risk-target="decoy"` 的陷阱元素）。
6. **判断答案**：调用方给出；无把握时先记录题目，问用户。
7. **勾选**：单次 `click`，逐项验证 `input.checked`。
8. **提交**：点 `.student-action-button`（文本「提交」）。若有弹窗，选「仅提交本题」。
9. **核对**：读「本题得分」与「正确答案」，写台账。
10. **切题**：确认已提交后，点 `.subject-item[data-order]` 或「下一题」。
11. **收尾**：刷新页面，读 `.progress-num` 确认课程完成度变化。

### 3.2 讨论题

1. **定位**：URL 含 `/forum/`，题目在 `.scroll-container` 顶部。
2. **读题**：题目文本在 `讨论区（N）` 之前的段落。
3. **写作**：调用方给出内容；本技能只负责填入与发送。
4. **填入**：`textarea.value = text` + 派发 `input` / `change` 事件。
5. **发送**：点 `.prompt-send-btn`（未填内容时是 `disabled`）。
6. **验证**：计数 `+1` + textarea 清空 + 列表出现自己名字。
7. **被拦**：读 `.scroll-container` 的提示文本，按 `references/sensitive-words.md` 改写后重发。

## 4. 示例

```text
site_gate({url})                                    # 放行
browser_console_eval  buildMap()                    # 解密当前题
browser_console_eval  readQuestion()                # {type, stem, options}
browser_console_eval  pick(['B'])                   # 单次 click 勾选
browser_console_eval  submit()                      # 提交 + 读判分
browser_console_eval  nextQuestion()                # 切题（仅提交后）
```

讨论题：

```text
browser_console_eval  fillPost(text)                # 填入
browser_console_eval  sendPost()                    # 发送 + 验证计数
```

## 5. 故障排除

| 症状 | 根因 | 处置 |
|---|---|---|
| 题目读出来是乱码 | 未解密 | 按 `references/font-decode.md` 建映射；检查字体是否 `loaded` |
| `sig()` 返回 null | canvas 上下文失效 | 重建 canvas（`doc.createElement('canvas')`） |
| 解密结果全是低置信 | 参考字体未加载 | 确认 `doc.fonts.check('40px YKD_REF','中')` 为 true |
| 勾了 ABCD 只记录 ABC | 派发了多个事件 | 改为只派发单次 `click` |
| 提交后显示「已提交」但没得分 | 提交前没等渲染 | 切题后轮询题干变化，确认是新题再操作 |
| 切题后勾选状态错乱 | 未提交就切题 | 严格按「勾选→提交→切题」顺序 |
| 讨论题提示敏感词 | 命中过滤词表 | 改写措辞，见 `references/sensitive-words.md` |
| 提交按钮点击无效 | 需要完整事件序列 | 试 5 个事件序列（仅提交按钮可这样） |
| 期末考试点不动 | 平台未发布 | 悬停锁图标读 tooltip「该单元未发布，发布时间：...」 |

## 6. 按需加载

| 文件 | 何时读 |
|---|---|
| `references/font-decode.md` | 要写/改解密代码、确认参考字体与参考池、排查低置信时 |
| `references/page-contract.md` | 要写/改选择器、确认作业页/讨论区结构、或新增探测函数时 |
| `references/sensitive-words.md` | 讨论题被拦、或要预检内容时 |
| `references/policy.md` | 要判断某动作是否越界（重新作答、连带提交、伪造）时 |

> 每个 `references/` 文件都必须在这里被点名，否则等于不存在。
