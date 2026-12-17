# 032 · 滚动条的 6 个设计细节
**Six design details for scrollbars**

> 分类：交互 Interaction · 原帖：[2026-12-16](https://x.com/Kubai087/status/2133364050474016893) · Prompt：[作者回复](https://x.com/Kubai087/status/2133379998174388678) · 演示：[作者站点](https://vibedesign.tips/zh/032-scrollbars/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖列出 6 条，没有像素。站点把保留原生滚动、显示逻辑和两处导航写具体了，并在「其他场景」里写了分组长列表的位置气泡。Prompt 里的默认值、诊断步骤、高对比度、触屏、减弱动效和读屏会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-17 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-16。Prompt 回复为 2026-12-17 01:53:22 UTC。介绍帖附约 87 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[滚动条的 6 个设计细节](https://vibedesign.tips/zh/032-scrollbars/)」，英文页题为 [Six design details for scrollbars](https://vibedesign.tips/032-scrollbars/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。站点正文还指向系列 028、029；本分支基于 main，这两条尚未合入。回复帖与作者站点、技能页上的 Prompt 是同一则。

## 原理

作者平时不用原生滚动条，因为样子不好控。介绍帖把自定义的范围放在菜单、侧栏这类非整页的滚动区域。站点补了原因：系统设成始终显示、接上鼠标，或在多数 Windows 上，原生条大约占 15px，并带一条灰槽，每个这样的面板都少一截、多一条灰槽。

站点还写了两条走不通的路：直接改滚动条样式，在 macOS 上会退回占宽度的传统条，系统设置不再起作用；换成第三方滚动库，又容易丢掉触控板惯性、键盘滚动和页内查找。站点和 Prompt 的做法是：滚动仍交给浏览器，只藏起系统条，在上面自绘一根细的，显示时机跟浏览器实际画出的那种条走。

介绍帖的 6 条是 4 个基础做法加 2 个导航用法：

1. 显示跟系统设置。参照 macOS：鼠标时一直在，触控板时只在滚动时出现。其他系统也可以按这个思路兼容。
2. 细、淡，不占布局宽度。指针靠近边缘时变粗，并露出底槽；拖动时颜色再深。
3. 菜单这类小滚动容器里，滑块长度设上限（占轨道的一个比例），同时保留一个最短长度。介绍帖没有给出比例和最短是多少。
4. 可以横向滚的内容，横向条贴在当前可见区域的底部。
5. 在滚动条上标出搜索结果。悬停看上下文，点击跳过去。
6. 在滚动条上标出章节，或每一轮对话。交互和上一条一样。

位置气泡不在这 6 条里。站点把它放在「其他场景」：演示里的分组长列表，拖动时在滑块旁显示当前分组。Prompt 第 7 节写了同一件事。下面按站点的位置来写，并标明是站点与 Prompt，不是介绍帖的第 7 条。

这是改产品里已经有的滚动区域，先盘点、等确认，再做成一个共享的滚动区域组件。下面的数是演示里的默认，不是硬性指标。沿用现有组件、颜色和约定。没问过就不要加依赖或滚动库。

站点把滚动条造成的页面横向位移指向系列 028，把可滚动内容边缘的渐变遮罩指向系列 029。本分支基于 main，这两条尚未合入，作者站点有同一条。下文不搬它们的正文。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt，站点的「交给 AI」是同一段要求的概述。动手之前，找出每一处滚动区域：整页、侧栏和导航、列表、对话或文档、表格和其他宽内容、菜单、下拉、弹层、对话框、代码块、文本框。每一处记下它怎么滚、长不长、有没有分组、能不能搜、是不是横向很宽，以及系统设成「始终」和「滚动时」时现在的条长什么样。再找出已经写过的滚动条样式（`::-webkit-scrollbar`、`scrollbar-width`、`scrollbar-color`、某个库）、框架、颜色 token、暗色、减弱动效和高对比度。

每一处一行：在哪、现在显示什么、问题是什么、Prompt 第 1 到第 7 节（滑块、跟随系统、限制长度、横向条、搜索标记、刻度、位置气泡）里哪些用得上。问清楚改哪几处、用哪几节。只改点头的那些。

### 介绍帖的六条

介绍帖只有上面那 6 句，没有宽度、颜色、时长和比例。下面各节的数，来自作者站点、官方 Prompt，或两边都有。两边用词不一样的地方分开写，不合成一个来源里没有的句子。

### 一根不占宽度的条

系统条只隐藏，滚动行为留下：滚轮、触控板惯性、键盘、触摸、滚动锚定、页内查找。Prompt 写明不要用 transform 重做滚动，也不要把这件事和列表虚拟化混在一起。

| 项目 | 数值 | 来源 |
|---|---|---|
| 藏系统条 | `scrollbar-width: none`，旧 WebKit 用 `::-webkit-scrollbar { display: none }` | Prompt。并写明不要用 `::-webkit-scrollbar` 去画那根条 |
| 感应区 | 沿边缘 **16px**，里面是底槽和滑块，在内容外侧，不占布局宽度 | 站点与 Prompt |
| 滑块，平时 | 宽 **4px**，两端圆角；距边缘 **3px**，距轨道两端各 **3px**；墨色 **40%** | 4px 与圆角：站点与 Prompt。3px 和 40% 只在 Prompt。站点写「两端圆角」，Prompt 写 fully rounded |
| 指针进入感应区 | 滑块平滑加到 **8px**、墨色 **50%**，底下一条 **8px** 宽、墨色 **6%** 的底槽 | 加粗到 8px、露出浅底槽：站点与 Prompt。50%、底槽 8px / 6% 只在 Prompt |
| 拖动中 | 墨色 **60%** | Prompt。站点只写颜色再深一些 |
| 宽和颜色 | **150ms** | Prompt |
| 拖动 | 按比例滚动 | Prompt。站点只写可以拖 |
| 点击底槽空白 | 翻过大约一页：视口的 **90%**，大约 **260ms** 缓动 | 「平滑翻过一页」是站点的话。90% 和 260ms 只在 Prompt |
| 内容让开感应区 | 滚动内容右侧至少 **16px** 内边距，否则边缘的字和按钮点不中、选不中 | 站点与 Prompt |
| 菜单 / 弹层 | 列表靠条一侧留 **10px** 通道（`padding-right: 10px`），滑块落在通道中间：距行高亮 **6px**，距菜单外缘 **6px** | 站点与 Prompt。站点写的是下拉菜单和弹层；英文页作 dropdown menus and popovers |
| 无障碍 | 自绘条 `aria-hidden`，不进 Tab。焦点和滚动仍在原来的滚动元素上 | Prompt。站点在文末写了同一条，见「平台与无障碍」 |

「滚动时」模式下，滑块平时更淡。站点只说再淡一些。Prompt 把这种模式下的滑块墨色写成 **30%**。

滑块长度的默认（还没加上下面的上限）是：可视区域占全部内容的比例，乘以轨道，最短 **32px**。位置每一帧跟上滚动位置。长度因为内容或规则变了，才缓动：`len += (target - len) × (1 - e^(-14 dt))`。日常滚动只改位置。公式和「内容或规则」的用词在 Prompt；站点写「平滑缓动」和「只移动位置」，没有这条式子。`dt` 的单位 Prompt 没有写。

Prompt 同时写了滑块距轨道两端各 3px，以及长度 = 可视比例 × 轨道。没有写 3px 是先从轨道里扣除，还是画在算出来的长度之外。示例先从两端各留 3px，再在剩下的长度上算比例，并标明这是示例读法。

轨道短到「40% 的轨道」还不足 32px 时，上限和最短打架。Prompt 的检查项写滑块至多是轨道的 40%，没有处理这条冲突。示例在这种情况下让 40% 生效；另一种读法是保住 32px。不要把其中一种说成 Prompt 已经规定好了。

### 显示逻辑跟随系统

网页读不到系统设置本身，只能看浏览器现在画的是哪一种条。占宽度，就按「始终」；叠在内容上、宽度为 0，就按「滚动时」。Prompt 的测法：放一个 `overflow: scroll` 的探测元素，`offsetWidth - clientWidth > 0` 是传统条，「始终」；等于 0 是叠加条，「滚动时」。不要按平台名猜。

站点写接上或拔掉鼠标，或切换窗口之后，再测一次。Prompt 写在 resize 和窗口重新获得焦点时再测。两边的触发列表不一样。切换窗口和重新获得焦点是不是同一件事，两边没有写成同一句。实现时两套都列上，不要合成一个来源里没有的触发清单。

| 系统设置 | 系统条 | 自绘条 |
|---|---|---|
| 自动（随鼠标或触控板） | 鼠标时同「始终」，触控板时同「滚动时」 | 跟浏览器当前测到的那一种。Prompt 写明测量已经覆盖这一档 |
| 滚动时 | 叠在内容上，不占宽度，停下后隐藏 | 平时隐藏。滚动（不论谁造成的）、指针在感应区、拖动中，都显示。站点：停止 **0.8 秒**后淡出，没有写淡出本身多久。Prompt：这些活动里最后一次之后 **800ms** 开始淡出，淡出 **200ms**；平时 `opacity: 0`，但仍接收指针 |
| 始终 | 大约 **15px**，灰槽 | 一直显示，仍然细、淡，不占布局宽度 |

这套判断不限于 macOS。多数 Windows 浏览器测出来是传统条，细条就保持常显。Linux 看桌面和浏览器；Prompt 补了一句：GNOME 的叠加条，Firefox 会跟上，Chrome 通常不会。手机和平板测出来是叠加条，悬停规则见下面的触屏。跟浏览器的实际表现走，自绘条才能和同一浏览器里的其他网页一致，包括浏览器并不理会系统开关的时候。

### 小容器里限制滑块长度

内容只比容器高出一截时，滑块会占满轨道的大半。站点的例子是演示里的模型切换菜单只多出一个选项。介绍帖把这条放在菜单等小型滚动容器。站点写明：菜单、下拉列表（英文页作 selects）和其他小型滚动容器，最长不超过轨道的 **40%**，最短 **32px**。内容或规则让长度变化时，长度平滑过渡；日常滚动只移动位置。

Prompt 第 1 节先把最短 32px 写成一般滑块的下限。第 3 节写：内容只高出一截、滑块显得笨重时，长度上限是轨道的 40%，下限仍是 32px。第 3 节没有再写「仅限菜单」。检查项也是「只高出一截的视图，滑块至多 40%」。上限用在所有这种视图上，还是只用在小型容器上，两边没有写成同一句。问清楚再用。

### 横向条贴在可见区域底部

宽表格、代码块这类横向滚动，条如果留在区块最底下，表格比视口高时，要先纵向滚到底才够得着上面几行。

只要表格还有一部分在视野里，横向条就留在可见区域的底部。吸附时条压在行上，半透明滑块会透出底下的字。这时改成实心浅灰，加一圈和背景同色的细描边。指针移上、正在拖动，或表格滚到位、条不再吸附时，回到普通样式。站点写到这里。Prompt 补了做法：在纵向滚动区域里 `position: sticky; bottom: 2px`。压在内容上时，不透明浅灰，白底上是 `#d6d6d6`，再加 **2px** 与表面同色的环。

站点说边缘的渐变遮罩可以配合系列 029。本分支不展开 029。

### 在轨道上标出搜索结果

长对话里页内搜索往往只写「第 1 个，共 6 个」，看不出结果散在哪。打开搜索后，按位置在纵向轨道上标出每一个匹配，当前项用更深的高亮色。

| 项目 | 站点 | Prompt |
|---|---|---|
| 标记尺寸 | 悬停时略微拉宽 | **12 × 4px**，全圆角，高亮色，距边缘 **1px**；当前项用更深的高亮色；悬停宽 **16px**；周围 **5px** 可点 |
| 悬停卡片 | 立刻出现，给出该结果前后的文字，关键词高亮。落在表格等区块里时加小标签，例子是「表头」（英文页 Table header）。不要写「3 / 6」。相邻标记之间，卡片原地换内容 | 匹配前大约 **30** 个字符、后大约 **44** 个字符，在词边界截断，截断处加 `...`。标签例子 “Table header”。不要计数，也不要 “Match 3 of 6”。卡片几何见下一节 |
| 点击 | 平滑滚到该结果，停在便于阅读的位置，并更新搜索栏里的当前序号。中文页写「可视区域偏上」。英文页写 slightly above centre | 滚到视口高度的 **35%**，大约 **420ms**，并把它设成搜索栏里的当前项 |

35%、偏上、slightly above centre 没有被写成同一个落点。实现时选一种，并说明选的是哪句，不要折成一个来源里没有的位置。

### 在轨道上标出章节或每一轮

长对话十几轮之后，回看某一次提问或某张表，往往只能往上翻。沿轨道给每一轮一根细刻度，整段对话的位置就看得见。站点写明同一做法也可以用在长文档的章节标题，或按日期分的信息流。Prompt 第 6 节的对象是：一轮对话、文档标题、信息流里的一天。

平时藏着，免得干扰阅读。指针进入感应区，或拖动滑块时，刻度从上到下依次出现。当前正在读的那一轮颜色更深。离指针越近的刻度越长，类似程序坞，密集的时候也好对准。悬停、点击和搜索标记同一套：悬停看这一轮的提问和回答开头；回答里有表格等模块就加标签；不要轮次编号；点击滚到这一轮的顶部。

Prompt 把这些写成默认值：

- 每根刻度 **8 × 3px**，距边缘 **14px**，墨色 **22%**。正在读的那一根 **55%**。正在读 = 视口 **30%** 以上的最后一个地标。站点只说更深的墨色，没有 30% 和 55%。
- 平时隐藏。出现时 **180ms** 淡入，自上而下相隔 **30ms**。站点只说依次淡入。
- 靠近指针时变长：`宽度 = 6 + 20 × k^1.6`，`k = max(0, 1 - |指针 y − 刻度 y| / 100)`。100 的单位 Prompt 没有写。
- 悬停卡片：一轮对话时，问题和回答的开头（完整句子，至少 **40** 个字符，最多两行），再加内容标签。标题则是标题和第一行。不要编号。
- 点击把该地标滚到距顶部 **24px**。站点写的是滚到该轮顶部，没有 24px。

标签的例子对不上：中文站点是「16 行的表格」，英文站点是 “Table with 16 rows”，Prompt 是 “Table with 17 rows”。不要合成 16 或 17。

### 分组长列表的位置气泡

这一节来自作者站点和 Prompt，不在介绍帖的 6 条里。站点说演示里一并展示了它。

像侧栏里按「今天」「昨天」「11 月」分组的历史会话，条目多、拖得快，就不知道拖到了哪一组。拖动期间，在滑块正旁浮一枚深色小气泡，显示当前行所属的分组，跟着滑块走，松手后淡出。按字母或类别分组的长列表同样适用。站点写到这里，例子是那三个日期分组。

Prompt 的默认：气泡在滑块中心旁边，相对滑块垂直居中；**15px**、semibold；内边距 **9 × 14px**；松手后 **140ms** 淡出。站点只说迅速淡出，没有这些尺寸。

### 预览卡片、颜色、平台与无障碍

预览卡片的几何只在 Prompt：宽 **330px**，内边距 **16px**，圆角 **18px**，白底，**1px** 细线，柔和阴影，距边缘 **44px**，相对标记垂直居中，并保持在视口内。立刻出现；从一个标记移到下一个，原地换内容。站点写了「立刻」和「原地切换」，没有这组尺寸。暗色下卡片怎么配色，Prompt 没有单独写；它只写了滑块墨色在暗色表面上改用浅色墨、同样的不透明度。

颜色：亮色表面上用上面的墨色不透明度；暗色表面上用浅色正文墨、同样的不透明度。搜索标记和刻度的颜色走项目自己的 token。本条没有给一个具体的墨水色值。`#d6d6d6` 只用于吸附中的横向滑块，而且 Prompt 写的是白底上的例子。

- **高对比度。** Windows 对比度主题（`forced-colors: active`）下，藏起自绘条，把滚动元素的系统条还回去（`scrollbar-width: auto`），让系统按高对比度来画。站点与 Prompt 一致。
- **触屏。** 没有悬停，边缘变粗、悬停刻度和预览卡片都不适用。只在滚动时显示滑块，并加大拖拽热区，或者直接留系统条。Prompt 写明去掉悬停卡片。手机和平板测出来是叠加条，见上一节。
- **减弱动效。** 取消滚动条、标记和刻度的淡入淡出，以及长度缓动，改为立刻显隐。站点与 Prompt 一致。
- **读屏和键盘。** 自绘条、搜索标记、对话刻度、位置气泡都是视觉辅助：对读屏隐藏，不进 Tab。方向键、空格、翻页键仍作用在原生滚动元素上。搜索和章节导航留着各自原来的入口。站点与 Prompt 一致。

Prompt 第 9 节的绘制建议，要对照项目现有的技术栈：

- Web（演示的做法）：所有可见滚动区域共用一个 `requestAnimationFrame`，读 `scrollTop` 和尺寸，写 transform；`ResizeObserver` 看尺寸；没有在显示、也没有在动，就停。同一则 Prompt 又写不要用 transform 重做滚动。两句放在一起读，transform 用在滑块上，内容滚动仍交给浏览器。Prompt 没有单独写「transform 只用于滑块」。
- 原生应用：用平台自己的滚动指示器和系统设置。Prompt 点名 macOS 的 `NSScroller` preferred style、iOS 的 `UIScrollView` 指示器、Android 的淡出滚动条，再把第 3 到第 7 节做成盖在上面的层。站点只说原生应用可以在系统指示器上参考标记和刻度。

### 做完核对

这些是 Prompt 第 10 节的检查项：系统设成「始终」和「滚动时」（以及在 Windows 上）时，没有区域少掉宽度，条的显隐跟设置一致，感应区底下的内容还在。只高出一截的视图，滑块至多 40%。比视口高的宽表格，不用滚到表格底也能碰到横向条，吸附时字仍然可读。搜索、刻度和气泡指到它们说的位置。暗色、减弱动效、高对比度、触屏和键盘滚动都看过。

## 实现要点（示例实现，非原帖代码）

下面把官方 Prompt 的默认收成常量，并给出探测系统条、滑块长度、长度缓动和刻度变长的示例。函数是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有滚动容器时，把行为并进现有组件。两端 3px 先扣除、`dt` 用秒、100 当成像素、40% 短于 32px 时让上限生效、空内容时比例取 1，来源都没有写死，代码里标了「示例」。

```ts
/** 官方 Prompt 的默认。对象本身是本仓库整理。 */
export const SCROLLBAR = {
  hitZone: 16,
  thumbWidth: 4,
  thumbWidthHot: 8,
  edgeGap: 3,
  endGap: 3,
  inkRest: 0.4,
  inkHot: 0.5,
  inkDrag: 0.6,
  inkWhenScrolling: 0.3,
  trackWidthHot: 8,
  trackInk: 0.06,
  morphMs: 150,
  hideDelay: 800,
  hideFade: 200,
  minThumb: 32,
  maxThumbRatio: 0.4,
  lengthEase: 14,
  pageRatio: 0.9,
  pageMs: 260,
  menuLane: 10,
  menuGap: 6,
  stickyBottom: 2,
  matchScrollRatio: 0.35,
  matchScrollMs: 420,
  tickInk: 0.22,
  tickInkCurrent: 0.55,
  tickReadRatio: 0.3,
  tickFadeMs: 180,
  tickStaggerMs: 30,
  landmarkTop: 24,
  bubbleFadeMs: 140,
} as const;

/** 探测元素自己 overflow: scroll，并且不能被上面的 scrollbar-width: none 影响。 */
export function systemDrawsClassicBar(probe: HTMLElement): boolean {
  return probe.offsetWidth - probe.clientWidth > 0;
}

/**
 * 示例读法：轨道两端先各留 endGap，再在剩余长度上取可视比例。
 * cap 为 true 时再加上 40% 上限。40% 短于 32px 时，这里让上限生效。
 * 上限用在哪些容器上，调用方按确认结果传入 cap。
 */
export function thumbLength(track: number, view: number, content: number, cap: boolean): number {
  const usable = Math.max(0, track - SCROLLBAR.endGap * 2);
  const share = content > 0 ? Math.min(1, view / content) : 1;
  const proportional = Math.max(SCROLLBAR.minThumb, share * usable);
  const len = cap ? Math.min(proportional, usable * SCROLLBAR.maxThumbRatio) : proportional;
  return Math.min(Math.max(len, 0), usable);
}

/** dtSeconds 是示例：Prompt 没写 dt 的单位。日常滚动不要走这个函数，直接改位置。 */
export function easeThumbLength(len: number, target: number, dtSeconds: number): number {
  return len + (target - len) * (1 - Math.exp(-SCROLLBAR.lengthEase * dtSeconds));
}

/** range 的单位 Prompt 没写。示例把指针和刻度的 y 当成同一套像素，range = 100。 */
export function tickWidthNearPointer(pointerY: number, tickY: number): number {
  const k = Math.max(0, 1 - Math.abs(pointerY - tickY) / 100);
  return 6 + 20 * Math.pow(k, 1.6);
}
```

```css
/* 示例：只隐藏系统条。不要在 ::-webkit-scrollbar 里把滑块画出来。 */
.scroll-area {
  scrollbar-width: none;
}
.scroll-area::-webkit-scrollbar {
  display: none;
}

/* 示例：高对比度时把系统条还回去，自绘层拿掉。 */
@media (forced-colors: active) {
  .scroll-area { scrollbar-width: auto; }
  .scroll-area .custom-bar { display: none; }
}

/* 示例：减弱动效时不做淡入和长度缓动。 */
@media (prefers-reduced-motion: reduce) {
  .scroll-area .custom-bar,
  .scroll-area .mark,
  .scroll-area .tick {
    transition: none;
  }
}
```

用法要点：滚动位置用滚动元素自己的 `scrollTop`。滑块的位移可以用 transform，内容不要用 transform 去滚。菜单里的 10px 通道是列表的 `padding-right`，滑块摆在这条通道的中间。横向条在纵向滚动容器里用 `position: sticky; bottom: 2px`，只在它压住内容的那段时间换成实心浅灰。

## 可直接用的 Prompt（精简版）

> Make the scrollbars in this product thin and quiet, and leave scrolling to the browser. Hide only the system bar and draw one shared bar on top. Show it by measuring what this browser draws now: if a probe with overflow: scroll has offsetWidth − clientWidth > 0, keep the thin bar visible; if the difference is 0, show it while the scroll position changes, while the pointer is on the 16px edge, and while it is dragged, then fade it out. Do not paint a bar with ::-webkit-scrollbar, and do not replace scrolling with a library or with transforms on the content. Look through every scroll area first. Ask which areas and which of the parts below to change. Change only those. Use the components, colours, and conventions already here. Do not add a dependency unless I ask. Every number is a default from the author's demo, not a hard requirement.
>
> The thumb is 4px, fully rounded, 3px from the edge and 3px from each end of the track, ink 40%. Over the edge hit zone it becomes 8px at 50% ink, on an 8px track at 6% ink; while dragged, 60%. Width and colour take 150ms. In the overlay mode the thumb is 30% ink, hidden at rest but still hit-testable, and fades over 200ms starting 800ms after the last activity. The author site says the bar fades 0.8s after scrolling stops, and says to measure again after a mouse is plugged or unplugged, or after switching windows. The prompt measures again on resize and when the window regains focus. Report both trigger lists. Do not treat "switching windows" and "regains focus" as one sentence the sources already share. Length is the visible share of the track, at least 32px, and follows scroll position every frame. Ease length only when content or rules change: len += (target − len) × (1 − e^(−14 dt)). The prompt does not name the unit of dt. Dragging scrolls in proportion. Clicking the empty track pages about 90% of the view over about 260ms. Keep at least 16px of padding clear of the hit zone. In a menu or popover, give the list a 10px lane and centre the thumb, 6px from the row highlight and 6px from the menu edge. The bar is aria-hidden. The real scroller keeps focus.
>
> The post and the author site cap thumb length in small scroll containers such as menus: no more than 40% of the track, and no shorter than 32px. Prompt section 3 states that 40% cap whenever a barely overflowing view would grow a heavy thumb, and its check asks for at most 40%, without repeating "menus only". Ask which scope to use. If 40% of the track is already under 32px, the prompt does not say which limit wins.
>
> For a wide table or other wide block, keep the horizontal bar at the bottom of the visible area while any of the block is in view. The prompt places it with position: sticky and bottom: 2px. While it covers rows, draw a solid light thumb so text does not show through — on white, #d6d6d6 with a 2px ring of the surface colour — and return to the normal thumb when pointed at, dragged, or no longer stuck.
>
> With search open, mark each match on the vertical track. The prompt's mark is 12×4px, 1px from the edge, stronger for the current match, 16px wide on hover, with 5px of hit area. Hover shows the words around the match, about 30 characters before and 44 after, cut on word boundaries, plus a small tag such as "Table header" when that helps. No "3 of 6" line. Click scrolls to that match and makes it current. The Chinese page says the landing spot is toward the upper part of the view; the English page says slightly above centre; the prompt says 35% of the view over about 420ms. Ask which landing to use.
>
> For a long chat, a document, or a dated feed, put one tick per turn, heading, or day. Hide the ticks at rest. Fade them in from the top when the pointer is on the edge or the thumb is dragged: the prompt uses 180ms, 30ms apart, 8×3px, 14px from the edge, ink 22%, and 55% for the landmark currently being read, which it defines as the last landmark above 30% of the view. Ticks nearer the pointer grow: width = 6 + 20 × k^1.6, k = max(0, 1 − |pointer y − tick y| / 100). The prompt does not name the unit of 100. Hover shows the question and the opening of the answer, or the heading and its first line, with no numbering. Click jumps there. The site says the top of that turn; the prompt says 24px from the top of the view. The site's sample tag is a table of 16 rows; the prompt's sample is "Table with 17 rows". Do not merge those.
>
> A position bubble is not one of the six points in the post. The site and the prompt both describe it for a long list grouped by date, letter, or category: while the thumb is dragged, a dark pill beside the thumb shows the current group and fades when the drag ends. The prompt's pill is 15px semibold, padding 9×14px, centred on the thumb, fading over 140ms.
>
> High contrast (forced-colors: active): restore the native bar and hide the custom one. Touch: there is no hover, so drop the hover card; show the thumb only while scrolling, with a larger hit area, or keep the native bar. Reduced motion: show and hide at once, with no length easing. Screen readers ignore the custom bar, the marks, the ticks, and the bubble. Keyboard scrolling stays on the real element. On the web, one requestAnimationFrame can position the thumbs; stop it when nothing is showing or moving. Do not use that transform to scroll the content.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/032-scrollbars/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2133379998174388678 。

## 常见错误

- 用 `::-webkit-scrollbar` 把滚动条画成占宽度的传统条。macOS 上会无视「滚动时」的设置。
- 用滚动库，或用 transform 搬动内容，丢掉触控板惯性、键盘滚动和页内查找。
- 自绘条占布局宽度，或者显隐时把内容挤开。
- 按操作系统的名字决定显隐，不测量浏览器当前这条占不占宽度。
- 感应区盖住边缘的文字和按钮，内容没有让出至少 16px。
- 菜单里滑块压在行的悬停或选中底色上。
- 内容只高出一截，滑块仍按比例长满轨道。介绍帖和站点把这条放在小型容器；Prompt 第 3 节的范围要先问清楚。
- 滑块可以短于 32px，长列表里点不中。轨道很短、40% 和 32px 打架时，自己选了一边，却写成 Prompt 的规定。
- 日常滚动也去缓动滑块长度，位置跟手变差。长度缓动只用于内容和规则变化。
- 宽表格的横向条留在表格最底部。吸附在文字上时仍用半透明滑块。
- 搜索标记旁写「3 / 6」，或者指针换到相邻标记时卡片不能原地换内容。
- 把「偏上」、slightly above centre 和视口的 35% 当成同一个落点。
- 刻度平时一直显示。当前刻度的深浅没有按「视口 30% 以上最后一个地标」去对，却把 55% 说成站点已经写了。
- 把站点的「16 行」和 Prompt 的 “17 rows” 合成一个数。把「滚到该轮顶部」和「距顶部 24px」合成一个位置。
- 把位置气泡算进介绍帖的 6 条。它写在站点和 Prompt 里。
- 高对比度下仍画自绘条。触屏上做悬停变粗和预览卡片。减弱动效下仍淡入淡出、缓动长度。
- 自绘条、标记、刻度或气泡进了 Tab，或被读屏读出来。方向键不再作用在原来的滚动元素上。
- 还没列出现有滚动区域、没等点头，就开始改。没问过就加上滚动库，或另做一页演示。
- 把只在约 87 秒演示视频里的画面写成规则。
- 把站点的定性描述和 Prompt 的默认值混成一套新数。`dt` 的单位、刻度公式里的 100，来源都没有命名，不要补一个单位再当成原文。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2133364050474016893 （2026-12-17 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-16）
- Prompt 回复：https://x.com/Kubai087/status/2133379998174388678 （2026-12-17 01:53:22 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/032-scrollbars/
- 英文页同一条：https://vibedesign.tips/032-scrollbars/ （标题 Six design details for scrollbars）
- 站点上的技能页（同一则 Prompt）：https://vibedesign.tips/skills/kubai-scrollbars/SKILL.md
- 站点正文提到的系列 028（滚动条造成的布局偏移）、029（内容边缘的渐变遮罩），本分支基于 main，这两条尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 87 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `SCROLLBAR`、`systemDrawsClassicBar`、`thumbLength`、`easeThumbLength`、`tickWidthNearPointer` 是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
