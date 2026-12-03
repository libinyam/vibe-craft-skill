# 028 · 消除界面里的布局偏移
**Removing layout shift from the interface**

> 分类：交互 Interaction · 原帖：[2026-12-02](https://x.com/Kubai087/status/2128290620401697210) · Prompt：[作者回复](https://x.com/Kubai087/status/2128294096821481956) · 演示：[作者站点](https://vibedesign.tips/zh/028-layout-shift/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。四条原则和五类常见场景来自介绍帖，站点把每条写具体了，并补上滚动条、网页字体、顶部横幅、骨架屏失配和预期内的结构位移。Prompt 里的默认值、诊断范围、改造步骤和验收方式会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-03 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-02。Prompt 回复为 2026-12-03 01:03:49 UTC。介绍帖附约 56 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[消除界面里的布局偏移](https://vibedesign.tips/zh/028-layout-shift/)」，英文页题为 [Removing layout shift from the interface](https://vibedesign.tips/028-layout-shift/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。站点正文还指向系列 007、017、024；本分支基于 main，这三条尚未合入。

## 原理

元素已经出现在屏幕上，后来又因为自己或旁边的东西改了尺寸而挪了位置，这就是布局偏移（Layout Shift）。正在读的段落突然掉下去，或指针下面的按钮在点击前溜走：轻则打断注意，重则点错。介绍帖指出，AI 生成的界面特别容易犯这个错——排版往往只对准落定后的样子，没有给加载、等待、选中、报错这些中间状态留出它们实际要占的空间。

处理组件状态变化、异步加载和显隐时，目标是让布局保持稳定、连续。介绍帖和作者站点把它写成四条原则，按场景权衡，不是每条都要用到极限：

1. **先占位，再出现。** 新内容加载或进入前，先确定它的位置和尺寸，到达时不要把周围挤开。
2. **同一位置，同样大小。** 在同一块区域里来回切换的内容，无论当前是哪种状态，占的空间尽量一致。
3. **少变化，晚变化。** 加载这类过渡阶段先沿用此刻的尺寸，等结果确定再调，避免一次操作跳好几下。
4. **预留位置或过渡。** 结构确实要改时，优先提前留空；周围元素不得不让位时，用过渡带着走，不要瞬间跳。

这是改产品里已有组件和页面的占位与尺寸变化，不是另做一页演示，也不改元素落定之后的样子。项目里已有图片组件、骨架屏、按钮、表单、Tab、Toast 和设计 token，就在那些上面改。没有问过，不要加依赖、新的组件库、骨架屏体系或布局偏移监测。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt。动手之前先找出首次绘制之后会改尺寸、会插进来、或因此带动别人的东西，至少覆盖：

- 媒体：图片、头像、Logo、缩略图、背景图、音视频播放器、iframe 与嵌入（地图、社交帖、支付和视频控件）、广告位、数据到达后才确定尺寸的图表和画布、以图片或字体加载的图标。
- 后到的内容：列表、表格、网格、信息流；卡片；搜索结果和计数；评论；仪表盘模块；服务端先渲染、到客户端又改掉的页面（hydration、功能开关、A/B、按用户变化的内容）；无限滚动和「加载更多」；空状态变成内容；被替换掉的骨架屏和转圈。
- 文字：网页字体替换；比原文更长的译文；会变的文案（「关注 / 已关注」「复制 / 已复制」「展开 / 收起」）；相对时间；后到的名称和标题；选中或悬停时加粗、改字号；很晚才截断的文本。
- 数字：价格和合计、计数和角标（9 变成 10）、点赞和浏览、计时和倒计时、进度百分比、分数、行情、图表轴和图例。
- 带状态的控件：加载、成功、已复制的按钮；关注、点赞、收藏、订阅这类开关；靠字重标记选中的 Tab、分段控件、导航和筛选；把当前选项当标签的下拉；增删的 Chip / 标签；步进器；手风琴和「阅读更多」；会变宽的搜索框。
- 表单：校验报错、辅助说明、字数统计、密码强度、成功提示、随前序选项显隐的字段、自动填充。
- 插进文档流的东西：Cookie / 同意条、公告栏、「有新内容」条、安装提示、写在文档流里的 Toast 和警告、高度会变的吸顶或收起顶栏、手机上的屏幕键盘。
- 页面本身：滚动条出现、弹窗锁滚动、字体 / 样式表 / 脚本到达后的重排、脚本决定的断点、会加边框或内边距的悬停和聚焦样式。

每一处记下是什么触发的、谁被挤动了。如果跑在浏览器里，用 Chrome DevTools 录一次页面加载和主要流程（Performance 面板的 Layout shifts 轨道；Rendering > Layout shift regions，会闪出挪过的区域），记下最严重的几处和页面的 CLS。用几行说清发现即可。

### 图片与媒体

介绍帖：尺寸或比例固定的内容，如图片、视频、地图、图表，应提前留足空间或用骨架图占位，内容到达后在原位淡入。

作者站点补充：如果加载前不留位置，界面起初只有文字；资源一到就把容器撑开，下面的标题和按钮会骤然下掉。按固有尺寸或比例先留出框，框里放浅底扫光的骨架或模糊预览，真实画面就绪后再柔和淡入。头像和 Logo 在图片缺失、改显示默认图形或首字母时，也要保持完全一样的尺寸。生图等场景的等待与显影，站点指向系列 024；本分支基于 main，该条尚未合入，作者站点有同一条。

官方 Prompt 的默认：每个 `img` 和 `video` 写上 `width` / `height`，或给盒子 `aspect-ratio` 和 `object-fit`；嵌入、地图、播放器、图表和广告位在加载前就有固定尺寸或比例。占位用项目里已有的占位或骨架，内容在预留的框里淡入。

### 按钮

介绍帖：进入加载状态时锁定当前宽度，只用加载图标替换文案；切换后的文案长度不同时，宽度平滑过渡到新的尺寸。不要预留最长文案的宽度，以免短文案两侧留白；频繁切换的按钮，尽量保持文案长度一致，或改由 icon 和颜色表达状态。

作者站点用「关注 → 关注中… → 已关注」说明问题：三种状态三种宽度，旁边的「分享」会被带两次，取消时再反向走一遍。直接按最长文案定宽，短文案会两侧空一截，视觉重心也不稳。

更稳的两步：进入加载时锁定点击瞬间的宽度，隐去文字，只在正中放加载图标，等待过程尺寸不变；结果确定且新文案长度不同时，再把宽度平滑过渡到目标，新旧文案交叉淡入淡出，让旁边的控件跟着滑，而不是跳。播放 / 暂停、点赞这类来回切的，前后文案字数尽量接近，或只用图标和颜色表达状态。版式允许时，把宽度会变的按钮放在控件组末尾，朝空的一侧伸缩。

官方 Prompt 的默认：忙碌时的宽度按按下那一刻测到的值锁定，高度也保持；文案长度真正改了（Follow / Following、Save / Saved、Show more / Show less）时，量好新文案，用约 **240ms** 的 ease-out 把宽度过渡过去，新旧标签交叉淡入淡出；减弱动画时立刻切换，不要这段过渡。

### 表单提示

介绍帖：提示与报错共用输入框下方的同一行，并始终保留这一行的高度，出错时在原位替换文案。

作者站点补充：提交时才把报错插到输入框下面，后面的字段和提交按钮会被整块往下推，而指针往往还停在按钮原来的位置。没有说明时也保留这一行空着；字数统计、密码强度条从一开始就占位。个别报错太长，就在预留空间里折行，或改用浮层气泡。随前序选项显隐的关联字段，展开时配合高度过渡，不要突然闪出来。

### 数字

介绍帖：价格、计数、进度百分比这类会变化的数字，使用等宽数字（`tabular-nums`）；位数可能变化时，预留最长数值的宽度并右对齐。

作者站点补充：多数比例字体里，「1」明显窄于「8」。演示里导入进度从 4% 走到 100% 时，右边的「取消」会在指针下面左右晃。需要纵向对比的表格数字列同样应该等宽。消息角标从个位数到「99+」保持统一尺寸。更多中西文与数字排版细节，站点指向系列 007；本分支基于 main，该条尚未合入，作者站点有同一条。

官方 Prompt 的默认：所有会变的数字，以及数字列，都设 `font-variant-numeric: tabular-nums`。位数可能增减时（9% 到 10%、99+ 角标、价格），盒子用最长值的 `ch` 做 `min-width`，后面还有必须不动的内容时右对齐。

### 标签与导航

介绍帖：选中态不应改变元素的宽度。文字加粗时按加粗后的宽度预留空间，或改用颜色、背景、下划线表示选中。

作者站点补充：导航、筛选条、分段控件如果只靠加粗标记当前项，字一重、字宽跟着涨，后面的选项会被往后推，连刚点的那一项自己也会挪。悬停和聚焦同理，不要临时加会改变外部尺寸的边框或内边距，视觉反馈收在固有边界里。

官方 Prompt 的做法：每一项按加粗后的宽度占位，例如用 `inline-grid`，再用 `::after` 放入同一段文案、`font-weight: 700`、`height: 0`、隐藏溢出，把格子撑到粗体宽度；或者改用颜色、底块、下划线，或可变字体的 grade，这些都不改字宽。悬停和聚焦用 `outline`、`box-shadow`，或一条始终在、只是平时透明的边框，不要靠临时加边框或 padding 撑大。

### 其他常见的布局偏移

介绍帖也提到：滚动条出现、网页字体替换、顶部插入横幅，同样会造成布局偏移，并写进了 Prompt。作者站点把这几条写具体，还补了骨架屏失配和预期内的结构位移：

- **滚动条显隐。** 在常驻显示滚动条的系统上，内容变长出现滚动条，或弹窗锁住背景滚动时，整页会横移一个滚动条的宽度。框架上先留出滚动条的位置，锁滚动时也保持原来的边距。官方 Prompt：滚动容器（页面则是 `html`）使用 `scrollbar-gutter: stable`；弹窗锁滚动时保留这条 gutter，页面不要左右挪。
- **网页字体替换。** 自定义字体还没到、先用系统字体排版时，两者字宽和行高往往不同，字体一换整段会重新折行。尽量让回退字体的字号和行高贴近目标字体，或把迟到的字体留到下次访问再生效，避免读到一半版面重排。官方 Prompt：用 `@font-face` 的 `size-adjust`、`ascent-override`、`descent-override`、`line-gap-override`（或框架已有的字体工具）去贴合；预加载主要字体；迟到的字体不值得换一次版时，用 `font-display: optional`。
- **顶部横幅插入。** Cookie 声明、系统公告、「有新内容」如果直接插进页顶，会把正在读的正文整块下推。改为浮在内容上方、从首屏起就留好位置，或只出现在当前视口以外。列表在阅读过程中加载新内容时，要锚定当前阅读位置。官方 Prompt 还写：吸顶栏保持同一高度；如果滚动时会收矮，正文不要跟着被推。新列表项加在末尾，或放在「显示新内容」后面；用 `overflow-anchor`，或把滚动锚在正在看的那一项上。空状态占的空间，大约等于之后要换成的内容。服务端渲染的结果，要和客户端第一次渲染对得上。
- **骨架屏尺寸失配。** 骨架的行高、图片比例和条目数量要和真实内容对齐，数据就位时才不会再跳一次。等待状态的选型，站点指向系列 017；本分支基于 main，该条尚未合入，作者站点有同一条。官方 Prompt：骨架和占位用项目里组件自己的加载态，尺寸对上即将替换它们的内容。
- **预期内的结构位移。** 手风琴展开、列表增删、多条 Toast 堆叠时，周围本来就该让位；给这段位移加平滑过渡（高度、网格行或 transform），并用项目已有的动效 token，不要瞬间跳。

官方 Prompt 还有几条总规则：除了文案会变的控件（上面的按钮例外），每个元素的空间按它最大的状态来定，而不是按它第一次出现的状态；只有打算改尺寸时才改，而且要带动画；出现或移动优先用 transform 和透明度，它们不会推开别人；不要在文档流里把元素从 `display: none` 直接切到显示，却不预留位置；检查文案时看最长的译文，不只看自己写的那一门语言。

### 诊断表

改代码之前交一张表，一行一处跳动（来自官方 Prompt）：

| 位置 | 组件 | 由什么触发 | 谁在动、动了多少 | 对应做法 | 改共享组件还是只改这一屏 |

共享改动（改了哪个组件、样式或 token）和单页改动分开列，并说明每项共享改动还会在别处修好什么。问要改哪几行，只改点头的那些。

### 改完怎么验

这些来自官方 Prompt。

- 把网络限到 Slow 4G、再限制 CPU，重载每个主要页面：图片、嵌入、字体或数据到达时，下面的内容不要动。
- 走一遍所有 Tab 栏、筛选和导航：换选或悬停时，旁边的项不要挪。
- 盯住会更新的数字：旁边的东西不要动，包括位数增加的时候。
- 按下每个会改变文案的控件：忙碌时宽度不变；文案长度变了，邻居是滑过去的，不是跳过去的。
- 表单提交一次报错、一次成功：下面的内容留在原地。
- 打开和关闭弹窗、菜单：页面不要左右挪。
- 试最长的译文，以及窄的手机宽度。
- 每个页面的 CLS 低于 **0.1**。CLS 不计点击或按键后 **0.5 秒**内的位移，所以按下去变宽的按钮、提交后出现的报错、选中后变宽的 Tab，它都不会算，但这些仍会把指针下的东西带走。这些要用 Rendering > Layout shift regions（主要流程不应闪）再逐项用眼睛看。

## 实现要点（示例实现，非原帖代码）

下面把官方 Prompt 里的默认值收成常量，并给出媒体占位、按钮锁宽、表单留行、等宽数字和 Tab 预留粗体宽度的示例。这是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有对应组件时，把这些行为并进现有实现。

```ts
export const LAYOUT_SHIFT = {
  /** 文案长度真正改变后的宽度过渡；减弱动画时立刻切换 */
  labelWidthEaseMs: 240,
} as const;
```

```css
/* 媒体：加载前就占住比例，内容在框里覆盖 */
.media-frame {
  position: relative;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}
.media-frame > img,
.media-frame > video {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* 数字：等宽，并按最长位数留宽、右对齐 */
.tabular {
  font-variant-numeric: tabular-nums;
  min-width: 8ch; /* 按产品里会出现的最长值改 */
  text-align: right;
}

/* 表单：始终留一行给说明 / 报错 */
.field-message {
  min-height: 1lh;
}

/* Tab：用隐藏的粗体副本把格子撑到选中时的宽度 */
.tab {
  display: inline-grid;
  justify-items: center;
}
.tab::after {
  content: attr(data-label);
  font-weight: 700;
  height: 0;
  visibility: hidden;
  overflow: hidden;
  pointer-events: none;
}

/* 悬停 / 聚焦不要临时加边框撑大；滚动条约一下位置 */
.hit {
  border: 1px solid transparent;
}
.hit:hover,
.hit:focus-visible {
  border-color: currentColor;
}
html {
  scrollbar-gutter: stable;
}
```

```ts
/** 进入忙碌态时锁住按下瞬间的宽度，只换中央的加载指示。 */
export function lockControlWidth(el: HTMLElement): void {
  el.style.width = `${el.getBoundingClientRect().width}px`;
}

/** 结果文案长度不同时，过渡到新宽度；减弱动画则立刻改。 */
export async function releaseControlWidth(
  el: HTMLElement,
  nextLabel: string,
  reducedMotion: boolean,
): Promise<void> {
  const current = el.getBoundingClientRect().width;
  el.style.width = "auto";
  const previousText = el.textContent;
  el.textContent = nextLabel;
  const next = el.getBoundingClientRect().width;
  el.textContent = previousText ?? nextLabel;
  el.style.width = `${current}px`;

  if (reducedMotion || Math.abs(next - current) < 0.5) {
    el.style.width = `${next}px`;
    el.textContent = nextLabel;
    return;
  }

  el.style.transition = `width ${LAYOUT_SHIFT.labelWidthEaseMs}ms ease-out`;
  el.style.width = `${next}px`;
  await new Promise((resolve) => setTimeout(resolve, LAYOUT_SHIFT.labelWidthEaseMs));
  el.textContent = nextLabel;
}
```

`lockControlWidth` / `releaseControlWidth` 只是把「先锁实测宽度、再按约 240ms ease-out 过渡」写成可运行的例子，项目里应并进现有按钮组件，并配上官方 Prompt 要求的标签交叉淡入淡出。

## 可直接用的 Prompt（精简版）

> Remove layout shift from my product: any place where something already on screen moves after it has appeared, because a neighbour changed size, something was inserted, or a font or style arrived late. An element should take the same room in every state it can be in; changes happen inside that room. Where size really must change, ease to the new size instead of jumping. Diagnose first, and change only the rows I approve. Work in my existing components, styles and tokens. Do not add a dependency, a skeleton system or a layout-shift monitor unless I ask. Do not change how anything looks once it has settled.
>
> Find what changes size or appears after first paint, and what moves because of it: media and embeds; lists, cards, skeletons and empty states; web fonts and translations; updating numbers; buttons and tabs whose label or weight changes; form hints and errors; banners and sticky headers; scrollbars and scroll locking. In the browser, record the main flows with DevTools (Performance > Layout shifts, Rendering > Layout shift regions) and note the worst jumps and the page CLS.
>
> Use the reference file for the four principles and the default fixes: reserve size or aspect-ratio for media and fade content in over a placeholder; lock a busy button to the width measured at the press and show only a centred spinner, then ease about 240ms ease-out to a new label width (instantly if reduced motion)—do not pre-size to the longest label; keep a permanent line under fields for hints and errors; tabular-nums, with min-width in ch and right alignment when digits can grow; reserve the bold width of tabs or mark selection without changing width; match skeletons to the real content; float or pre-reserve inserted banners; match fallback fonts with size-adjust / metric overrides, or font-display: optional; scrollbar-gutter: stable, including when a dialog locks scroll; animate intentional movement (accordions, list inserts, toasts) on my motion tokens. Size from the largest state, except controls whose label changes. Prefer transform and opacity. Do not toggle display: none in flow without reserved room. Check the longest translation.
>
> Before changing anything, give me one table, one row per jump: Where, Component, Triggered by, What moves and how far, Fix, Shared or local. List shared component or token changes separately, and say what else each one also fixes. Ask which rows to change. Afterwards, run the checks in the reference file (Slow 4G, tab and number updates, busy buttons, form errors, dialog scroll lock, long translations, CLS under 0.1, plus the post-input shifts CLS ignores).

上面是改写，不是原文。完整 Prompt 见[作者回复](https://x.com/Kubai087/status/2128294096821481956)和[作者站点](https://vibedesign.tips/zh/028-layout-shift/)。

## 常见错误

- 图片、视频、嵌入或图表没有预先占住尺寸或比例，资源到达后把下面的内容撑开。
- 头像或 Logo 在图片和回退态（图标、首字母）之间尺寸不一致。
- 按钮按最长文案预留宽度，短文案两侧空一截。
- 加载态没有锁住点击瞬间的宽度，spinner 和「…」把按钮拉宽，旁边的控件跟着跳。
- 文案长度真正变了，却瞬间改宽，或没有交叉淡入淡出。
- 校验报错临时插进输入框下面，把提交按钮从指针下推走；说明行时有时无。
- 动态数字没用 `tabular-nums`，或位数增加时没有按最长值留宽、右对齐，旁边的按钮左右晃。
- 角标从 9 变成 10 或「99+」时改了尺寸。
- Tab、筛选或导航靠加粗表示选中，却没有按粗体宽度占位，选项本身也会挪。
- 悬停或聚焦临时加边框、padding，把相邻项挤开。
- 滚动条出现或弹窗锁滚动时，整页横移一个滚动条的宽度。
- 网页字体替换时行宽和换行都变了，正在读的段落重排。
- Cookie 条、公告或「有新内容」从页顶插入，把正文整块下推；信息流加载时阅读位置没锚住。
- 骨架屏的行高、比例或条数和真实内容对不上，数据就位后再跳一次。
- 手风琴、列表增删、Toast 堆叠时周围瞬间跳开，而不是平滑让位。
- 在文档流里用 `display: none` 切换显隐，却不预留位置。
- 只按自己写的语言检查，没看更长的译文。
- 只看 CLS 低于 0.1，没检查点击或提交后 0.5 秒内、CLS 不算、但仍会带走指针下目标的位移。
- 另做一页演示，或还没对诊断表点头就开始改代码；落定后的外观也被一起改掉了。
- 把只在约 56 秒演示视频里出现的细节写成规则。
- 把介绍帖的原则、站点的展开和 Prompt 的默认混成一套新数，或补一条来源里没有的换算。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2128290620401697210 （2026-12-03 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-02）
- Prompt 回复：https://x.com/Kubai087/status/2128294096821481956 （2026-12-03 01:03:49 UTC）
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/028-layout-shift/
- 英文页同一条：https://vibedesign.tips/028-layout-shift/ （标题 Removing layout shift from the interface）
- 站点正文提到的系列 007、017、024，本分支基于 main，这些条尚未合入
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 56 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `LAYOUT_SHIFT` / `lockControlWidth` / `releaseControlWidth` 写法和 CSS 片段，以及把 Prompt 默认值收成常量，是本仓库整理 / 示例实现。
