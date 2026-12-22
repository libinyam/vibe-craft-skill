# 035 · 数字变化的动效怎么选？
**6 ways to animate a changing number**

> 分类：动效 Motion · 原帖：[2026-12-21](https://x.com/Kubai087/status/2135175989852619043) · Prompt：[作者回复](https://x.com/Kubai087/status/2135183979645149256) · 演示：[作者站点](https://vibedesign.tips/zh/035-number-transitions/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖点出等宽数字、平滑宽度、一秒变好几次就不要动画，以及六种示例各自适合什么。站点把选型、方向、格式变化、打断、减弱动效和读屏写具体了。Prompt 里的时长、曲线、公式和滑块范围会另行标明是演示默认。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-22 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-21。Prompt 回复为 2026-12-22 01:21:45 UTC。介绍帖附约 50 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[数字变化的 6 种动效](https://vibedesign.tips/zh/035-number-transitions/)」，英文页题为 [6 ways to animate a changing number](https://vibedesign.tips/035-number-transitions/)。本文中文标题用介绍帖，英文标题用英文页标题。站点路径 slug 是 `035-number-transitions`。技能页中文题与站点中文题相同。没有英文原帖。回复帖与作者站点、技能页上的 Prompt 是同一则。站点 markdown 把本条记为 published 2026-12-22；本仓库日期仍按介绍帖的 America/Los_Angeles 日期。

## 原理

数字一变就整段换成新值，读者看不见变化；所有数字都用同一种从 0 数上去，又会拖慢操作、也说不清涨还是跌。变化本身要让人看出方向，并大致看出幅度，同时不要把旁边的布局推来推去。

先看三件事：这次变化是谁触发的、数值往哪边走、格式有没有变。再从六种过渡里选一种，或者干脆不动。介绍帖写明：每种动效的表现力不同，要结合场景判断，不宜过多。

静止时，数字应和现在长得一样。沿用项目已有的组件、字体、颜色和数字格式。没问过就不要加依赖，也不要另做一页演示。

## 规则 / 数值

先盘点，再建议。点头的那些才改。下面的数都是演示默认，不是硬性指标。Prompt 自己写了：每个值来自能跑的演示，是默认，不是要求。

### 先看产品

这些来自官方 Prompt。站点的「交给 AI」是同一段要求的概述。站点点名可以把 Prompt 交给 Claude Code、Codex、Cursor、WorkBuddy 等工具。

动手之前，找出屏幕上会变的每一个数字：谁让它变（用户自己点、服务器推来、计时器、筛选或时间范围切换、首次加载）、多久变一次、往哪边变、变多少，以及现在怎么格式化（货币、分隔符、小数、单位、10K 或 1.2万 这类紧凑写法）。再找出框架、数字在哪里格式化、字体有没有等宽数字，以及项目怎么处理减弱动效和读屏。每个数字写一行：在哪、谁让它变、现在怎么变、建议用第几种效果，并用几个字说明理由。

然后一次问一件事，并标出推荐答案：

1. 改哪些行：变化本身对读者有意义的那些，例如余额、购物车、点赞或报表（推荐）、每一行，或用户点名的那些。
2. 调参面板：只在开发时出现（推荐），或完全不加。

只改用户同意的部分。

### 六种过渡用在哪

介绍帖只写了六种示例各自适合的场景。站点补了演示里的表现。Prompt 用「谁触发、往哪变、格式变没变」来选。两边的场景名单不完全相同，不要并成一份新名单。

| 效果 | 介绍帖怎么说 | 站点演示 | 适合 |
|---|---|---|---|
| 逐位滚动 Odometer | 余额、实时资产这类外部推送、需要体现涨跌的数值 | 账户余额。只滚变化的数位，增加向上、减少向下，从个位向左依次带动；符号和小数点不动 | 外部推来、要看出涨跌的数值。Prompt 还点了订单总额、实时数字 |
| 数值计数 Count up | 周报、数据看板这类汇总统计 | 活动周报。首次打开从 0 数到目标；切换时间范围时从旧值过渡；配套进度条一起走；单位不动 | 一组数字一起出现，或随筛选切换的汇总 |
| 上下滑动 Slide | 购物车数量、步进器这类用户手动增减的数值 | 购物车数量。旧值滑出，新值从对侧滑入；增加向上、减少向下；关联总价同向滑动 | 用户自己加减的小数值，以及跟着变的总价。Prompt 还点了座位数、页码 |
| 弹跳 Pop | 点赞、投票这类即时反馈 | 帖子点赞。图标和数字一起放大再落下，图标背后扩出一圈轮廓再淡掉；别人触发时只让数字弹 | 用户刚点过的轻量计数。Prompt 还点了 reaction |
| 模糊切换 Blur morph | 格式或单位变了，例如 9,999 → 10K | 粉丝数。旧值在原地变糊并淡出，新值从模糊收回到清晰；容器宽度平滑过渡 | 格式或单位对不齐的时候。站点还举了 59s → 1m。Prompt 还举了 1 item → 2 items |
| 翻页 Flip | 视觉存在感较强；倒计时、时钟这类大字号、逐秒更新 | 发布会倒计时。上半页翻下去盖住下半页，并带明暗变化；每秒只翻数字变了的卡片 | 大字号、时间本身就是重点的倒计时或时钟 |

### 怎么选

站点把选择收成三问。Prompt 第 1 节是同一套判断。

- **谁触发。** 用户自己点的（点赞、加减数量）要短、要跟手。外部推来的（余额、实时数据）可以稍慢，让人看见变动，但不要抢注意力。报表只在第一次打开时从 0 数起，之后从旧值过渡。
- **方向。** 增加向上，减少向下。逐位滚动只动变了的数位，进位时从个位起向左依次带动。有联动的数字（购物车数量和总价）沿同一方向一起走。
- **格式变了就不要逐位滚。** 跨过紧凑写法或换了单位时（9,999 → 10K、59s → 1m），数位和单位不再一一对应，逐位滚动没有意义，改用模糊切换在原地交替。

这些情况不要加动画，只开等宽数字：一秒变好几次的进度或计时（Prompt 还点了上传速度、毫秒计时、滚动位置）、大表格和密集列表，以及普通数字的第一次渲染。Count up 的首次打开是例外，它本来就要从 0 数到目标。

时长也按同一条分界。用户自己点的反馈要短：Pop **420ms**，Slide **380ms**。外部推来的可以稍长，好让人注意到：Odometer **700ms**，Count up **1200ms**。任何一种落定都不要超过大约 **1.2s**。这些时长是 Prompt 的演示默认。

### 每种效果都要守的规则

介绍帖写了等宽数字、平滑宽度，以及一秒变好几次就不要动画。其余细则来自站点和 Prompt。

- **用平台的数字格式化工具拆开再动画。** Web 用 `Intl.NumberFormat` 和 `formatToParts`，Apple 平台用 `NumberFormatter`，Android 用 `DecimalFormat`。不要自己拼字符串，否则多语言分隔符和紧凑写法（10K、1.2万；英文页写作 1.2M）会错。只动画会变的数字部分。货币符号、千分位、小数点和单位保持不动。
- **等宽数字。** 连续计数、频繁变动或要上下对齐的数字，开 `font-variant-numeric: tabular-nums`，或改用等宽字体，避免「1」和「8」宽度不同而左右晃。确认字体真有这套字形；样式表后面的 `font` 简写可能把它重置掉。站点把这条指向系列 007 和 028。这两条不在本分支，这里不展开。
- **逐位滚动是例外。** 它用比例数字，并让每一列的宽度跟着目标数字平滑过渡，这样「1」两侧不会空出一截。
- **宽度平滑过渡。** 用了比例数字，或位数增减、格式切换时，容器宽度跟着这段动效过渡到新宽度，旁边的文字和按钮跟着滑过去，不要一下子跳开。
- **新值来得比动画快。** 动画还没结束又收到新值时，从当前画面接着走向最新值。不要跳回旧值、不要重播、不要把中间步骤排成队。第一次渲染、或数字重新进入视野时，直接显示静止的最终值；只动画读者看得见的变化。页面在后台标签页时立刻落到最终值，切回来不要补播过时动画。
- **减弱动态效果。** 系统打开减弱动效时，直接换成新值，或用轻柔的交叉淡化。Prompt 给的淡化时长是 **150ms**。滚动、翻页、滑动、缩放和模糊都去掉。
- **读屏与复制。** 读屏只在变化完成时播报一次最终数值，不读中间帧。Prompt 写在数字或其标签上用 `aria-live="polite"`。滚动轨道对读屏隐藏。选中并复制应得到纯数值，而不是轨道里的 `0123456789`。
- **涨跌颜色按市场。** 如果用颜色表示涨跌：中国大陆通常红涨绿跌；欧美及多数其他市场通常绿涨红跌。

### 六种效果的演示默认

下面的曲线、时长和公式来自 Prompt 第 3 节，都是演示默认。站点只写了表现，没有这些数。

曲线约定：ease-out 是 `cubic-bezier(0, 0, 0.2, 1)`；standard 是 `cubic-bezier(0.4, 0, 0.2, 1)`；back-out 是 `p = 1 + (c + 1)(t - 1)^3 + c(t - 1)^2`。

**逐位滚动。** 每一位是一列重复的 0–9，裁成只看见一个字，上下两端用遮罩从透明过渡到实色，各占 **18%**。这一列在 **700ms** 内滚到新数字，back-out，`c = 0.66`（Bounce **30%** × 2.2）。增加向上，减少向下。滚动距离小于一整圈，不要把中间每一个数字都滚一遍。最低位先动，向左每一位晚 **45ms**。列按从右往左的数位来认，新出现的最高位才不会把其他列挤走。新数位以及随之出现的分隔符从宽度 0 打开并淡入；少掉的数位先滚到 0 再收起。这里用比例数字，每一列宽度过渡到新数字的宽度。

**数值计数。** 从旧值（第一次看见时从 0）数到新值，**1200ms**，expo-out：`1 - 2^(-10t)`。配套的进度条或圆环走同一条曲线。每一帧按该数字自己的精度取整。单位不动。

**上下滑动。** **380ms**，standard 曲线。旧值滑出，新值从对侧滑入，位移是容器高度的 **70%**（步进器的凹槽、按钮），移动时带 **2px** 模糊。增加向上，减少向下。旧值在前 **60%** 时间里淡出，新值在 **20%–80%** 之间淡入。裁切以容器边缘为准，不要按文字自己的盒子裁。数量和总价同时、同向移动。

**弹跳。** **420ms**。图标在前 **30%** 放到 **1.3**，再落回，并略低于 1：`s = 1 + 0.3 (1 - u) cos(1.25 π u)`，`u` 是过了峰值之后的时间，从 0 到 1。数字放大的幅度是图标的 **70%**，也就是到 **1.21**。图标立刻填上目标颜色，不要从另一种颜色淡过去。图标背后，它自己的轮廓在 **600ms** 内从 1 扩到 **2.1** 倍，ease-out，按 `1 - e^2` 淡出，线宽收到一半。不要阴影，不要发光。

**模糊切换。** 旧值和新值叠在同一处，对准同一个中心。**460ms** 里，旧值淡出、模糊到 **6px**、缩到 **0.94**；新值从 **6px** 模糊、**1.06** 的大小淡入并收到 1。两边都是 ease-out，各自用这段时间的三分之二，重叠一半。容器宽度按 standard 曲线过渡到新宽度。

**翻页。** 每一位是一张从中间铰链分开的卡片。**560ms**：前一半，带着旧数字的上页从 0 翻到 **-90deg**，ease-in（`cubic-bezier(0.5, 0, 0.85, 0.35)`），露出后面新数字的上半；后一半，带着新数字的下页从 **90deg** 翻到 0，back-out，`c = 0.45`，盖住旧数字的下半。透视用 `perspective(300px)`。明暗：正在落下的那一页转到侧面时暗到 **45%**；它揭开的那一半从该暗度的 **60%** 开始再变清楚；旧的下半页在新页落下时暗到该暗度的一半。只翻数字变了的卡片，并且一起翻。卡片按真实翻页钟来画：上半略亮于下半，中间一条深色铰链、两端有销钉，数字用窄的 condensed 字形，底下再叠两三页。

### 数字放在哪

这些来自 Prompt 第 4 节。站点没有单独写这一节。

- 撑起一屏的数字（余额、倒计时）要大、要重。图标旁边的计数跟周围文字一样大，图标的线宽跟这个字重对齐。
- 金额和计数用干净的 grotesk；翻页钟用 condensed。检查这套字体的等宽数字，以及 1、4、7 画得好不好。
- 数字在动的时候，不要被指针、toast 或 tooltip 挡住。

### 调参面板

站点写了六种效果各有滑块、标出默认值，可以 Replay、Reset，也可以直接点演示小窗里的按钮。下面的范围来自 Prompt 第 5 节，都是演示默认。

若用户要面板：只放在开发环境。一行一个数，滑块旁标出默认值和当前值，并提供 Replay 和 Reset。每种效果各自保存自己的值。

| 效果 | 滑块与默认 |
|---|---|
| Odometer | Duration **700ms**（200–1400），Stagger **45ms**（0–120），Bounce **30%**（0–100） |
| Count up | Duration **1200ms**（300–2500），Curve **Expo**（Linear、Ease out、Expo） |
| Slide | Duration **380ms**（100–900），Distance **70%**（20–120），Blur **2px**（0–10） |
| Pop | Scale **1.3x**（1–1.8），Duration **420ms**（120–800），Outline **600ms**（0–1500） |
| Blur morph | Duration **460ms**（150–1000），Blur **6px**（0–20），Overlap **50%**（0–100） |
| Flip | Duration **560ms**（200–900），Shade **45%**（0–90），Depth **300px**（120–800） |

选定之后，把值写成命名常量或 token，再拿掉面板。

### 平台建议

这些来自 Prompt 第 6 节。Prompt 自己写了：这是建议，要对照现有技术栈和版本。

- Web（演示的做法）：每个会变的部分一个 span，只动 `transform` 和透明度；整页共用一个 `requestAnimationFrame` 循环；用 `overflow: clip` 裁切，避免被滚出内容。翻页：每张卡片两个静止半页加两个翻页，`backface-visibility: hidden`。
- iOS：Odometer 和 Slide 可用 SwiftUI `contentTransition(.numericText(value:))`；Flip 用 `rotation3DEffect`；Pop 用弹簧或关键帧里的 `scaleEffect`。Android：Compose `AnimatedContent` 按位滑动并淡入淡出，Count up 用 `animateFloatAsState`。Flutter：`AnimatedSwitcher` 和 `TweenAnimationBuilder`。React Native：Reanimated。

### 做完核对

这些是 Prompt 第 7 节的检查项：每个数字都向上、向下各变一次，变 1 也变很多，跨过新数位和新分隔符，换到新格式，并在动画中途再变一次。计数时没有左右晃；分隔符和单位不动；盒子宽度不跳；旁边的元素跟着滑。逐位滚动不会转错方向，也不会转超过一圈。翻页只翻变了的卡片，不会露出空白的一半。浅色、深色、减弱动效、读屏、复制粘贴、后台标签页都看过。中端手机上 **60 fps**。

## 实现要点（示例实现，非原帖代码）

下面把 Prompt 已经写明的演示默认收成常量，并给出格式拆分、打断和减弱动效的示例。函数是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有数字组件时，把行为并进现有组件。`tabular-nums` 被后面的 `font` 简写重置，是 Prompt 点名要检查的情况；示例把等宽数字写在简写之后。

```ts
/** 官方 Prompt 的演示默认。对象本身是本仓库整理。 */
export const NUMBER_MOTION = {
  odometerMs: 700,
  odometerStaggerMs: 45,
  odometerBounce: 0.3,
  odometerBackOutC: 0.66,
  odometerMask: 0.18,
  countUpMs: 1200,
  slideMs: 380,
  slideDistance: 0.7,
  slideBlurPx: 2,
  popMs: 420,
  popScale: 1.3,
  popCountScale: 1.21,
  popOutlineMs: 600,
  popOutlineScale: 2.1,
  blurMs: 460,
  blurPx: 6,
  blurOverlap: 0.5,
  flipMs: 560,
  flipShade: 0.45,
  flipDepthPx: 300,
  reducedCrossfadeMs: 150,
} as const;

export const EASE_OUT = 'cubic-bezier(0, 0, 0.2, 1)';
export const EASE_STANDARD = 'cubic-bezier(0.4, 0, 0.2, 1)';

export function backOut(t: number, c: number): number {
  return 1 + (c + 1) * (t - 1) ** 3 + c * (t - 1) ** 2;
}

export function expoOut(t: number): number {
  return 1 - 2 ** (-10 * t);
}

/** 示例：用平台格式化拆开，只把数字部分交给动画。 */
export function splitNumberParts(value: number, locales?: string | string[], options?: Intl.NumberFormatOptions) {
  return new Intl.NumberFormat(locales, options).formatToParts(value);
}

/**
 * 示例：动画中途来了新目标，从当前显示值接着走，不重播、不排队。
 * 来源只要求从当前位置走向最新值，没有规定插值函数。
 */
export function retarget(current: number, next: number) {
  return { from: current, to: next };
}
```

```css
/* 示例：会变的数字开等宽数字，并写在 font 简写之后，避免被重置。 */
.stat-value {
  font: 600 28px/1 var(--font-sans);
  font-variant-numeric: tabular-nums;
}

/* 示例：位数或格式变化时，宽度跟着过渡。具体时长跟当前效果走。 */
.stat-value.is-resizing {
  transition: width var(--number-motion-duration, 460ms) cubic-bezier(0.4, 0, 0.2, 1);
}

@media (prefers-reduced-motion: reduce) {
  .stat-value,
  .stat-value * {
    animation: none;
    transition: opacity 150ms linear; /* 150ms 是 Prompt 的淡化默认；曲线来源未指定 */
    filter: none;
    transform: none;
  }
}
```

用法要点：货币符号、分隔符、小数点和单位单独放，不要跟着数字一起滚。逐位滚动不要开 `tabular-nums`，改让每一列宽度过渡。读屏节点放最终格式化后的字符串，滚动列 `aria-hidden="true"`。后台标签页直接写最终值。

## 可直接用的 Prompt（精简版）

> Find every number in this product that changes on screen: balances, totals, prices, quantities, counts, stats, countdowns. For each, note who changes it, how often, which way, and how it is formatted. Suggest one transition, then wait for my go-ahead. Change only the rows I approve. Use the existing components, fonts, colours and number formatting. Do not add a dependency unless I ask. A number at rest should look as it does now. Every duration and curve below is a demo default from the author's prompt, not a hard requirement.
>
> Choose by who changed it, which way it moved, and whether the format changed. Server-pushed figures where direction matters: Odometer, only the digits that changed, up for a rise and down for a drop, staggered from the ones place. A set of figures that appear or change together: Count up, from zero on first view and from the old values after, with any bar or ring on the same curve. A small number the user steps: Slide, up for more and down for less, and move a linked total the same way. A count the user just tapped: Pop on the icon and the count; if someone else changed it, Pop on the count alone. A format or unit change such as 9,999 to 10K or 59s to 1m: Blur morph in place. A large once-a-second countdown: Flip, and turn only the cards whose digit changed. No motion, tabular figures only, when a number updates several times a second, in large tables and dense lists, and on first render except Count up.
>
> Format with the platform formatter and keep signs, separators, the decimal point and units still. Use tabular figures on counting or changing numbers, except Odometer, which uses proportional figures and eases each column width. Ease the box width when the digit count or format changes. If a new value arrives mid-animation, continue from the current frame to the newest value. In a hidden tab, set the final value at once. Reduced motion: swap at once, or crossfade in 150ms, with no roll, flip, slide, scale or blur. Screen readers hear the final value once; copying yields the plain number. Rise and fall colours follow the market. User taps stay short; pushed values may take longer; nothing settles slower than about 1.2s.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/035-number-transitions/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2135183979645149256 。

## 常见错误

- 所有会变的数字都用同一种从 0 数上去，或一帧换成新值，变化本身看不见。
- 用户刚点的点赞、加减数量，反馈拖得和余额滚动一样长。
- 增加和减少走同一个方向，或购物车数量和总价各滑各的。
- 9,999 变成 10K、59s 变成 1m 时仍逐位滚动。
- 一秒变好几次的进度、毫秒计时、大表格和密集列表也在做动画。
- 普通数字第一次出现就滚动或计数。Count up 的首次打开除外。
- 货币符号、千分位、小数点或单位跟着数字一起动。自己拼格式字符串，紧凑写法或分隔符出错。
- 计数时没开等宽数字，「1」和「8」把旁边的字推来推去。`font` 简写写在 `tabular-nums` 后面，等宽数字被重置。
- 逐位滚动仍用等宽数字，「1」两侧空出一截。
- 位数变了，容器宽度一下子跳开，旁边的按钮跟着跳。
- 动画没完又来了新值，先跳回旧值再重播，或把中间值排成队。
- 后台标签页里把过时动画攒着，切回来再补播。
- 减弱动效时仍在滚动、翻页、滑动、缩放或模糊。
- 读屏把中间帧逐个读出来，或复制得到轨道里的 `0123456789`。
- 涨跌颜色不按目标市场，中国大陆页面做成绿涨红跌。
- 翻页把没变的卡片也翻一遍，或翻到一半露出空白。
- 逐位滚动转错方向，或一次转超过一圈。
- 数字在动时被 toast、tooltip 或指针挡住。
- 把介绍帖视频里的画面写成规则。
- 还没列出屏幕上会变的数字、没等点头，就开始改。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2135175989852619043 （2026-12-22 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-21）
- Prompt 回复：https://x.com/Kubai087/status/2135183979645149256 （2026-12-22 01:21:45 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/035-number-transitions/
- 英文页同一条：https://vibedesign.tips/035-number-transitions/ （标题 6 ways to animate a changing number）
- 站点上的技能页（同一则 Prompt；页面中文题为「数字变化的 6 种动效」）：https://vibedesign.tips/skills/kubai-number-transitions/SKILL.md
- 站点正文提到的系列 007、028 不在本分支，本文只保留站点点名的那句指向
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 50 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `NUMBER_MOTION`、曲线函数、`splitNumberParts`、`retarget`，以及等宽数字和减弱动效的 CSS，是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
