# 030 · AI 流式文字的 5 种出现效果
**Five ways to reveal streamed AI text**

> 分类：交互 Interaction · 原帖：[2026-12-13](https://x.com/Kubai087/status/2132276886772269225) · Prompt：[作者回复](https://x.com/Kubai087/status/2132282410532548915) · 演示：[作者站点](https://vibedesign.tips/zh/030-streaming-text/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖讲节奏和入场粒度，并给了一条「不会调就做成滑块」的办法。站点把缓冲、五种效果的样子和落地细节写具体了。Prompt 里的默认值、诊断步骤、调参面板、减弱动效和读屏会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-14 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-13。Prompt 回复为 2026-12-14 01:11:57 UTC。介绍帖附约 44 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[AI 流式文字的 5 种出现效果](https://vibedesign.tips/zh/030-streaming-text/)」，英文页题为 [Five ways to reveal streamed AI text](https://vibedesign.tips/030-streaming-text/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。站点正文还指向系列 017、028；本分支基于 main，这两条尚未合入。整理本文时，所依据的回复摘录不完整，完整 Prompt 以作者站点为准。

## 原理

大模型的回答是一块一块回来的。块的大小不均匀，中间还会停。每收到一块就立刻画上去，文字会忽快忽停，新出现的内容也像突然弹出来。介绍帖认为，流式文字要同时调视觉和节奏。

作者站点把这件事拆开：先把已经到达的字放进缓冲区，再按比较稳的速度往外放；每次放多少（一个字母、一个词，还是一句）要看内容和模型快慢；放出来的瞬间再用一种入场效果，而不是硬切。

介绍帖同时给了一条通用做法：不知道怎么把一个效果调好时，让 Agent 把参数做成 GUI。手可以拧，至少也能看清该从哪些维度去描述。站点上这五种效果的参数就是滑块。官方 Prompt 把这件事写成一块只在开发环境出现的调参面板，试完再把选定的值写进代码，并把面板拿掉。

这是改产品里已经在流式输出的文字，不是另做一页演示。官方 Prompt 要求先改共享的文字和 Markdown 渲染，让所有流式出口一起受益，再改各自画字的页面；沿用现有组件、颜色和约定；没问过就不要加依赖或动画库；已经落定的文字，文案、布局和样式保持原样。下面的数是演示里的默认，不是硬性指标。

站点把等待态的画法指向系列 017，把「入场不要把已经读到的行顶走」指向系列 028。本分支基于 main，这两条尚未合入，作者站点有同一条。等待图形的尺寸写在本条的官方 Prompt 里，下文只记 Prompt 写了的，不把 017 的正文搬过来。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt。动手之前，找出每一处正在流式显示文字的地方，以及字是怎么到的：SSE、WebSocket、fetch 流，或某个 SDK 的 hook；块追加在哪；视图多久重画一次；Markdown 和代码怎么画；等待时屏幕上有什么。再找出框架、文字和 Markdown 组件、正文字色、暗色模式，以及减弱动效怎么处理。

每一处一行：在哪、字现在怎么到达和绘制、哪里在顿或在跳、建议的效果和粒度。粒度按那里实际在写的内容来配（见下一节）。问清楚改哪几行、用哪种效果和粒度、要不要调参面板，只改点头的那些。

### 节奏：先缓冲，再按稳定速度放

介绍帖要求把节奏调稳。作者站点写明做法：接口的块往往不均匀，有时几个字，有时一整段，中间还会停。先进入缓冲区，再逐帧放出来，文字才不会骤停骤跳。

两边一致的数：

| 行为 | 数值 | 来源 |
|---|---|---|
| 可见文字落后于已到达内容 | 约 **0.4s** | 站点与官方 Prompt |
| 生成结束后，剩余内容放完 | 约 **0.3s** | 站点与官方 Prompt |
| 大块涌入 | 只平缓加快，不要一次倒空 | 站点；Prompt 用下面的公式实现 |

官方 Prompt 的速率（只属于 Prompt，站点没有这条公式）：

- 默认速度 **110** 个字符 / 秒。
- 每一动画帧从缓冲区往外挪。目标速率 `target = max(0.4 × speed, backlog / 0.4s)`，再 `rate += (target - rate) × min(1, dt × 5)`。积压变大时目标升高，所以大块进来会慢慢加速。
- 只放完整的入场单位，不要放半个词或半句。
- 一帧最多画一次，不要每来一块就画一次。
- 流结束后约 0.3 秒内把剩下的放完。Prompt 没有另给一条「结束阶段」公式。

### 粒度：按内容和速度选

入场粒度是每次出现一个字母、一个词，还是一个短句。介绍帖、站点和 Prompt 的分工如下，不要揉成一套新规则。

介绍帖的三条：

1. **日常对话用逐词。** 读者通常跟着读，边出现边读最快。
2. **长文、总结和简短回复用逐句。** 一句到齐再出现，避免半截句子造成误解，也更正式。
3. **用粒度平衡模型快慢。** 输出快，粒度放大，免得画面闪；输出慢，改逐字母，用连续变化维持进度感。

作者站点把第 2 条补上了搭配：标题、简短回复或推荐问题用逐句时，可以配 Rise。代码、数据和 Agent 步骤用逐字母，配 Decode 或 Pixel trail，用来强调「正在生成」。这类内容不要用逐句：`3.14`、`1,000`、网址和代码里都有逗号或句号，按标点切开会从中间断开。

官方 Prompt 的对应关系（比介绍帖多了翻译、工具输出，以及拿不准时的默认）：

| 内容 | 粒度 | 效果 |
|---|---|---|
| 代码、数据、Agent 步骤、工具输出 | 逐字母 | Decode 或 Pixel trail。不要逐句 |
| 日常对话 | 逐词，接近说话的节奏 | Blur in |
| 长文、总结、翻译 | 逐句，到齐再整段出现 | Blur in 或 Soft edge |
| 标题、简短回复、推荐问题 | 逐句 | Rise |
| 拿不准 | 逐字母 | Blur in |

「翻译」「工具输出」和「拿不准就 Blur in、逐字母」只出现在 Prompt 里。介绍帖把简短回复和长文、总结放在同一条「逐句」里，没有点名 Rise；Rise 的搭配来自站点和 Prompt。

单位怎么切，来自官方 Prompt：

- **字母：** 一个字符。
- **词：** 取到下一个空格。中文页写：中文没有词间空格，逐词仍按单字出现，后置标点跟前一个字一起出现。英文页和 Prompt 把同一规则扩到日文和韩文。哪些字符算「后置标点」，来源没有逐个列出。
- **句：** 累积到下一个 `, . ; : ! ?`（以及它们的中日韩形式）并包含这个标点；整句都到了才一次出现。中日韩形式来源点了名，没有逐字给出。

Soft edge、Decode、Pixel trail 内部按字母画。粒度只决定这一下放进多少字。这是站点和 Prompt 共有的说法。

### 五种效果长什么样

名字和「用在哪」来自作者站点。介绍帖只说有五种、并且参数做成了滑块，没有逐个命名。

| 效果 | 看起来 | 更适合 |
|---|---|---|
| Soft edge | 文字前沿有一段渐变，从珊瑚色经过紫色到蓝色，再回到正文颜色 | 较长的回答 |
| Decode | 最前面几个字符先闪过浅色的占位字符，再定成真正的字 | 代码、数据、Agent 步骤 |
| Pixel trail | 前沿字符先以浅灰像素出现，变清晰时向后上方散出几颗小像素 | 需要把「正在生成」露出来的地方 |
| Blur in | 从模糊淡到清晰；模糊比淡入更早结束，不会一直发糊 | 大多数回答的默认 |
| Rise | 每个短句上移 **2px** 落位，同时淡入 | 简短回复、标题、推荐问题 |

Blur in 是站点说的「大多数回答的默认选择」。它和 Prompt 里「这个效果默认按字母画」不是同一句话：对话仍然是逐词加 Blur in；调参面板里 Blur in 的默认单位才是 Letter。

### 绘制，以及 Prompt 里的默认参数

这些全部来自官方 Prompt。长度按 16px 文字给出，括号里是 em，实现时用 em。缓动是 `cubic-bezier(0, 0, 0.2, 1)`（CSS 的 ease-out）。

每个单位第一次画出来时记下出生时间，键是它（或它所在短语）在回答里的起始位置。样式只看年龄；落定之后就是普通文字。重渲染不能把已经出现过的内容再播一遍。

任何效果都不能在落定之后改字号或折行。字母还在被样式化时，那个词保持 `nowrap`，避免动画过程中换行。Soft edge、Decode、Pixel trail 用「距离前沿多少个字母」来度量，按字母画；到结尾时前沿要继续走过最后一个字母，直到效果收干净。

**Soft edge（默认按字母）**

- 不透明度 = 落后前沿的字母距离 / 边缘宽度 **18**，上限 1。
- `u = min(1, 距离 / (2.4 × 18))`。朝 `oklch(0.62 0.21 h)` 混合的比例是 `85% × (1 − u²)`，`h = 300 + 140 × (0.5 − u)`：前沿偏珊瑚，然后紫，然后蓝，最后回到正文色。在 OKLab 里混合。

**Decode（默认按字母）**

- 前沿后面 **7** 个字母显示占位字符，每 **55ms** 换一次。选哪个字符，用字母位置和节拍的哈希。
- 占位字符按宽度挑，免得挤到邻居。Prompt 给了两组具体字符：普通字母从 `acenorsuvxz0235689=+*` 里挑；窄字符（`i j l f t r I 1 ! . , ; : ' " | ( ) [ ] -`）从 `il1!:;|.` 里挑。中日韩用「一组常见字」，Prompt 没有给出这组字，不要自己编一张表当成原文。
- 真正的字母留在原位、设为透明，占位字符居中盖在上面。
- 颜色 `oklch(0.62 0.21 h)`，`h = 300 + 120 × (0.5 − t)`，`t = 距离 / 7`。不透明度 `55% × (0.55 + 0.45t)`：偏淡，前沿偏粉，后面更蓝。

**Pixel trail（默认按字母）**

- 最新的 **8** 个字母是粗像素，其后 **4** 个（8 的一半，向上取整）更细，再往后是真字。
- 把字形缩到 `1/P` 画到小画布上，alpha 高于 **105/255** 的视为实心，再关掉平滑放大盖回。真字留在下面、透明。`P` 先是 **3px（0.19em）**，更细的那档用它的一半，并且不要小于 **2** 个设备像素。
- 画布尺寸要算上 `devicePixelRatio` 和视图缩放，让色块落在整像素上（`image-rendering: pixelated`）。字形基线对齐字体的 ascent。整层不透明度 **45%**，比正文更浅。
- 每个字母散出 **2** 颗自己的实心块（用位置哈希挑选），在 **240ms** 内缓出：向后 **2–5** 块、向上 **1–3** 块；先是整块，再半块，然后消失。全程实心，不要半透明残影。

**Blur in（默认按字母）**

- **400ms** 内不透明度从 0 到 1，ease-out。
- **1.5px（0.09em）** 的模糊在这段时间的前 **60%** 内收完，所以字还在变实的时候已经锐利。模糊一到 0 就去掉 `filter`。

**Rise（默认按短语）**

- 作为 inline-block，**500ms** 内上移 **2px（0.13em）** 落位，不透明度 0 到 1，同时清掉 **1px（0.06em）** 的模糊，ease-out。

### 调参面板的默认和范围

官方 Prompt 的面板只在开发环境、而且只在你要的时候加。每种效果自己记自己的值。一行一个参数：滑块、标出默认、旁边写当前值。粒度是 Letter / Word / Phrase 三选一。改一个值就重放当前回答。有 Replay 和 Reset。选定之后写成命名常量或 token，再移除面板。

| 效果 | 行（默认，范围） | 默认粒度 |
|---|---|---|
| Soft edge | 边缘 18 个字母（2–40），着色 85%（0–100），色相跨度 140°（0–240） | Letter |
| Decode | 尾长 7 个字母（2–30），闪烁 55ms（20–200），强度 55%（10–100） | Letter |
| Pixel trail | 宽度 8 个字母（1–12），像素 3px（1–5），明度 45%（10–100），粒子每字 2 个（0–8） | Letter |
| Blur in | 时长 400ms（100–1200），模糊 1.5px（0–8） | Letter |
| Rise | 时长 500ms（100–1200），距离 2px（0–10） | Phrase |
| 每种都有 | 速度 110 字/秒（20–300） | — |

这张表是 Prompt 的默认，和上一节的绘制参数是同一套数。介绍帖只说「做成滑块」，没有给这些范围。

### 等待、滚动和操作

作者站点：首块在 **300ms** 内到达就跳过等待；否则等待态在原位淡出，正文从同一位置起笔。生成过程中发送按钮变成停止；复制、重试等要等回答结束后再淡入。只有读者停在底部时才自动跟着新文字走；一旦向上翻，就不要再拉回去，并给出回到底部的入口。

官方 Prompt 把同一段写得更具体（这些数站点正文没有）：

- 等待图形放在回答将要开始的位置，边长约为标签字号的 **1.5** 倍（Prompt 的例子是 13px 标签旁约 20px 的方块），旁边写 “Thinking”。一道更亮的带每 **1.6s** 扫过标签。图形用 **280ms** 从缩放 **0.9** 淡入，首块到达后用 **200ms** 淡出，文字从同一点开始。300ms 内到达则整段跳过。
- 图形本身：`r = cos 3θ` 的玫瑰线，画在 2 倍或 3 倍密度的画布上，只用墨水色。64 单位的方块里，半径 26；整条曲线当引导线，墨水 18%、线宽 2.4；一个点以 2 rad/s 沿曲线走，拖一条 1.6 rad 的尾。是一条线，不是圆球加尾巴。从尾（s = 0）到头（s = 1），不透明度 `s^1.8`，线宽 `0.4 + 7 × s^0.9`，圆头。
- 滚动：人在底部才跟随；向上离开后留在原地，并显示 Jump to latest。站点说的是「返回底部的入口」，没有给这个英文名字。
- 发送在生成期间变成停止；复制和重试在回答结束后淡入。
- 全页共用一个 `requestAnimationFrame` 循环，全部落定后停掉。

减弱动效下，等待只留静止的玫瑰线和标签，见下一节。

### 流式 Markdown

两边都要求：还没闭合的加粗、斜体、行内代码，按已经闭合来渲染；半截的标记不要露出来。站点还写明，孤立的 `*`、反引号这类语法符号要藏起来。

代码块和表格，两边不一致，不要合成第三条：

- 作者站点：结构完整之后再显示代码块和表格。
- 官方 Prompt：代码块从第一条完整的行开始显示；表格等表头行完整再显示。

### 颜色、减弱动效、读屏

这些来自官方 Prompt，站点正文没有单独写。

- 等待图形、Pixel trail、Blur in、Rise 只用正文色（白底上的例子是 `#141414`）。暗色下，等待图形和像素用浅色正文色；Soft edge 和 Decode 提高到 oklch 的 L **0.8**、C **0.15**。
- `prefers-reduced-motion`：等待显示静止玫瑰线和标签；不要模糊、位移、像素或占位字符。每个单位用 **150ms** 淡入，或直接出现。Prompt 给了这两种，没有规定必须选哪一种。
- 读屏：流式过程中 `aria-busy`，结束后一次 polite 播报。等待的可访问名称是 “Thinking”。画布和占位字符对读屏隐藏。

### 怎么画（平台）

官方 Prompt 标明这些是建议，要对照项目现有的技术栈，不是必须换一套：

- Web（演示的做法）：每个还在动的单位一个 span，每帧改样式。Decode 的占位字符用 `::after` 和 `content: attr()`。Pixel trail 用盖在文字上的一块画布。React 里不要把逐帧样式放进 state。
- iOS：SwiftUI `TextRenderer`（iOS 18+）；等待和像素用 `TimelineView` 里的 Canvas。Android：Compose 的 `drawWithContent` 加 `TextLayoutResult`，等待用 `withFrameNanos` 驱动的 Canvas。Flutter：`CustomPainter`。React Native：Reanimated 和 react-native-skia。

### 诊断表

改代码之前交一张表，一行一处（来自官方 Prompt）：

| 位置 | 字怎么到达、现在怎么画 | 哪里在顿或在跳 | 建议的效果和粒度 |

问要改哪几行，只改点头的那些。共享的文字 / Markdown 渲染和单页自己画的，分开写。

### 改完怎么验

这些来自官方 Prompt。

- 用一段不均匀的流重放：速度稳，大约落后 0.4 秒；结束后约 0.3 秒内收完。
- 每种效果都在真实字号下看，手机和放大后的视图都要看：像素块边缘是硬的，不能发灰；占位字符不能叠到邻居上；Blur in 在还没完全不透明时就已经清晰。
- 逐句时，句子没到齐不能露出任何一部分。中文的「逐词」按字出现。
- 落定之后没有一行移动或重新折行；已经显示过的内容在重渲染时不再动画。
- 中端手机上的长回答大约 60fps。减弱动效和读屏各走一遍。

## 实现要点（示例实现，非原帖代码）

下面把官方 Prompt 的默认收成常量，并给出速率、取词和 Blur in 的示例。函数是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有流式渲染时，把行为并进现有组件。结束阶段的排空、空格归谁、「在底部」的像素容差、后置标点和中日韩句末标点的字符表，来源都没有闭集，代码里标了「示例」。

```ts
/** 官方 Prompt 的默认。对象本身是本仓库整理。 */
export const STREAM_TEXT = {
  lagSec: 0.4,
  finishSec: 0.3,
  speedCharsPerSec: 110,
  followPerSec: 5,
  easeOut: "cubic-bezier(0, 0, 0.2, 1)",
  skipWaitMs: 300,
  waitFadeInMs: 280,
  waitFadeOutMs: 200,
  waitFromScale: 0.9,
  waitBandSec: 1.6,
  softEdgeLetters: 18,
  softTint: 0.85,
  softHueSpan: 140,
  decodeTail: 7,
  decodeFlickerMs: 55,
  decodeStrength: 0.55,
  pixelLetters: 8,
  pixelPx: 3,
  pixelEm: 0.19,
  pixelTone: 0.45,
  pixelParticles: 2,
  pixelLifeMs: 240,
  pixelAlphaCutoff: 105,
  blurInMs: 400,
  blurInEm: 0.09,
  blurClearsBy: 0.6,
  riseMs: 500,
  riseEm: 0.13,
  riseBlurEm: 0.06,
  reducedFadeMs: 150,
  inkOnWhite: "#141414",
} as const;

/**
 * 进行中的公式来自官方 Prompt：target = max(0.4 × speed, backlog / 0.4s)，
 * 再朝目标走 min(1, dt × 5)。
 * streamEnded 时改用 backlog / 0.3s，这是示例：Prompt 只要求约 0.3s 内放完，没有给第二条公式。
 */
export function stepRevealRate(
  rate: number,
  backlogChars: number,
  dtSec: number,
  streamEnded: boolean,
  speed = STREAM_TEXT.speedCharsPerSec,
): number {
  const floorRate = 0.4 * speed;
  const target = streamEnded && backlogChars > 0
    ? backlogChars / STREAM_TEXT.finishSec
    : Math.max(floorRate, backlogChars / STREAM_TEXT.lagSec);
  const blend = Math.min(1, Math.max(0, dtSec) * STREAM_TEXT.followPerSec);
  return rate + (target - rate) * blend;
}

export type RevealUnit = "letter" | "word" | "phrase";

/** 示例。Prompt 只说 closing punctuation，没有给字符表。 */
const CLOSING_PUNCT = new Set([
  "，", "。", "！", "？", "、", "；", "：", "…", "」", "』", "）", "》", "〉",
  ",", ".", "!", "?", ";", ":", ")", "]",
]);

/** 示例对应。Prompt 点了 CJK forms，没有逐字列出。ASCII 六个是 Prompt 写明的。 */
const PHRASE_END = new Set([",", ".", ";", ":", "!", "?", "，", "。", "；", "：", "！", "？", "、"]);

function isSpacelessScript(ch: string): boolean {
  return /\p{Script=Han}|\p{Script=Hiragana}|\p{Script=Katakana}|\p{Script=Hangul}/u.test(ch);
}

/**
 * 从缓冲区头部取下一个可以显示的单位。还不能显示时返回 null。
 * 空格附在词尾是示例：Prompt 只说词的边界是下一个空格。
 * 短语在分隔符到达之前不返回；调用方在流结束后应把剩余文本放完，不再等分隔符。
 */
export function takeUnit(
  buffer: string,
  unit: RevealUnit,
  flush: boolean,
): { text: string; rest: string } | null {
  if (buffer.length === 0) return null;
  const chars = Array.from(buffer);

  // Prompt 的「一个字符」这里按码点切。组合 emoji 怎么算一个字，来源没有写。
  if (unit === "letter") {
    return { text: chars[0], rest: chars.slice(1).join("") };
  }

  // 逐词且没有空格：一个字，后置标点跟在后面。标点还可能在下一块里，
  // 所以缓冲区在字或标点处结束时先不提交。这是示例策略，Prompt 没有规定要多等一个字。
  if (unit === "word" && (isSpacelessScript(chars[0]) || CLOSING_PUNCT.has(chars[0]))) {
    let end = CLOSING_PUNCT.has(chars[0]) ? 0 : 1;
    while (end < chars.length && CLOSING_PUNCT.has(chars[end])) end += 1;
    if (!flush && end === chars.length) return null;
    return { text: chars.slice(0, end).join(""), rest: chars.slice(end).join("") };
  }

  if (unit === "word") {
    const space = chars.indexOf(" ");
    if (space === -1) return flush ? { text: buffer, rest: "" } : null;
    const text = chars.slice(0, space + 1).join("");
    return { text, rest: chars.slice(space + 1).join("") };
  }

  const end = chars.findIndex((ch) => PHRASE_END.has(ch));
  if (end === -1) return flush ? { text: buffer, rest: "" } : null;
  const text = chars.slice(0, end + 1).join("");
  return { text, rest: chars.slice(end + 1).join("") };
}

/** 键是单位在全文中的起点。已有出生时间就不要改，避免重渲染重播。 */
export function birthAt(births: Map<number, number>, start: number, now: number): number {
  const existing = births.get(start);
  if (existing !== undefined) return existing;
  births.set(start, now);
  return now;
}

/**
 * Blur in。模糊在前 60% 时长内收到 0 后返回 null，调用方应去掉 filter。
 * 线性收模糊是示例：Prompt 只要求在前 60% 内清完，没有单独规定模糊曲线。
 * 不透明度请用 STREAM_TEXT.easeOut，不要把这条线性斜率当成透明度。
 */
export function blurInEm(ageMs: number): number | null {
  const windowMs = STREAM_TEXT.blurInMs * STREAM_TEXT.blurClearsBy;
  if (ageMs >= windowMs) return null;
  const t = Math.min(1, Math.max(0, ageMs / windowMs));
  return STREAM_TEXT.blurInEm * (1 - t);
}

/** 混色比例和色相来自官方 Prompt。OKLab 混合留给项目里的颜色工具，这里不另写转换。 */
export function softEdgeTint(lettersBehind: number, edge = STREAM_TEXT.softEdgeLetters): { mix: number; hue: number } {
  const u = Math.min(1, Math.max(0, lettersBehind) / (2.4 * edge));
  return {
    mix: STREAM_TEXT.softTint * (1 - u * u),
    hue: 300 + STREAM_TEXT.softHueSpan * (0.5 - u),
  };
}

/** 首块早于 300ms 就不要先画等待态。300 来自站点与 Prompt。 */
export function skipWaiting(firstChunkDelayMs: number): boolean {
  return firstChunkDelayMs <= STREAM_TEXT.skipWaitMs;
}

/**
 * 是否跟着新文字滚。容差像素来源没有给，4 是示例。
 * 为 false 时留下「回到最新」的入口，不要把滚动位置拉回去。
 */
export function readerAtBottom(el: HTMLElement, slopPx = 4): boolean {
  return el.scrollHeight - el.scrollTop - el.clientHeight <= slopPx;
}
```

用法要点：

- 块只追加进缓冲区。`requestAnimationFrame` 里用 `stepRevealRate` 决定这一帧能放多少字符，再用 `takeUnit` 取出整单位。流式进行中短语拿不到分隔符就停；`flush` 只在流结束、要把尾部在约 0.3 秒内放完时打开。
- `birthAt` 的 `start` 是该单位在整段回答里的下标。组件重渲染时传入同一张 Map，不要清空。
- Blur in 的不透明度用 `STREAM_TEXT.easeOut` 走完 400ms；`blurInEm` 返回 `null` 后立刻去掉 `filter`。Rise 用同一条曲线，距离用 `riseEm`（2px 在 16px 字号下的写法），不要在动画里改 `font-size`。
- Soft edge / Decode / Pixel trail 的像素和占位字符按上一节的 Prompt 默认画。中日韩 Decode 的「常见字」表来源没给，缺了就不要用占位字符冒充。
- 未闭合的行内 Markdown 按上文两节处理。代码块和表格不要在这个示例里选边实现。
- React 里逐帧的 opacity、filter、像素不要进 state。全页一个帧循环，落定后取消。
- 减弱动效：不走模糊、像素、占位字符和 Rise 的位移；单位用 150ms 淡入或直接出现。

## 可直接用的 Prompt（精简版）

> Smooth how this product reveals streamed AI text. Chunks arrive unevenly; do not paint a chunk the moment it lands. Buffer it, release whole units on a steady clock, and transition with one of Soft edge, Decode, Pixel trail, Blur in, or Rise. Inspect first and change only the surfaces I accept. Use the components, colours, and conventions already in the project. Do not add a dependency or an animation library unless I ask. Do not change the copy, layout, or styling of text that has already settled. Every number is a default from the author's demo, not a hard requirement. If a value is awkward to tune, expose it as a development-only slider instead of guessing a new one.
>
> Find every streamed surface and its transport (SSE, WebSocket, a fetch stream, or an SDK hook): where chunks are appended, how often the view renders, how Markdown and code are drawn, and what shows while waiting. Note the text colour, dark mode, and reduced motion. Report one row per surface: where, how text arrives and is drawn, what stalls or pops, and the effect plus unit you suggest. Code, data, agent steps, and tool output: by letter, with Decode or Pixel trail, never by phrase, because commas and periods also sit inside numbers, code, and URLs. Everyday chat: by word, with Blur in. Long writing, summaries, and translations: by phrase, shown only once the phrase has arrived, with Blur in or Soft edge. Titles, short replies, and suggested questions: by phrase, with Rise. When unsure, Blur in by letter. A faster model can use a larger unit so the screen does not flicker; a slower one should advance by letter. Ask which rows to change, with which effect and unit, and whether to add the tuning panel.
>
> Under every effect, append chunks to a buffer and move text out at most once per animation frame. The target rate is max(0.4 × speed, backlog / 0.4s), then move the current rate toward it by min(1, dt × 5). Speed defaults to 110 characters a second, so the visible text stays about 0.4s behind what has arrived. After the stream ends, show the remainder within about 0.3s. A letter is one character. A word runs up to the next space; in Chinese, Japanese, and Korean a word is one character, and closing punctuation stays with the character before it. A phrase runs through the next comma, period, semicolon, colon, exclamation, or question mark, including the CJK forms, and appears as one piece only after that mark has arrived.
>
> Store a birth time the first time a unit is drawn, keyed by where it starts, so a re-render does not replay it. Once settled, it is plain text. Do not change font size or line breaks. Keep a word nowrap while its letters are still styled. Lengths are for 16px text; use the em values. Ease-out is cubic-bezier(0, 0, 0.2, 1). Soft edge, Decode, and Pixel trail are measured in letters from a moving front and drawn per letter; the unit only decides how much text is admitted at once. After the last letter, keep the front moving until the effect has cleared.
>
> Use the reference file for each effect's defaults: Soft edge over 18 letters with the OKLab tint; Decode's 7-letter tail, 55ms flicker, and width-matched stand-ins; Pixel trail's 8 coarse letters, 3px blocks, 45% tone, and two solid particles over 240ms; Blur in over 400ms with a 1.5px blur gone in the first 60%, then drop the filter; Rise over 500ms by 2px. The wait, Pixel trail, Blur in, and Rise use my text colour (or #141414 on white). On a dark theme, draw the wait and the pixels in the light text colour, and raise Soft edge and Decode to oklch L 0.8, C 0.15.
>
> If the first chunk arrives within 300ms, skip the waiting state. Otherwise fade the waiting figure out in place and start the answer in that same spot; the figure's rose-curve defaults are in the reference file. Send becomes Stop while the answer is generating. Copy and retry fade in only after it ends. Follow new text only while the reader is at the bottom; if they scroll up, leave them there and offer a way to the latest text. For Markdown still in progress, render an unclosed bold, italic, or inline code run as closed, and hide a half-written marker. For code blocks and tables, follow the reference file's note that the author site and the prompt disagree, and do not invent a third rule. One animation-frame loop for the page, stopped once everything has settled.
>
> Reduced motion: a still waiting mark and its label, no blur, movement, pixels, or stand-ins; each unit fades in over 150ms or appears at once. Screen readers: aria-busy while streaming, then one polite announcement; the wait reads "Thinking"; canvases and stand-ins stay hidden.
>
> If I asked for the tuning panel, add it in development only, one slider per value in the reference file, with Letter / Word / Phrase, Replay, and Reset. Changing a value replays the answer. Each effect keeps its own values. After I choose, write named constants and remove the panel.
>
> Before editing, show the table and wait. Afterwards, replay an uneven stream and check the cases in the reference file, including a phone, a scaled view, reduced motion, and a screen reader.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/030-streaming-text/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2132282410532548915 。

## 常见错误

- 每收到一块就立刻画上，文字随着块的大小忽快忽停。
- 所有场景都用同一种粒度。日常对话被切成逐字母，或长文在半句时就冒出来。
- 输出很快仍逐字母，画面频繁闪；输出很慢仍一大块出现，看不出还在往前走。
- 代码、数据、网址按逗号或句号切成「句」，把 `3.14`、`1,000` 从中间拆开。
- 中文（以及 Prompt 里的日文、韩文）逐词仍去找空格；后置标点单独跳出来。
- 短语的分隔符还没到，就把半句画出来。
- 流已经结束，尾部却因为等不到句号一直不出现。
- 入场改了字号或折行，已经读到的行被顶动。字母还在动画时允许该词换行。
- 组件重渲染后，已经显示过的字再播一遍动画。
- 落定之后还留着 filter、像素或占位字符，没有回到普通文字。
- Soft edge、Decode、Pixel trail 停在最后一个字母上，前沿的效果收不干净。
- 未闭合的加粗、斜体、行内代码把孤立的 `*` 或反引号露给读者。
- 把站点的「代码块和表格等结构完整」和 Prompt 的「代码从第一条完整行、表格从表头完整」揉成一套来源里没有的规则。
- 读者已经向上翻了，视图仍被拉回底部；或者离开底部之后没有回到最新内容的入口。
- 首块在 300ms 内到达，却先闪一下等待态。等待态淡出后，正文换了一个位置起笔。
- 生成过程中发送按钮还在；回答还没结束，复制和重试已经出现。
- 减弱动效下仍有模糊、位移、像素或占位字符。读屏在流式过程中反复打断，或把画布和占位字符读出来。
- 像素开了平滑，色块发灰；占位字符比真字宽，叠到旁边的字上。
- 在 React state 里存逐帧样式，或每个数据块各起一个动画循环。
- 不会调某个效果时直接改一版，而不是先做成滑块。调完又把面板留在生产环境。
- 没问过就加上动画库，或另做一页演示，而不是改现有的流式输出。
- 诊断表还没点头就开始改。
- 把只在约 44 秒演示视频里出现的细节写成规则。
- 把介绍帖的三条粒度、站点的五种效果和 Prompt 的默认混成一套新数；或给中日韩 Decode 编一张「常见字」表当成原文。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2132276886772269225 （2026-12-14 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-13）
- Prompt 回复：https://x.com/Kubai087/status/2132282410532548915 （2026-12-14 01:11:57 UTC）。整理本文时，所依据的回复摘录不完整，完整 Prompt 以作者站点为准
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/030-streaming-text/
- 英文页同一条：https://vibedesign.tips/030-streaming-text/ （标题 Five ways to reveal streamed AI text）
- 站点上的技能页（同一则 Prompt）：https://vibedesign.tips/skills/kubai-streaming-text/SKILL.md
- 站点正文提到的系列 017（等待状态）、028（布局偏移），本分支基于 main，这两条尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 44 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `STREAM_TEXT`、`stepRevealRate`、`takeUnit`、`birthAt`、`blurInEm`、`softEdgeTint`、`skipWaiting`、`readerAtBottom`，以及把 Prompt 默认值收成常量、把结束阶段写成 `backlog / 0.3s`，是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
