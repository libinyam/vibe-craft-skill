# 036 · 侧边栏该用哪种样式？
**Three sidebar styles and how they adapt to mobile**

> 分类：布局 Layout · 原帖：[2026-12-22](https://x.com/Kubai087/status/2135538377545900439) · Prompt：[作者回复](https://x.com/Kubai087/status/2135545611240006143) · 演示：[作者站点](https://vibedesign.tips/zh/036-sidebar-styles/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖先定三种桌面样式的层级，再写移动端，并点出折叠按钮、同心圆角、第二栏宽度不够先折叠这三处细节。站点把边距、折叠、第二栏、状态和可访问性写具体了。Prompt 里的宽度、时长、曲线和色值会另行标明是演示默认。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-23 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-22。Prompt 回复为 2026-12-23 01:18:44 UTC。介绍帖附约 42 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[侧边栏的 3 种样式与移动端适配](https://vibedesign.tips/zh/036-sidebar-styles/)」，英文页题为 [Three sidebar styles and how they adapt to mobile](https://vibedesign.tips/036-sidebar-styles/)。本文中文标题用介绍帖，英文标题用英文页标题。站点路径 slug 是 `036-sidebar-styles`。技能页中文题是「侧边栏的 3 种样式改造」，和介绍帖、中文页都不一样。没有英文原帖。站点正文还指向系列 004、023、028、033。004 已在 main；023、028、033 尚未合入，下文不搬它们的正文。回复帖与作者站点、技能页上的 Prompt 是同一则。站点 markdown 把本条记为 published 2026-12-23；本仓库日期仍按介绍帖的 America/Los_Angeles 日期。

## 原理

侧边栏先回答一件事：它和页面谁在上面。这一层关系定下来，表面、边缘、怎么折、第二栏怎么开，都跟着走。桌面端常见三种：

1. **分割 Divided**：侧边栏和页面在同一层，中间一条细线。适合订单、表格、控制台、收件箱、代码编辑器这类要整屏横着读的密集界面。折叠后收成一列图标，图标停在原位，省出的宽度给页面。
2. **悬浮 Floating**：侧边栏叠在页面上。适合画布、地图、流程编辑器、图像编辑器这类铺满窗口、要拖或缩放的产品。表格、表单、正文不要用，否则会盖住最左侧内容。折叠后收成左上角标题条，留下标志、当前打开的名称和折叠按钮；后面的页面不移动、不缩放、不重新居中。
3. **内嵌 Inset**：页面是卡片，压在侧边栏的底色上。适合同时看列表和详情，例如内容管理后台、文档配对话、看板配运行记录。折叠时页面卡片向左滑过侧边栏并贴近窗口边缘，侧边栏留在原处淡出。介绍帖还写了：打开详情时唤起右侧卡片，或分屏容器，与原页面平行。

两种都合适时，选分割，它占的空间最少。一个产品通常只用一种；只有产品里嵌了铺满窗口的画布或编辑器时，才在那一页单独用悬浮。选哪一种，看多数页面装的是什么，不看口味。

窄屏上三种都无法和页面并排。侧边栏默认藏起来，按入口数量换成底部标签栏、抽屉或全屏菜单。

这是改产品里已经有的侧边栏。导航项、顺序、名称、图标和路由保持不动。沿用现有组件、颜色、字体和 token。没问过就不要加依赖，也不要另做一页演示。共享布局改一次，不要逐页各改一套。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。下面的尺寸、时长和色值，凡标明来自 Prompt 的，都是演示默认：产品已有间距或圆角阶梯时，取最近一档，并保住它们之间的关系。

### 先看产品

这些来自官方 Prompt。站点的「交给 AI」是同一段要求的概述。站点点名可以把 Prompt 交给 Claude Code、Codex、Cursor、WorkBuddy 等工具。

动手之前，找出装着侧边栏的布局、里面的每一页，以及每页是画布、表格、表单、文档、仪表盘，还是列表加详情。记下现在怎么折、折叠按钮在哪、折叠时页面做什么、刷新后状态还在不在、详情怎么打开、手机上现在怎么处理。

用几行说清：现在是什么样、建议三种里的哪一种以及为什么、按第 8 节检查项找到的问题。然后一次问一件事，并标出推荐答案：

1. 用三种里的哪一种。
2. 折叠后留下什么：图标、标题条，或什么都不留。
3. 修哪些问题。

只改用户同意的部分。

### 三种样式怎么选

| 样式 | 谁在上面 | 适合 | 折叠后 |
|---|---|---|---|
| 分割 Divided | 同层 | 订单、表格、控制台、收件箱、代码编辑器等要整屏横读的密集界面 | 一列图标，图标停在原位 |
| 悬浮 Floating | 侧边栏在上 | 画布、地图、流程编辑器、图像编辑器等铺满窗口、要拖或缩放的界面 | 左上角标题条；页面不动 |
| 内嵌 Inset | 页面在上 | 列表加详情、文档配对话、看板配运行记录 | 页面卡片滑过侧边栏，侧边栏原地淡出 |

介绍帖、站点和 Prompt 在这张表上是对齐的。演示里分割对应陶瓷工作室订单表，悬浮对应邮件流程画布，内嵌对应播客节目列表和单集详情。这些是演示场景，不是每类产品的定额。

### 边距、圆角与分隔

介绍帖只写了：边角元素到两边距离相等，内圆角 = 外圆角 − 间距。其余细则来自站点和 Prompt。

- **统一控件高度。** 导航行、按钮、输入框和产品标志同一高度，图标同一规格。侧边栏和页面顶栏落在同一套网格上；折成图标栏时，每一项正好是一个方正的图标位。Prompt 的演示默认是侧边栏宽 **240px**，行、按钮、输入框和标志都是 **36px** 高，图标 **18px**。
- **同心圆角。** 贴在角上的元素到两条边的距离相等，内圆角按外圆角减去间距。站点把递进圆角和连续曲率指向系列 004，004 在本仓库。Prompt 给了演示默认：窗口圆角 **28**；间距 **16px** 时，行或按钮取 **12**。内嵌：页面离窗口 **8px** 时页面圆角 **20**，页面里再内缩 **8px** 的按钮取 **12**。悬浮：面板离窗口 **12px** 时面板圆角 **16**，面板里再内缩 **8px** 的行取 **8**。算出来低于 **4px** 时用 **4px**。内嵌时，两张卡片之间的间距等于卡片到窗口边缘的间距；Prompt 写的是 **8px**。
- **只用一种分隔。** 一条细线，或一档底色差，二选一。不要把描边、底色和投影叠在一起。站点把分隔强度指向系列 033。033 不在本分支，这里不展开。分割：左右同一底色，只靠细线分开；Prompt 写细线是 **1px**。内嵌：浅灰底配白色卡片。悬浮：只有下方画布和面板颜色接近时，才加一层很淡的投影。Prompt 写：侧边栏下面不要投影，也不要边框和底色一起用。
- **独立滚动。** 侧边栏自己滚。标志和折叠按钮钉在顶部，账号信息钉在底部。

### 折叠时哪些不该动

介绍帖写了：折叠按钮始终是同一个，并保持在同一条水平线上。其余细则来自站点和 Prompt。

- **分割。** 折成图标栏时，每个图标的横向和纵向位置都不动。站点与 Prompt 都写：图标栏宽度等于图标中心到窗口边缘距离的两倍。Prompt 的演示默认是中心距边缘 **34px**，栏宽 **68px**。分组标题淡出，但保留原来的高度。折好之后，悬停或键盘聚焦图标时显示完整名称；数字角标收成圆点；嵌套分组在图标栏旁边展开。
- **悬浮。** 收成左上角标题条后，原先被挡住的区域直接露出来。页面不移动、不缩放、不重新居中。标题条留下标志、当前打开的名称和折叠按钮。
- **内嵌。** 页面卡片向左滑过侧边栏，贴近窗口边缘。侧边栏留在原处淡出。Prompt 写滑到离窗口 **8px**。站点只写「贴近窗口边缘」，没有这个数。
- **折叠按钮。** 展开和收起共用同一个按钮，始终在同一条水平线上，只沿横向滑到新位置，不要在另一处重画。这样视线跟得上，键盘焦点也还在这个按钮上。
- **动效。** 先快后缓。收起时文字先淡出，展开时文字后淡入。中途再点一次，从当前位置折返。全程侧边栏文字不要折行或被挤扁；主页面尽量稳住。站点把布局跳动指向系列 028。028 不在本分支。Prompt 的演示默认：时长 **560–600ms**，曲线 `cubic-bezier(0.32, 0.72, 0, 1)`。侧边栏内容保持完整宽度，放进裁切盒里，标签才不会换行。页面很重（图表、长表）时，按最终宽度排一次，不要每一帧都重排。

### 打开第二栏时怎么分配宽度

介绍帖只写了：打开第二栏宽度不够时，先自动折叠侧边栏，避免挤压主内容。其余细则来自站点和 Prompt。介绍帖在内嵌那一条里写了打开详情时唤起右侧卡片或分屏容器。

- **延续当前层级。** 分割：右侧再加一条细线，分出第三栏。悬浮：窗口另一侧再浮出一块面板。内嵌：右侧再开一张卡片或分屏容器，和原页面平行，间距与外边距一致。
- **先折叠，再覆盖。** 打开第二栏后，如果主页面会被压得过窄，就在同一次动作里自动折叠侧边栏。折完仍放不下，第二栏改为盖在页面上，不再挤主内容。打开详情的那一行保持选中。主页面变窄时，先藏次要列，不要把内容从中间截断。Prompt 的演示默认：第二栏宽 **288–328px**；主页面低于大约 **560px** 时先折侧边栏。
- **自动折叠和手动折叠分开记。** 因为打开第二栏而自动折上的，关掉第二栏后恢复展开。用户自己折上的，继续保持折叠。

### 手机上换一种导航

介绍帖：侧边栏默认隐藏。入口少时用占大部分宽度的抽屉；入口多时用全屏菜单，页面右滑露出下层菜单。只有几个高频主入口时，优先用底部标签栏。站点补了：行高留足触控空间、避开系统安全区、点选后自动收起、不要加和系统返回手势抢的边缘滑动。站点把移动端细节指向系列 023。023 不在本分支。

| 方式 | 什么时候用 | 表现 |
|---|---|---|
| 底部标签栏 | 只有几个经常来回切的主入口 | 直接代替侧边栏。站点写明演示没有单独画这一档，符合条件时仍应优先用 |
| 抽屉 | 入口较少、层级扁平 | 占屏幕大部分宽度，叠在变暗的页面上；右侧留一窄条原页面，轻点即可关闭 |
| 全屏菜单 | 入口较多，或带搜索和分组 | 菜单在页面下方。打开时页面向右滑开，下方菜单放大显现；顶部标志和按钮位置不变，菜单按钮在原处变成关闭 |

Prompt 的演示默认，站点正文没有这些数：窄屏大约 **768px** 以下；抽屉最多大约七个链接，宽度为屏幕的 **84%** 且不超过 **360px**；全屏菜单 **680ms**，同一条曲线，菜单从 **0.72** 放到 **1**；行高 **44px**。系统返回手势先关掉菜单。

### 状态与可访问性

这些来自站点和 Prompt。介绍帖没有单独写这一节。

- **记住折叠状态。** 记下用户上一次的选择。重新打开或刷新时，第一帧就是那个状态，不要先展开再收起，加载时也不要播折叠动画。窗口变窄时自动折叠；回到宽屏后，回到用户原来的选择。
- **快捷键和提示。** 折叠配一个快捷键，写在按钮提示里。先确认产品里没有占用。Prompt 点名：`Cmd/Ctrl+B` 在文本编辑器里是加粗，不要用它。折成图标栏后，每个图标在悬停或键盘聚焦时都要显示名称。
- **键盘和读屏。** 当前页、折叠状态、折起来后藏掉的文字，键盘和读屏都要能读到。Prompt 写：侧边栏是带名称的 `nav` 地标；当前页 `aria-current="page"`；折叠按钮 `aria-expanded`。手机上的抽屉或全屏菜单打开后，焦点锁在菜单里，背后页面不能滚、也不能点到；Esc 关闭；关掉后焦点回到触发按钮。
- **减弱动效和阅读方向。** 系统打开减弱动态效果时，去掉滑动和缩放，改成短的淡入淡出。Prompt 给的淡化时长是 **150ms**。从右向左的语言里，侧边栏、第二栏和动效方向整体镜像。

### 外观（仅供参考）

这些只在 Prompt 第 7 节。Prompt 自己写了：不是必须，第 8 节也不检查。产品已有稳定外观就沿用；没有外观、或现在读起来费劲时，再用这些，并改成项目自己的 token。外观改动和结构改动分开列。

- 文字：行 **14px / 500**；分组标题 **12px / 500**；产品名 **16px / 600**；计数 **12px / 600**。标签在图标后 **9px**。图标用同一套线、同一线宽。
- 三级灰：当前页和产品名最深；其余行浅一档，图标同色；分组标题和提示最浅，对比度仍不低于 **4.5:1**。
- 行与行之间不留缝。分组标题占 **32–36px**，组与组之间就靠这一段，中间不画线。
- 当前页只用一种信号。悬浮：品牌色的浅底加深色字。分割：浅中性底（白底上的 `#efeff3`）加深色字。内嵌：灰底上的白行加品牌色字。不要侧边色条，也不要加粗。
- 表面彼此接近。悬浮：白面板、**1px** 线 `#dfe1ea`，画布略深 `#f8f9fc`。分割：两边都是白，线 `#e8e8ee`。内嵌：底 `#f3f3f7`，页面白，线 `#e3e3ea`。
- 计数：高 **20px**，圆角 **6**，靠行的右端，中性色；只有需要注意的才上色。
- 账号：底部 **36px** 圆头像，名字在上、角色在下，左缘和行对齐。
- Prompt 写明这些不在演示里，要靠眼睛判断：悬停大约是当前页底色的一半强度；键盘焦点是行内 **2px** 环；深色模式下，上面那一层更亮。

### 做完核对

这些是 Prompt 第 8 节的检查项。在表格、表单和最密的那一页上，分别用 **1440**、**1024**、**390px** 宽看：

- 用键盘快速折、开十次：分割时图标不动，悬浮时页面不动，标签不换行，按钮还在原来那条水平线上。
- 折着刷新：没有闪一下。
- 侧边栏开着时打开详情：主页面至少大约 **560px** 宽，否则被盖住，不能被挤扁。
- 圆角：按第 2 节量每一处间距和圆角。
- 只用键盘、读屏、减弱动效、浅色和深色、最长的一项名称、长到要滚动的列表，都看过。

最后给一张表：哪里不对、改了什么、改在哪。没动的地方写明原因。

## 实现要点（示例实现，非原帖代码）

下面把来源已经写明的关系收成常量和样式。函数和选择器是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有侧边栏时，把行为并进现有布局。`560ms` 取 Prompt 给出的 **560–600ms** 区间下限；减弱动效的曲线来源没有指定，示例用了 `linear`。

```ts
/** 官方 Prompt 的演示默认。对象本身是本仓库整理。 */
export const SIDEBAR = {
  width: 240,
  control: 36,
  icon: 18,
  iconCenterFromEdge: 34,
  railWidth: 68, // 2 × 34
  foldMs: 560,
  foldEase: 'cubic-bezier(0.32, 0.72, 0, 1)',
  secondPaneMin: 288,
  secondPaneMax: 328,
  pageMin: 560,
  phoneMax: 768,
  drawerRatio: 0.84,
  drawerMax: 360,
  phoneRow: 44,
  menuMs: 680,
  menuFromScale: 0.72,
  reducedFadeMs: 150,
} as const;

type FoldReason = 'user' | 'auto' | 'narrow';

/**
 * 示例：分开记用户折叠、第二栏自动折叠、窄屏自动折叠。
 * 来源要求：产品为第二栏折上的，关掉第二栏后恢复；用户折上的保持折叠。
 * 窗口变窄时折上，回到宽屏后回到用户原来的选择。
 */
export function nextSidebarOpen(opts: {
  userOpen: boolean;
  secondPaneOpen: boolean;
  viewportNarrow: boolean;
  pageWouldBeNarrow: boolean;
}): boolean {
  if (opts.viewportNarrow) return false;
  if (opts.secondPaneOpen && opts.pageWouldBeNarrow) return false;
  return opts.userOpen;
}

export function persistUserFold(userOpen: boolean) {
  try {
    localStorage.setItem('sidebar-user-open', userOpen ? '1' : '0');
  } catch {
    /* 示例：存储不可用时只保留本次会话 */
  }
}

export function readUserFold(): boolean | null {
  try {
    const raw = localStorage.getItem('sidebar-user-open');
    if (raw === null) return null;
    return raw === '1';
  } catch {
    return null;
  }
}
```

```css
/* 示例：三种样式的层级。色值若产品已有 token，用项目自己的。 */
.app { display: grid; min-height: 100dvh; }
.sidebar { overflow: auto; }
.sidebar-top, .sidebar-bottom { position: sticky; }
.sidebar-top { top: 0; }
.sidebar-bottom { bottom: 0; }

.app[data-style="divided"] { grid-template-columns: var(--sidebar-w, 240px) minmax(0, 1fr); }
.app[data-style="divided"] .sidebar { border-inline-end: 1px solid var(--hairline); }
.app[data-style="divided"].is-folded { grid-template-columns: var(--rail-w, 68px) minmax(0, 1fr); }

.app[data-style="floating"] { grid-template-columns: minmax(0, 1fr); }
.app[data-style="floating"] .sidebar {
  position: absolute;
  inset-block: 12px;
  inset-inline-start: 12px;
  width: var(--sidebar-w, 240px);
}

.app[data-style="inset"] { background: var(--sidebar-ground); }
.app[data-style="inset"] .page {
  margin: 8px;
  border-radius: 20px; /* 演示默认：窗口 28、间距 8 → 20；低于 4 时用 4 */
}

/* 示例：内容保持完整宽度，外层裁切，标签才不会在折叠中途换行。 */
.sidebar-clip { overflow: hidden; }
.sidebar-inner { width: var(--sidebar-w, 240px); }

.fold-btn { height: var(--control, 36px); }

@media (prefers-reduced-motion: reduce) {
  .sidebar, .page, .fold-btn, .mobile-menu {
    transition: opacity 150ms linear; /* 150ms 是 Prompt 的淡化默认；曲线来源未指定 */
    transform: none;
  }
}

/* 示例：第一帧就按记住的状态画，避免先展开再收起。具体脚本由调用方在首屏前写入 data-folded。 */
html[data-sidebar-folded="true"] .app[data-style="divided"] {
  grid-template-columns: var(--rail-w, 68px) minmax(0, 1fr);
}
```

用法要点：折叠按钮做成同一个 DOM 节点，只改它的横向位置。图标栏上的名称用提示文字，同时留给读屏。第二栏打开时先算主页面还剩多宽，不够就走 `nextSidebarOpen`，仍不够再改成覆盖。窄屏按入口数量在标签栏、抽屉、全屏菜单里选一种，不要把桌面侧边栏硬塞进手机宽度。

## 可直接用的 Prompt（精简版）

> Rework the sidebar already in this product. First decide which layer is on top: the sidebar, the page, or neither. That choice sets Divided (same level, one hairline), Floating (sidebar over the page), or Inset (the page is a card on the sidebar ground). Judge by what most pages hold. If two styles fit, take Divided. Keep one style for the product; a full-window canvas or editor inside it may use Floating on that page alone. Keep navigation items, order, names, icons and routes. Use the existing components, colours, fonts and tokens. Do not add a dependency unless I ask. Change the shared layout once. Look first, report the current fold, second pane, radii and phone behaviour, then ask which style, what folding leaves, and which faults to fix. Change only what I approve. Values below are demo defaults; if this product has a spacing or radius scale, use the nearest step and keep the relations.
>
> Divided fits tables, consoles, inboxes and code. Floating fits a canvas, map, flow or image editor, and must not cover the first column of a table, form or prose. Inset fits a list with a detail. Rows, buttons, fields and the logo share one height and one icon size. Corner pieces keep equal distance to both edges; inner radius = outer radius − gap, and never below 4. Inset keeps the gap between cards equal to the gap from a card to the window. Separate with one hairline or one fill change, not border plus fill plus shadow. A Floating panel gets a soft shadow only when the canvas under it is the same colour. The sidebar scrolls on its own; logo and fold button stay at the top, account at the bottom.
>
> Divided folds to an icon rail whose width is twice the distance from the window edge to an icon centre, so icons do not move; group titles fade but keep their height. Floating folds to a title bar with logo, open name and fold button; the page does not move, resize or re-centre. Inset folds by the page card sliding over the sidebar toward the window edge; the sidebar stays and fades. The fold button is one element on one horizontal line and only slides sideways. Fold motion starts fast and settles slowly; labels fade out first when folding and in later when opening; a second click reverses from the current position. Labels must not wrap. On the rail, hover and keyboard focus show the name, a count becomes a dot, and a nested group opens beside the rail.
>
> A second pane follows the same hierarchy: a third column, a second floating panel, or a second card. If the page would become too narrow, fold the sidebar in the same motion; if it is still too narrow, cover the page instead of squeezing it. Keep the opening row selected, and hide lesser columns before cutting content. A sidebar the product folded for the pane comes back when the pane closes; a sidebar I folded stays folded.
>
> On a phone the sidebar is hidden by default. Prefer a bottom tab bar when there are only a few frequent destinations. Use a drawer over a dimmed page when there are few flat links. Use a full-screen menu under the page when there are many links, search or groups. Rows stay tall enough to tap, stay clear of safe areas, close after a choice, and do not add an edge swipe that fights the system back gesture.
>
> Remember the last fold and paint the first frame that way, with no flash. Narrow windows fold automatically and restore the user's choice when they widen. Give fold a free shortcut and show it in the tooltip. Current page, folded state and hidden labels stay available to keyboard and screen readers. An open drawer or menu traps focus, locks background scroll, closes on Esc, and returns focus to its button. Reduced motion uses a short fade. Right-to-left languages mirror the sidebar, the second pane and the motion.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/036-sidebar-styles/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2135545611240006143 。

## 常见错误

- 不看页面内容，三种样式随手挑一种，或一个产品里每页换一种。两种都合适时没有选分割。
- 表格、表单、正文用了悬浮，最左侧一列被盖住。
- 分割样式左右底色不同，或细线之外又加了投影。内嵌样式给侧边栏自己描了一圈边。
- 描边、底色和投影叠在一起。悬浮面板在画布颜色已经分开时仍加了投影。
- 导航行、按钮、输入框和标志高度不一致，折成图标栏后对不齐。
- 贴角元素到两边距离不等，或内圆角没有按外圆角减间距。内嵌时卡片间距和窗口边距不一致。
- 分割折成图标栏后图标左右或上下挪了位置。分组标题淡出时高度也收掉了。
- 悬浮折叠后页面跟着移动、缩放或重新居中。
- 内嵌折叠时侧边栏自己滑走，而不是页面卡片滑过去。
- 展开和收起各画一颗折叠按钮，或不在同一条水平线上。
- 折叠过程中标签换行或被挤扁。中途再点一次，动画从头重播。
- 打开第二栏后主页面被挤得很窄，没有先折侧边栏，也没有改成覆盖。
- 关掉第二栏后，把用户自己折上的侧边栏也展开了；或产品为第二栏自动折上的，关掉后没有恢复。
- 打开详情的那一行没有保持选中。页面变窄时从中间截断内容，而不是先藏次要列。
- 手机上仍并排放桌面侧边栏。只有几个高频主入口时没有优先用底部标签栏。抽屉没有留出原页面窄条。全屏菜单打开后标志和按钮跟着跑。
- 加了和系统返回手势抢的边缘滑动。点选入口后菜单不关。
- 刷新时先展开再收起。窗口变窄自动折上后，回到宽屏没有回到用户原来的选择。
- 折叠快捷键用了 `Cmd/Ctrl+B`，或提示里没写出快捷键。图标栏上的名称悬停和键盘聚焦都看不到。
- 当前页、折叠状态或藏起来的文字，读屏读不到。抽屉或全屏菜单打开后焦点跑到背后页面，关掉后焦点没有回到按钮。
- 减弱动效时仍在滑动或缩放。从右向左时侧边栏和第二栏没有镜像。
- 把 Prompt 第 7 节的外观默认当成必须改的结构。产品已有稳定外观时仍整套换色。
- 把只在约 42 秒演示视频里的画面写成规则。
- 还没看现有布局、没等点头，就开始改。改了导航项、路由或文案。没问过就加了依赖，或另做一页演示。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2135538377545900439 （2026-12-23 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-22）
- Prompt 回复：https://x.com/Kubai087/status/2135545611240006143 （2026-12-23 01:18:44 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/036-sidebar-styles/
- 英文页同一条：https://vibedesign.tips/036-sidebar-styles/ （标题 Three sidebar styles and how they adapt to mobile）
- 站点上的技能页（同一则 Prompt；页面中文题为「侧边栏的 3 种样式改造」）：https://vibedesign.tips/skills/kubai-sidebar-styles/SKILL.md
- 站点正文提到的系列 004（同心圆角）在本仓库：`reference/shape/004-concentric-radius-superellipse.md`。023（移动端）、028（布局偏移）、033（分隔强度）本分支基于 main，尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 42 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `SIDEBAR`、`nextSidebarOpen`、折叠状态读写，以及三种样式、裁切、减弱动效和首屏状态的 CSS，是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
