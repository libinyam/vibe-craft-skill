# 037 · 分页、加载更多、无限滚动怎么选？
**Choosing between pagination, load more, and infinite scroll**

> 分类：交互 Interaction · 原帖：[2026-12-28](https://x.com/Kubai087/status/2137712704920096774) · Prompt：[作者回复](https://x.com/Kubai087/status/2137716656789184844) · 演示：[作者站点](https://vibedesign.tips/zh/037-long-lists/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖先把一屏放不下时的处理收成折叠、分页、滚动三种，并写了手风琴与渐隐展开、小模块页码栏吸底、有页脚时改成加载更多、以及滚动后返回原位。站点把折叠边界、页码栏细节、提前加载、失败与可访问性写具体了。Prompt 里的高度、时长、曲线、行数和预加载距离会另行标明是演示默认。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-29 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-28。Prompt 回复为 2026-12-29 01:05:42 UTC。介绍帖附约 57 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[分页、加载更多、无限滚动怎么选](https://vibedesign.tips/zh/037-long-lists/)」，英文页题为 [Choosing between pagination, load more, and infinite scroll](https://vibedesign.tips/037-long-lists/)。本文中文标题用介绍帖「分页、加载更多、无限滚动怎么选？」，英文标题用英文页标题。站点路径 slug 是 `037-long-lists`。技能页中文题是「长列表与长内容改造」，和介绍帖、中文页都不一样。没有英文原帖。站点正文还指向系列 032、028、022。本分支基于 main，这三条尚未合入，作者站点有同一条；下文只点编号，不搬它们的正文。回复帖与作者站点、技能页上的 Prompt 是同一则。站点 markdown 把本条记为 published 2026-12-29；本仓库日期仍按介绍帖的 America/Los_Angeles 日期。

## 原理

一屏放不下长内容或长列表时，常见做法是折叠、分页和滚动。滚动再分成两种：点按钮在下方追加下一批，以及接近底部时自动加载。

先问读者看完这一屏之后要做什么：

- 要逐行核对，或回头找某一条：用分页。
- 要决定还看不看剩下的：用折叠或加载更多。
- 只是往下浏览：用滚动。

介绍帖把这三种写成：折叠（Show more）、分页（Pages）、滚动（Scroll）。站点的四个演示标签对应这三种，外加返回原位。同一个列表只用一种方式。内容大约一屏半以内就能放下时，直接全部展示。

分页解决不了「找某一条」。读者要定位单条时，先给搜索、筛选和排序，再谈怎么翻页。

这是改产品里已经有的长列表和长内容。内容、列、排序、筛选和路由保持不动。沿用现有组件、颜色、字体和 token。没问过就不要加依赖，也不要另做一页演示。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。下面的尺寸、时长和行数，凡标明来自 Prompt 的，都是演示默认：产品已有自己的间距或字号阶梯时，取最近一档。

### 先看产品

这些来自官方 Prompt。站点的「交给 AI」是同一段要求的概述。站点点名可以把 Prompt 交给 Claude Code、Codex、Cursor、WorkBuddy 等工具。

动手之前，找出所有可能超出一屏的列表，以及长到会把下一块内容顶出视野的段落。每一处记下：装的是什么、通常有多少条、总数是否已知、现在怎么加载、后面还有什么、用在桌面、手机还是两边。

每一处试三件事：打开靠后的一条再返回、中途刷新、走到页脚。

用一行说清：在哪、现在怎么续、建议哪一种以及为什么、找到的问题。然后一次问一件事，并标出推荐答案：

1. 改哪些列表。
2. 修哪些问题。
3. 需要服务端改动（游标、总数）时，要不要一起做。

只改用户同意的部分。

### 怎么选

| 方式 | 适合 | 表现 |
|---|---|---|
| 折叠（Show more） | 商品详情、规格说明等单段长内容，后面还有别的板块 | 留下开头，底部渐隐，加展开按钮 |
| 加载更多 | 较短的列表，或下方还有页脚的信息流 | 点按钮后在下方追加下一批 |
| 分页（Pages） | 订单、账单、日志、成员等要逐行核对的列表 | 按页切换，显示当前范围和总数 |
| 无限滚动（Scroll） | 没有页脚的信息流、图片网格 | 接近底部时自动加载下一批 |

介绍帖、站点和 Prompt 在这张表上是对齐的。演示里折叠用同一件亚麻衬衫对比手风琴和渐隐展开；分页用订单模块和整页订单；滚动用同一图片站对比有没有页脚；返回用两台手机对比回到顶部和停在原位。这些是演示场景，不是每类产品的定额。

Prompt 还写了：手机上滚动通常是默认；只有读者真的按页工作时，才在手机上用页码。

### 折叠：手风琴与渐隐展开

介绍帖写了两种折叠。手风琴对内容格式有要求，收起后通常只留标题或一句话，形式较单一，但能放下更多条目，常见于 FAQ。另一种直接折一段长内容，底部渐隐再加按钮，不限格式，也方便露出下一块。案例里折起商品详情后露出部分评论区，可以引导读者继续往下看。

站点和 Prompt 把边界写具体了：

- **折到哪。** 以常见手机仍能看到下一块开头为准。Prompt 的演示默认是留下 **304px**，底部渐隐 **72px**。渐隐做在内容本身上，用遮罩，换背景也能用。不要把还能读的一行字或一行表格从中间切断。只多出两三行时不要折。
- **按钮。** 紧贴折叠处下方，铺满这一段宽度，写清展开的是什么，例如「展开全部详情」。展开后改成「收起」。再收起时回到展开前的位置。
- **不该折的。** 费用、限制、警告、过敏原、取消条款等会影响决定的信息，直接完整显示。
- **动效。** Prompt 的演示默认：高度动画 **640ms**，曲线 `cubic-bezier(0.32, 0.72, 0, 1)`，同时收掉渐隐。
- **焦点。** 完整文字仍留在页面里。折起来的链接和输入，展开前不要进入键盘焦点。

同一套按钮也可以用来给列表追加条目。这些细则来自站点和 Prompt，介绍帖没有单独写：

- 知道还会来多少条时写出来，例如「再显示 24 条」；不知道就只写「加载更多」。
- 新条目接在下方，上方内容不动。
- 加载中按钮保持原来的尺寸，并说明正在加载；再按一次没有效果。
- 到末尾后拿掉按钮，留一行短句说明已经全部显示。

### 分页：页码栏放哪、翻页时留什么

介绍帖：分页适合订单、账单、日志等要逐行核对的列表。列表只是页面里的小模块时，页码栏吸在模块底部；整页都是列表时，页码栏放在列表最后。Prompt 把成员也算进这类列表，并写了：列表不变时，一行的位置保持不动，方便以后找回或按页核对。

站点和 Prompt 的细则：

- **小模块。** 模块本身矮于一屏时，页码栏是贴在模块底边的一条，不要浮在行上面。行在它上方滚动，停在它的上沿，并露出滚动条，让人知道还有内容。站点把滚动条指向系列 032。032 不在本分支。
- **整页。** 页码栏跟在列表后面，整页一起滚。
- **栏上有什么。** 当前范围和总数（例如「51-75 of 238」）、上一页、下一页和页码。每一页的页码位数保持一样（例如「1 2 3 4 5 … 10」），连续翻页时按钮不会从指针下移走。当前页只用一种清楚的填充。
- **尺寸。** Prompt 的演示默认：每页 **25** 行；桌面页码格约 **26–28px**，栏高 **40–44px**；触屏上每个可点区域至少 **44px**。
- **先留位置。** 页码栏从第一帧就占好高度。总数出来后，栏里的内容可以在 **360ms** 内淡入。任何东西都不要因此挪位。
- **换页。** 新的一页从列表顶部开始。请求期间旧行留在原处并变淡，新数据到了再替换。不要先变成空盒子。更慢的旧请求如果后到，丢掉。
- **写进网址。** 页码、每页条数、筛选和排序放进 URL，刷新、分享和浏览器返回都能回到同一页。换了筛选回到第 1 页。页码超出末页时落到最后一页。顶部会不断插入新行时，分享链接还要带一个固定截止点，例如当时最新的 id 或一个时间。
- **排序要稳。** 相同排序值用 id 这类字段决胜负。翻页过程中如果有新行插入，按偏移量取页会重复或漏掉，改用固定截止点或游标。用了游标，或总数未知、统计很贵时，只显示上一页和下一页。
- **全选。** 先说明覆盖的是本页这些行，再提供选中全部。换页后选择还在，并显示已选数量。

### 滚动：有没有页脚

介绍帖：移动端一般默认用滚动。没有页脚的信息流可以一直自动加载；有页脚时，建议自动加载两次后换成「加载更多」，页脚才能正常点到。站点用同一图片站做了对比：一边一直加载把页脚推走，一边加载两次后停在按钮处。

站点和 Prompt 的细则：

- 读者还没到底之前就请求下一批。Prompt 的演示默认是提前约 **500px**，或半屏。同一时间只发一个请求。已经在列表里的条目丢掉。
- 下方有页脚，或还有别的内容时，自动加载最多两次，然后停在按钮上。只有下面什么都没有的纯信息流，才可以一直自动加载。
- 图片加载前按宽高留出位置，页面不要跳。站点把布局偏移指向系列 028。028 不在本分支。
- 读者正在往下看时，顶部来了新内容，先提示「3 条新内容」，等点击再展开。不要直接插入并把页面推下去。
- 信息流长到几百条时，只绘制视口附近的条目，滚动高度保持不变。

### 返回原位

介绍帖写在滚动这一侧：点开某条再返回，应停在原来的滚动位置，并保留已经加载的内容。站点和 Prompt 把范围扩到折叠、分页和滚动，并要求浏览器返回、页内返回按钮和系统返回手势结果一致。

- 列表留在详情下面不卸掉，或记下已加载条目、滚动位置和刚打开的那一条，在第一帧之前恢复。不要看见跳动，也不要重播加载。
- 那一条已经不在了，停在它旁边。
- 缓存已经旧了，先显示旧的，再在原处安静刷新。

### 失败、空状态与可访问性

这些来自站点和 Prompt。介绍帖没有单独写这一节。

- 加载失败时，屏幕上已有的内容留下。在下一批本该出现的位置给一行提示和重试。不要靠继续滚动反复重试。
- 列表本身是空的、筛选没有结果、已经到底，是三句不同的话。站点把空状态指向系列 022。022 不在本分支。
- 离线时留下已有内容，只说明一次。
- 页码栏是带名称的 `nav` 地标；当前页 `aria-current="page"`；上一页、下一页有名称，到头时禁用。
- 折叠按钮带 `aria-expanded`。
- 加载更多追加条目后，焦点移到第一条新内容，并在礼貌的 live region 里播报新增数量。
- 自己滚动的模块要能用键盘到达和滚动，并且有名称。
- 系统打开减弱动态效果时，去掉高度动画和平滑滚动，直接到最终位置。

### 平台建议

这些只在 Prompt 第 9 节，Prompt 写明是建议，要对照项目的技术栈和版本。不是必须遵守的规则。

- Web：用 `IntersectionObserver` 的 `rootMargin` 提前加载；用 History API 保存页码和筛选；用 `aspect-ratio` 避免跳动；有 `overflow-anchor` 就用，并在 Safari 上自行校正滚动位置；用 `content-visibility` 或项目里已有的虚拟列表。
- iOS：`List` 或 `LazyVStack`，滚动位置放在状态里。
- Android：Paging 3 配 `LazyColumn` 和 `rememberLazyListState`。
- Flutter：`ListView.builder` 配 `PageStorageKey`。
- React Native：`FlatList` 的 `onEndReached`。

### 做完核对

这些是 Prompt 第 10 节的检查项。分别用空列表、一条、刚好一页、以及成千上万条，在 **1440** 和 **390px** 宽看：

- 翻到第 4 页，刷新，把链接贴到新窗口：没有新增行时，应是同一批。
- 打开靠后的一条再返回，连续三次：停在原处，已加载的条目还在。
- 小模块里，最后一行停在页码栏上方，行在滚时栏还在。
- 手机上折起这一段后，下一块还能看见。
- 能走到页脚，并点到里面的链接。
- 慢网、请求失败、连续快按、加载中途改筛选。
- 只用键盘、读屏、减弱动效。

最后给一张表：哪里不对、改了什么、改在哪。没动的地方写明原因。

## 实现要点（示例实现，非原帖代码）

下面把来源已经写明的关系收成常量和少量判断。函数和选择器是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有列表时，把行为并进现有组件。

```ts
/** 官方 Prompt 的演示默认。对象本身是本仓库整理。 */
export const LONG_LIST = {
  foldVisiblePx: 304,
  foldFadePx: 72,
  foldMs: 640,
  foldEase: 'cubic-bezier(0.32, 0.72, 0, 1)',
  pageSize: 25,
  pageCellPx: 28,
  pageBarPx: 44,
  touchTargetPx: 44,
  pageBarFadeMs: 360,
  preloadPx: 500,
  autoLoadsBeforeButton: 2,
} as const;

type ContinueWay = 'all' | 'fold' | 'load-more' | 'pages' | 'scroll';

/** 示例：先按读者接下来要做什么选型。一屏半以内直接全部展示。 */
export function suggestContinue(opts: {
  fitsInOneAndAHalfScreens: boolean;
  checksRows: boolean;
  decidesWhetherToSeeRest: boolean;
  hasFooterBelow: boolean;
  isSingleLongSection: boolean;
}): ContinueWay {
  if (opts.fitsInOneAndAHalfScreens) return 'all';
  if (opts.checksRows) return 'pages';
  if (opts.isSingleLongSection) return 'fold';
  if (opts.decidesWhetherToSeeRest || opts.hasFooterBelow) return 'load-more';
  return 'scroll';
}

/** 示例：只采用最后一次翻页结果，丢掉后到的旧响应。 */
export function takeLatestPage<T>(requestId: number, latestId: number, rows: T[]): T[] | null {
  return requestId === latestId ? rows : null;
}

export function pageQuery(state: {
  page: number;
  pageSize: number;
  filter: string;
  sort: string;
  endId?: string;
}): string {
  const q = new URLSearchParams({
    page: String(state.page),
    size: String(state.pageSize),
    filter: state.filter,
    sort: state.sort,
  });
  if (state.endId) q.set('end', state.endId);
  return q.toString();
}
```

```css
/* 示例：折起的长内容。304px / 72px 是演示默认。 */
.fold {
  max-height: var(--fold-visible, 304px);
  overflow: hidden;
  mask-image: linear-gradient(#000 calc(100% - var(--fold-fade, 72px)), transparent);
}
.fold.is-open {
  max-height: none;
  mask-image: none;
  transition: max-height 640ms cubic-bezier(0.32, 0.72, 0, 1);
}
.fold:not(.is-open) a,
.fold:not(.is-open) button,
.fold:not(.is-open) input,
.fold:not(.is-open) select,
.fold:not(.is-open) textarea {
  /* 示例：展开前移出 Tab 顺序。完整文字仍在 DOM 里。 */
  visibility: hidden;
}

.page-module {
  display: flex;
  flex-direction: column;
  max-height: 100%;
}
.page-module-rows { overflow: auto; flex: 1; }
.page-bar {
  flex: none;
  min-height: var(--page-bar, 44px);
}

@media (prefers-reduced-motion: reduce) {
  .fold.is-open { transition: none; }
  html { scroll-behavior: auto; }
}
```

用法要点：小模块里页码栏占自己的高度，行在上方滚，不要用绝对定位盖住最后几行。换页时先把旧行变淡，等 `takeLatestPage` 给出新行再替换。信息流用提前量触发下一批；已经自动加载两次且下方还有页脚时，改成按钮。返回前把滚动位置和已加载条目写回，第一帧就画在原处。

## 可直接用的 Prompt（精简版）

> Rework how the long lists and long sections already in this product continue. First inspect every list that can outgrow the screen and every section that pushes the next block out of view. For each one, note what it holds, how it loads now, what sits below it, and try opening a far item and going back, reloading halfway, and reaching the footer. Report one row per list, then ask which lists to change, which faults to fix, and whether server changes such as a cursor or a total are wanted. Change only what I approve. Keep my content, columns, sorting, filters and routes. Use existing components, colours, fonts and tokens. Do not add a dependency unless I ask. Values below are demo defaults; if this product has its own scale, use the nearest step.
>
> Choose by what the reader does next. Rows that are checked or found again use pages. A long section with other blocks after it folds, keeping the opening, fading the bottom, and offering a named expand button. A short list, or a feed with a footer, uses a load-more button. A feed or image grid with nothing below may keep loading on scroll. One list uses one method. If everything fits in about one and a half screens, show it all. Search, filters and sorting come before paging when people need to find one item. On a phone, scrolling is the usual default; use page numbers only when people really work by page.
>
> Fold so a common phone still sees the start of the next section. Demo default: 304px remains, with a 72px fade masked on the content. Do not cut a readable line or table row. Skip folding when only two or three lines would hide. Never fold fees, limits, warnings, allergens or cancellation terms. The button sits under the fold, spans the section, and becomes the collapse label after opening; collapsing returns to the pre-open position. Demo open motion: height over 640ms on cubic-bezier(0.32, 0.72, 0, 1) while the fade clears. Hidden links and fields take no keyboard focus until expanded; the full text stays in the page. An accordion that leaves only a title fits FAQ-style picking, and shows less of the body.
>
> A load-more button says how many will come when that is known. New items go below; content above stays put. The button keeps its size while loading, and a second press does nothing. At the end, remove the button and say that is all.
>
> Pages suit orders, bills, logs and members. In a small module shorter than the screen, pin the page bar to the module bottom without covering rows; rows scroll above it and a scrollbar shows there is more. On a full-page list, put the bar after the list. Show range and total, previous, next and numbers, and keep the same number of page slots on every page. Current page gets one clear fill. Demo default: 25 rows; desktop number cells about 26–28px in a 40–44px strip; touch targets at least 44px. Reserve the bar from the first frame; its contents may fade in over 360ms once the total is known. A new page starts at the top. Keep old rows, dimmed, until the new page arrives. Ignore a slower older response. Put page, page size, filters and sorting in the URL. A new filter returns to page 1. A page past the end goes to the last page. If rows are inserted at the top, shared links also need a fixed end point. Stable sort needs a tie-breaker such as id. Offset paging can repeat or skip when rows are added; use a fixed end point or a cursor, and then show only previous and next if the total is unknown or costly. Select all first covers this page, then offers all rows, keeps the selection across pages, and shows the count.
>
> With a footer, auto-load at most twice, then switch to load more. Request the next batch about 500px or half a screen ahead, one request at a time, and drop duplicates. Reserve image space from width and height. New items at the top wait behind a counted prompt. After several hundred items, render only those near the viewport without changing scroll height.
>
> Going back restores the same place, loaded items, filters and page, for folding, paging and scrolling, and for browser Back, an in-page back button and the system back gesture. Restore before the first frame, with no jump and no replayed loading. If the item is gone, stop at its neighbour. Stale cache shows first and refreshes quietly.
>
> A failed load keeps what is on screen and shows one retry line where the next items would be. Empty, no filter match, and end of list are three messages. Offline keeps what is there and says so once. The page bar is a named nav landmark; the current page has aria-current="page"; previous and next have names and disable at the ends. The fold button has aria-expanded. After load more, move focus to the first new item and announce the count politely. A self-scrolling module is keyboard reachable, scrollable, and named. Reduced motion skips height animation and smooth scrolling.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/037-long-lists/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2137716656789184844 。

## 常见错误

- 不管列表装的是什么，一律做成无限滚动。
- 同一个列表同时用分页和无限滚动，或一屏半以内仍先折起来。
- 读者要找某一条时，只加页码，没有搜索、筛选和排序。
- 用手风琴折商品详情，只剩标题，下一块评论区也露不出来。
- 折叠后常见手机看不到下一块开头；或把一行字、一行表格从中间切断。
- 只多出两三行仍折叠。费用、限制、警告、过敏原、取消条款被折进去。
- 展开按钮不写清展开什么，或收起后没有回到展开前的位置。
- 折起来的链接仍能被键盘走到。
- 加载更多时上方内容跟着跳，或加载中按钮变宽变窄，连按会发出多次请求。
- 小模块的页码栏浮在行上面，最后几行被挡住，也没有滚动条。
- 整页列表仍把页码栏钉在窗口底部。
- 翻页时页码个数变化，按钮从指针下移走。当前页没有清楚的填充。
- 页码栏等总数出来才插入，页面跟着跳。
- 换页先清空成空白，或更慢的旧请求后到把新页盖掉。
- 页码、筛选、排序不在网址里，刷新或分享回不到同一页。换筛选后仍停在旧页码。
- 排序没有决胜字段。顶部持续插入新行时，仍按偏移量翻页。
- 全选没说清是本页还是全部，换页后选择丢失。
- 有页脚的信息流一直自动加载，页脚被推走。
- 滚到底才开始请求。图片没有预留高度，页面跳动。
- 顶部新内容直接插入，把正在读的位置推下去。
- 打开一条再返回，回到顶部，已加载的内容也没了。浏览器返回、页内返回和系统手势结果不一致。
- 加载失败清空已有内容，或靠继续滚动不停重试。
- 空列表、筛选无结果、已经到底用同一句话。
- 页码栏没有名称，当前页读屏读不到。加载更多后焦点和数量都没有交代。
- 减弱动效时仍做高度动画或平滑滚动。
- 把只在约 57 秒演示视频里的画面写成规则。
- 还没盘点现有列表、没等点头，就开始改。改了内容、排序、筛选或路由。没问过就加了依赖，或另做一页演示。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2137712704920096774 （2026-12-29 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-28）
- Prompt 回复：https://x.com/Kubai087/status/2137716656789184844 （2026-12-29 01:05:42 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/037-long-lists/
- 英文页同一条：https://vibedesign.tips/037-long-lists/ （标题 Choosing between pagination, load more, and infinite scroll）
- 站点上的技能页（同一则 Prompt；页面中文题为「长列表与长内容改造」）：https://vibedesign.tips/skills/kubai-long-lists/SKILL.md
- 站点正文提到的系列 032（滚动条）、028（布局偏移）、022（空状态）本分支基于 main，尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 57 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `LONG_LIST`、`suggestContinue`、`takeLatestPage`、`pageQuery`，以及折叠遮罩、页码栏和减弱动效的 CSS，是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
