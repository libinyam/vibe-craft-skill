# 029 · 内容空间不足时的 4 种处理技巧
**Four ways to handle content that runs out of room**

> 分类：布局 Layout · 原帖：[2026-12-07](https://x.com/Kubai087/status/2130102559582933352) · Prompt：[作者回复](https://x.com/Kubai087/status/2130106349631815799) · 演示：[作者站点](https://vibedesign.tips/zh/029-text-overflow/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。四条技巧来自介绍帖。站点把每条写具体了，并补上面包屑、工具栏与导航栏、多行摘要、长链接与无空格文本、多语言文本。Prompt 里的诊断范围、1a–1g 做法、总规则、诊断表和验收清单会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-08 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-07。Prompt 回复为 2026-12-08 01:05:03 UTC。介绍帖附约 73 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[内容空间不足时的 4 种处理技巧](https://vibedesign.tips/zh/029-text-overflow/)」，英文页题为 [Four ways to handle content that runs out of room](https://vibedesign.tips/029-text-overflow/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。站点正文还指向系列 026、025；本分支基于 main，这两条尚未合入。

## 原理

窗口变窄、填进真实的长数据，或文案换成另一种语言时，文字和控件常常超出预留的位置。介绍帖指出，常规实现——尤其是 AI 生成的界面——往往不分场合一律在末尾加省略号。用来区分条目的那一段被裁掉，看不出边缘外面还有没有内容，也读不到全文。

空间不够时，先决定读者必须留下什么，优先让布局和次要信息让位，确实藏不住了再按场景省略。介绍帖收成四条，按场景选用，不是每处都截断：

1. **相近的文本，先藏重复的部分。** 发票号、带版本号的文件名这类条目，省略可以落在开头、中间或结尾，也可以按重复出现的位置动态选。金额等精确数值不建议截断。
2. **能滚动，就提示还有更多。** 用渐变遮罩。横向滚动更需要，可以配箭头按钮。Shift + 滚轮不直观，也要考虑移动端怎么操作。
3. **Tooltip 按需出现。** 文字已经完整显示时不要弹。从一个 Tooltip 移到相邻的另一个时，不必再等延时。
4. **先简化组件，再动文字。** 在自适应布局之上，收起次要信息、把文字换成图形（次要按钮只留图标、状态标签变成圆点），把截断留到最后。

作者站点把这四条写成可对照的做法，并补了几类常见溢出。官方 Prompt 要求先诊断、经确认再改，而且只改放不下的时候，本来放得下的文案、数据和布局保持原样。

这是改产品里已有的文字、列表、菜单和按钮在放不下时的行为，不是另做一页演示。项目里已有 Tooltip、菜单、标签栏、滚动容器、数字和日期格式、设计 token，就用那些。平台能力（CSS、容器查询、`Intl`）够用就不要加代码。没有问过，不要加依赖、新的组件库，或专门用来量文字的库。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt。动手之前，找出标签、名称、数字或一排条目可能比分到的空间更长的地方。用产品支持的最窄窗口和手机宽度、最长的真实数据（姓名、标题、文件名、编号、金额）和最长的译文试一遍。至少看：

- 名称和标题：人、公司、工作区、项目、频道、聊天和文档标题、产品名、页面 / 对话框 / 卡片标题、通知和邮件主题。
- 共用一段开头的标识：发票、订单、工单号；带版本或日期的文件名；URL 和路径；分支名和提交哈希；API key 和 token；银行账号和卡号；邮箱；物流单号。
- 一排条目：Tab、分段控件、导航栏、面包屑、工具栏和按钮组、chip / 标签 / 筛选、头像组、步进器、轮播。
- 列表和表格：带标题和一行元信息的行、表格列、侧栏和树、菜单、选择器和 combobox（选项和当前值）、自动完成，以及搜索结果里被高亮的匹配。
- 数字：价格、合计、余额、指标卡、计数和角标、百分比、日期和时间、图表的标签和图例。
- 带文字的控件：按钮、输入占位、表单标签和说明、状态胶囊、Toast 和横幅、空状态。
- 长文本：限制在几行里的简介和预览、评论和消息、含长词、URL、没有空格、中英混排或 emoji 的用户内容。

每一处记下现在在哪截、怎么截、到什么宽度才截，丢掉了什么，全文还能不能读到。用几行说清发现即可。

### 相近文本，先藏重复的部分

介绍帖：发票号、带版本号的文件名这类内容彼此相近时，优先藏掉重复的部分。可以在开头、中间或结尾省略，也可以按重复落在哪一段动态选。

作者站点补充：订单号、长路径也是同一类。一律在末尾截断，列表里就只剩相同的开头。站点用演示里同一份合同的草稿、修订版和签署版说明：尾部一裁，三条几乎分不出来；银行账号这类要核对的数字，尾号也会丢。该留的是能把它们分开的差异：文件名留版本和扩展名，单据号留末几位，路径留最后一级目录和文件名。

需要对着看的编号——银行账号、卡号、密钥——应同时留下首尾，中间按整组省掉，不要把一组数字从中间切开。无论视觉上怎么省，复制、搜索和读屏都要拿到完整原文。

官方 Prompt 的做法（1a）：共用开头的条目（例如 `INV-2026-10-0425` 和 `INV-2026-10-0431`，`Report-v2-final.pdf` 和 `Report-v3-final.pdf`，以及长路径、URL）从中间切、把结尾留下：文件的版本和扩展名、路径的最后一级目录和文件名、编号的末几位、邮箱的域名。给人眼核对的编码（银行账号、卡号、密钥、哈希）留两端，从中间丢掉整组，绝不切半组。用元素自己的字体来量，按完整字符切（字素簇，不是字节）；长列表每个宽度算一次，不要每帧重算。完整值留给复制、搜索和读屏（`aria-label`，或视觉上隐藏的全文）。

### 精确数值不截断

介绍帖只点了一句：金额等精确数值不建议截断。

作者站点把它展开：金额、余额、核心指标和日期少看一位就可能看错量级。空间紧时先把字号略缩小，仍放不下再改成紧凑写法（如 €128,350 写成 €128.4k，日期改成短格式）。同一行或同一列一起变，好比较；精确原值放在悬停提示里。

官方 Prompt 的做法（1e）：数字绝不按字符裁。放不下时先缩到大约原来的 **85%**，再用产品自己的格式化改成更短的写法（`Intl.NumberFormat` 的 compact 记法，例子是 €128.4k，小数位更少）。精确值同时放进 Tooltip 和可访问名称。同一行或同一列的数字，字号和格式一起变。日期靠格式变短（`12 Oct 2026`、`12 Oct`、`12/10` 是 Prompt 举的序列），不要删字符。85% 和这组日期格式来自 Prompt；€128,350 → €128.4k 站点正文里就有。

### 能滚动时，用渐变遮罩提示还有更多

介绍帖：内容可以滚动时，用渐变遮罩说明外面还有。横向滚动尤其需要，也可以配箭头按钮，方便直接操作。Shift + 滚轮不直观，还要考虑移动端的操作方式。

作者站点补充两种常见的坏做法：把每个标签裁成半截词，既难认又打乱节奏；或者虽然能滚，却没有任何提示，又或者一块静态遮罩一直盖在末端，已经滚到底了看起来仍像被挡住。遮罩只加在「确实还有更多」的那一侧，滚到尽头就消失。下拉菜单里超长的选项名也一样：与其行尾挂一串长短不一的省略号，不如让文字在行末渐隐进底色，整列节奏更齐。

横向滚动时，保持每个标签完整，让整排一起滚，不要把标签各自裁短。渐隐边缘配安静的箭头，方便点击；当前选中项始终完整留在视野里，不落进渐隐区。桌面端不要只靠 Shift + 滚轮，触屏也要能操作。

官方 Prompt 的做法（1b，滚动这一支）：列表、一排 Tab 或 chip、菜单、会滚动的表格，在还有更多内容的那一侧边缘做渐隐（滚动元素上的 `mask-image`），滚到该端渐隐就去掉。Tab、chip、筛选整排滚动，而不是每一项各自截断。选中项完整留在视野里，并且避开渐隐区。每个渐隐边在空出的边缘上放一个安静的箭头图标（不是一颗悬浮的圆按钮），滚轮、触控板和键盘滚动仍然可用。菜单或选择器里的长名称渐隐进行内，不要收成省略号，好让各行节奏一致。

### Tooltip 只在文字被截断时出现

介绍帖：文字能完整显示时，不显示 Tooltip。从一个 Tooltip 移到相邻的另一个时，不需要再等延时。

作者站点补充：不要给每一行都挂 Tooltip，短名字已经看全了还弹出同样的气泡。也不要等很久，再把气泡放在光标下面，正好挡住正要移过去的下一行。只有确实被截断、读者看不到全文时才出现。位置紧贴被截断文字的上方，与文字起点对齐，少来回找，同时避开下一行和视窗边缘。时序上，第一次悬停留一个短延时，滤掉路过；已经有一个 Tooltip 开着，说明正在逐条核对，移到相邻的下一个截断项时应立刻切换。没有悬停的触屏，改由长按、点击展开或进入详情来看全文。

浮层贴边时怎么翻转、挪开，站点指向系列 026；悬停预热和组内切换，站点指向系列 025。本分支基于 main，这两条尚未合入，作者站点有同一条。

官方 Prompt 的做法（1c）：只在元素真的被截断时给出全文 Tooltip（`scrollWidth` 大于 `clientWidth`，或截断后的文字和全文不同）。放得下的文字不要弹，也不要用 Tooltip 代替把布局改好。用项目自己的 Tooltip，贴在文字旁边：就在上方，起点与文字起点对齐，箭头指向它，字样与正文相同。悬停等 **300–500ms** 再出现，键盘聚焦则立即出现；列表里已经出现过一个之后，沿列表移到下一个时立即出现。不要挡住读者正要移向的下一行，并留在视口内。触屏用长按、该项的详情，或点一下展开。被截断的链接或按钮，可访问名称仍是全文。300–500ms 来自 Prompt；站点只说「简短延时」，没有给毫秒数。

### 先让组件让位，再截断文字

介绍帖：在自适应布局之上，还可以通过简化组件信息、把文字换成图形来腾地方。例子是次要按钮只留图标、状态标签变成圆点。

作者站点补充：窗口或侧栏变窄时，如果只让文字自己缩，页面标题、操作按钮、搜索框、状态标签和列表名称会一起挂上省略号，主要信息和辅助信息一起受损。要先定「谁先退」。站点用账单工作台的演示写了一条顺序：顶部工作区切换先收成头像；搜索占位从长句缩短成短关键词；次要按钮去掉文字、只留图标，原文退到悬停提示；主标题换行，不要硬裁（中文页写自然换行；英文页写成折成两行）；指标卡先收起同比说明，金额先略缩小再改简写；左侧列表先去掉头像，状态标签改成带语义色的圆点。辅助元素都让过了，才截断客户名，悬停时补全称。

这套顺序最好看组件自己分到的空间，不只看整页宽度。同一个组件放在窄屏手机上，或放在宽屏里的窄栏中，密度应当一致。

官方 Prompt 的做法（1d）：容器变窄时，低优先级的东西按组件自己写好的顺序先退，文字只在没有别的可退时才截。工作区或账号切换收成头像；搜索占位变短；次要按钮去掉文字、留下图标（文字变成它的 Tooltip 和可访问名称）；页面或卡片标题折成两行，而不是截断；次要信息（对比说明、元信息行、列表头像）先于主要文字退场；状态胶囊变成色点，文字留给读屏；侧栏收成图标。用组件上的容器查询（或项目布局已有的断点）来决定，窄栏里的表现和窄屏一致，并把顺序写在组件里。侧栏收成图标、标题明确写成两行，是 Prompt 的说法；站点中文页对标题只说自然换行。来源没有规定具体断点像素，不要发明一套新的宽度表。

### 其他常见的溢出场景

作者站点列了五类，官方 Prompt 把其中几条写进 1b 和 1f：

- **面包屑。** 层级深、放不下时，留下起点和末尾两级，中间折进菜单，不要把每一级标题裁成半截。Prompt（1b）的说法相同：保留第一级和最后两级。
- **工具栏与导航栏。** 操作按钮不适合横向滚动。放不下时，从后往前收进末尾的「更多」菜单。头像组只展示前几项，并附「+N」。Prompt（1b）：滚动不合适的地方（工具栏、导航栏）把放不下的项移进 “More”，靠后的先走；头像组留若干个再加 +N。具体留几个，来源没有规定。
- **多行摘要。** 卡片简介、评论预览按固定行数收口。读者可能还想往下看时，给「展开」，避免一条内容把列表节奏拉得无限长。Prompt（1f）：多行预览用 `line-clamp` 收到设定的行数，并在可能需要全文的地方放 “Show more”。行数按场景定，来源没有统一成某一行。
- **长链接与无空格文本。** 超长网址或连续字符在容器里折行，不能把卡片或整栏撑宽。Prompt（1f）：长词、URL 或没有空格的字符串用 `overflow-wrap: anywhere` 在盒子里断开。放文字的 flex / grid 子项设 `min-width: 0`，这样它们会缩小，而不是溢出去。
- **多语言文本。** 德语、俄语等译文往往比中英文长，设计时就用最长译文和真实的极值数据验版式。从右向左的语言里，省略号的方向跟着阅读方向走，也不要把组合 emoji 从中间拆开。Prompt（1f）同样要求省略号顺应文字方向，并且不切在 emoji 序列内部。验收时如果产品有从右向左的语言，要单独试。

### 末尾省略仍然合适的时候

官方 Prompt 的做法（1g）：结尾才是该切的地方时（一段描述，或一个靠开头来辨认的名字），在装这段文字的元素上使用 `overflow: hidden`、`white-space: nowrap` 和 `text-overflow: ellipsis`，并沿着容器把 `min-width: 0` 补上，再接 1c 的 Tooltip。这是「末尾省略做得对」，不是默认答案。

### 总规则

这些来自官方 Prompt：

- 每段文字先定什么必须还能读，只切其余的。
- 布局先让（换行、折起、拿掉、缩短），文字最后才切。
- 不要切数字、状态，或名字里用来和邻居区分的那一段。
- 每段被切过的文字都要能读全：悬停或聚焦、触屏上的点按、以及读屏。
- 提示「还有更多」，并且只在确实还有的时候提示。
- 用最长的真实数据和译文来测，不要只看示例文案。

官方 Prompt 还要求：改动落在共享组件、样式和 token 上（文字、列表行、表格单元格、Tab、菜单、选择器、Tooltip、按钮、卡片），让所有用法一起修好，然后再改各屏自己拼出来的部分。

### 诊断表

改代码之前交一张表，一行一处放不下的地方（来自官方 Prompt）：

| 位置 | 组件 | 现在怎么截、在什么宽度 | 丢掉了什么 | 做法（1a–1g） | 改共享组件还是只改这一屏 |

共享改动（改了哪个组件、样式或 token）和单页改动分开列，并说明每项共享改动还会在别处修好什么。问要改哪几行，只改点头的那些。

### 改完怎么验

这些来自官方 Prompt。

- 把每个主界面从最宽拖到最窄，并试一次手机：让位顺序和事先写的一致，文字只在这之后才截。
- 姓名、标题、文件名和编号填上最长的真实值；换成最长的译文；产品若有从右向左的语言，也切过去。
- 每一组相似条目（发票、文件、版本）在最窄宽度下仍能彼此分开。
- 悬停并聚焦每一处被截断的文字：Tooltip 出现在旁边，不久就到，下一个立即出现；放得下的文字一个都没有。
- 每一排 Tab、chip、列表和菜单都滚到两端：渐隐只出现在还有内容的一侧，选中的 Tab 不落在渐隐里，箭头能用。
- 任何宽度下，数字、状态和日期都没有被截断。
- 读屏能读出每个被截断元素的全文。

## 实现要点（示例实现，非原帖代码）

下面把官方 Prompt 里的默认值收成常量，并给出中间省略、滚动渐隐、按需 Tooltip 和数字简写的例子。这是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有对应组件时，把这些行为并进现有实现。渐隐宽度、容器查询的断点、多行摘要的行数，来源都没有规定，下面的数字只是例子。

```ts
export const TEXT_OVERFLOW = {
  /** 官方 Prompt：首次悬停等 300–500ms。键盘聚焦、以及列表里的下一个，不等待。不要再取一个区间外的毫秒数。 */
  firstTooltipDelayMs: { min: 300, max: 500 },
  /** 数字放不下时先缩到大约原来的 85%，再改紧凑格式。85% 来自官方 Prompt。 */
  figureScale: 0.85,
} as const;

/** 按字素簇切开，避免把组合 emoji 拆成字节或码元。 */
export function graphemes(value: string): string[] {
  const Segmenter = Intl.Segmenter;
  if (Segmenter) {
    return [...new Segmenter(undefined, { granularity: "grapheme" }).segment(value)].map(
      (part) => part.segment,
    );
  }
  return Array.from(value);
}

export type OmitWhere = "start" | "middle" | "end";

/** 在开头、中间或结尾省掉。maxGraphemes 含省略号；具体留多少由容器宽度决定，来源没有固定字数。 */
export function omitText(value: string, maxGraphemes: number, where: OmitWhere): string {
  const parts = graphemes(value);
  if (maxGraphemes < 2 || parts.length <= maxGraphemes) return value;
  const budget = maxGraphemes - 1;
  if (where === "end") return parts.slice(0, budget).join("") + "…";
  if (where === "start") return "…" + parts.slice(parts.length - budget).join("");
  const tail = Math.floor(budget / 2);
  const head = budget - tail;
  return parts.slice(0, head).join("") + "…" + parts.slice(parts.length - tail).join("");
}

/** 同组条目开头有多长是重复的。省不省、省多长由调用方按重复区间决定，这里不设阈值。 */
export function sharedPrefixLength(values: readonly string[]): number {
  const lists = values.map(graphemes);
  if (lists.length === 0) return 0;
  const limit = Math.min(...lists.map((list) => list.length));
  let index = 0;
  while (index < limit && lists.every((list) => list[index] === lists[0][index])) index += 1;
  return index;
}

/**
 * 给人眼核对的编号：保留首尾若干组，中间整组换成省略号。
 * split 用字符串里已有的分隔（空格、连字符）；keepEnds 留几组由产品定，来源只要求留两端、不切半组。
 */
export function omitMiddleGroups(value: string, split: RegExp, keepEnds = 1): string {
  const groups = value.split(split).filter((group) => group.length > 0);
  if (groups.length <= keepEnds * 2) return value;
  const separator = value.match(split)?.[0] ?? " ";
  return [...groups.slice(0, keepEnds), "…", ...groups.slice(-keepEnds)].join(separator);
}
```

```css
/* 末尾省略（Prompt 1g）。min-width: 0 要加到装文字的 flex / grid 子项上，否则子项不缩小。 */
.clip-end {
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

/* 长链接、无空格字符串在盒子里断开，不把卡片撑宽。行数是示例。 */
.unbroken {
  min-width: 0;
  overflow-wrap: anywhere;
}
.preview {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: var(--preview-lines, 3);
  line-clamp: var(--preview-lines, 3);
  overflow: hidden;
}

/* 渐隐只由 data 属性打开：还有更多才加，滚到尽头就去掉。--fade 的长度是示例。 */
.scroll-fade {
  --fade: 1.75rem;
  overflow: auto;
}
/* 纵向列表把 to right 换成 to bottom；data 属性已经同时看了两条轴。 */
.scroll-fade[data-more-end="true"] {
  mask-image: linear-gradient(to right, #000 calc(100% - var(--fade)), transparent);
}
.scroll-fade[data-more-start="true"] {
  mask-image: linear-gradient(to right, transparent, #000 var(--fade));
}
.scroll-fade[data-more-start="true"][data-more-end="true"] {
  mask-image: linear-gradient(
    to right,
    transparent,
    #000 var(--fade),
    #000 calc(100% - var(--fade)),
    transparent
  );
}

/* 纵向菜单里的长名称：只有被截断的行才在行末渐隐。1.5rem 是示例，方向按书写方向走。 */
.menu-row {
  min-width: 0;
  overflow: hidden;
  white-space: nowrap;
}
.menu-row[data-cut="true"] {
  --row-fade: 1.5rem;
  mask-image: linear-gradient(to right, #000 calc(100% - var(--row-fade)), transparent);
}
[dir="rtl"] .menu-row[data-cut="true"] {
  mask-image: linear-gradient(to left, #000 calc(100% - var(--row-fade)), transparent);
}

/* 让位顺序写在组件上，看组件自己的宽度，不看视口。36rem 只是示例断点。 */
.billing {
  container-type: inline-size;
}
@container (max-width: 36rem) {
  .billing .switcher-label,
  .billing .secondary-label,
  .billing .compare-note,
  .billing .row-avatar { display: none; }
  .billing .status-pill {
    position: relative;
    width: 0.5rem;
    height: 0.5rem;
    padding: 0;
    border-radius: 999px;
  }
  /* 色点表达状态；原文移出视野，读屏仍能读到。示例写法。 */
  .billing .status-pill .label {
    position: absolute;
    width: 1px;
    height: 1px;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
  }
}
.figure--tight { font-size: 0.85em; }
```

```ts
const EDGE_PX = 1;

/**
 * 横向渐隐跟着 scrollLeft 更新。纵向列表改用 scrollTop / scrollHeight，并把渐变改成 to bottom。
 * 文字截断另算：每个宽度量一次，不要在这个滚动回调里重切字符串。
 */
export function syncScrollFade(el: HTMLElement): void {
  el.dataset.moreStart = String(el.scrollLeft > EDGE_PX);
  el.dataset.moreEnd = String(el.scrollLeft + el.clientWidth < el.scrollWidth - EDGE_PX);
}

/** 选中项完整露出，并离开渐隐带。fadePx 取元素上 --fade 算出来的像素，不是来源规定的常数。 */
export function revealClearOfFade(scroller: HTMLElement, item: HTMLElement, fadePx: number): void {
  const host = scroller.getBoundingClientRect();
  const box = item.getBoundingClientRect();
  if (box.left < host.left + fadePx) scroller.scrollLeft -= host.left + fadePx - box.left;
  else if (box.right > host.right - fadePx) scroller.scrollLeft += box.right - (host.right - fadePx);
}

/**
 * 单行用官方 Prompt 的 scrollWidth > clientWidth。
 * multiline 时改看 scrollHeight，那是本仓库整理的多行 line-clamp 测法，Prompt 没有写这一条。
 */
export function isTextCut(el: HTMLElement, multiline = false): boolean {
  if (multiline) return el.scrollHeight > el.clientHeight + EDGE_PX;
  return el.scrollWidth > el.clientWidth + EDGE_PX;
}

/**
 * 列表内的 Tooltip 延时。第一次悬停取 300–500ms 区间的下沿；
 * 已经显示过一个、或键盘聚焦，则返回 0。离开整列时把 warm 清掉。
 */
export function tooltipDelayMs(warm: boolean, fromKeyboard: boolean): number {
  if (fromKeyboard || warm) return 0;
  /* 示例取 Prompt 区间的下沿。取 300–500 之间即可，不要写成来源没有的第四个数字。 */
  return TEXT_OVERFLOW.firstTooltipDelayMs.min;
}

/** 优先用项目自己的数字格式。下面是平台回退：compact，一位小数，对应 Prompt 里的 €128.4k 这种写法。 */
export function compactFigure(value: number, locale: string, currency?: string): string {
  return new Intl.NumberFormat(locale, {
    notation: "compact",
    maximumFractionDigits: 1,
    ...(currency ? { style: "currency" as const, currency } : {}),
  }).format(value);
}
```

被截断的节点保留全文，例如 `aria-label` 设成原文，或在旁边放一段视觉上隐藏的全文，供复制、搜索和读屏。`omitText`、`syncScrollFade`、`isTextCut`、`tooltipDelayMs`、`compactFigure` 只是把上面的规则收成可运行的例子：宽度变化时量一次，用元素自己的 `font`（读 computed style，或让文字直接放进该元素再看 `scrollWidth`），不要引入量文字的库。

## 可直接用的 Prompt（精简版）

> When a label, a name, a number, or a row of items can be longer than the room it gets — at any width, in any language, with real data — do not end everything with an ellipsis. Decide what the reader must still tell apart, let lower-priority layout give way first, and only then shorten text where the loss is smallest. The full value stays reachable. Diagnose first, and change only the rows I approve. Work in my existing components, styles and tokens. Do not add a dependency or a text-measuring library unless I ask. Do not change copy, data or layout where everything already fits.
>
> Look through names and titles, identifiers that share a start, rows of tabs and filters, lists and tables, menus and selects, numbers and dates, buttons and status pills, and long text with URLs or no spaces. Note what is cut today, at what width, what is lost, and whether the full text can be reached.
>
> Use the reference file for the fixes: omit the repeated part of similar strings (start, middle or end; checked codes keep both ends and drop whole groups; measure in the element's font, by grapheme, once per width; keep the full value for copy, search and screen readers). Fade a scrolling edge with mask-image only while more content sits beyond it; scroll a row of tabs as a whole, keep the chosen item clear of the fade, and put a quiet arrow on the cleared edge rather than a floating round button. Toolbars and nav bars fold overflow into a More menu, last first; breadcrumbs keep the first and the last two; avatar stacks show a few plus a +N. Show a tooltip only when text is actually cut, just above it and aligned to its start, after 300–500ms on the first hover and at once for keyboard focus or the next item in the list; on touch, use a long press, a detail view or tap-to-expand. Before clipping, step components back in an order written on the component and driven by container queries: avatar switcher, shorter placeholder, icon-only secondary buttons, a wrapping title, hidden secondary details, status dots. Never cut a number or a date — shrink a figure to about 85%, then a compact format from my formatters, with the exact value in the tooltip and the accessible name; figures in one row or column change together. Clamp multi-line previews and offer Show more where the rest may be wanted. Break long unbroken strings with overflow-wrap: anywhere, and give text flex and grid children min-width: 0. Follow writing direction for the ellipsis, and do not split an emoji sequence. Use a plain end ellipsis only where the start is what matters, plus the tooltip above.
>
> Before changing anything, give me one table, one row per place: Where, Component, What is cut now and at what width, What is lost, Fix (1a–1g), Shared or local. List shared component or token changes separately, and say what else each one also fixes. Ask which rows to change. Afterwards, run the checks in the reference file.

上面是改写，不是原文。完整 Prompt 见[作者回复](https://x.com/Kubai087/status/2130106349631815799)和[作者站点](https://vibedesign.tips/zh/029-text-overflow/)。

## 常见错误

- 相近的编号、文件名一律在末尾加省略号，列表里只剩相同的开头，草稿和签署版分不出来。
- 银行账号、卡号、密钥从一组数字中间切开，或只留开头、丢掉用来核对的尾号。
- 视觉上省略了，复制、搜索或读屏也只剩截断后的字符串。
- 按字节或码元截断，把组合 emoji 拆开。
- 长列表在每一帧里重算截断，而不是每个宽度算一次。
- 金额、余额、指标或日期用省略号裁掉一位，量级被看错。
- 同一行或同一列的数字，有的缩了、有的改了简写，没法并排比较。
- 每个标签裁成半截词；或者能滚动，却没有渐隐，又或者滚到底了遮罩还在。
- 横向滚动只留给 Shift + 滚轮，没有箭头，也没有考虑触屏。
- 箭头做成一颗悬浮的圆按钮，或选中的 Tab 停在渐隐里。
- 菜单每一行都用长短不一的省略号，而不是在行末渐隐。
- 放得下的文字也弹出 Tooltip；相邻两项之间还要再等一次延时。
- Tooltip 出现在光标下方，挡住下一行，或跑出视口。触屏上没有长按、展开或详情可以看全文。
- 容器一窄，标题、按钮、搜索、状态和列表名一起变成省略号，没有先让次要信息退场。
- 让位只跟视口宽度走，宽屏里的窄栏没有同样的密度。
- 工具栏做成横向滚动，而不是把放不下的项收进「更多」。面包屑每一级都裁短。
- 多行简介没有行数上限，或读者可能还想看时没有展开。
- 长 URL 或无空格字符串把卡片撑宽；装文字的 flex / grid 子项没有 `min-width: 0`。
- 从右向左的文字，省略号仍停在右侧。
- 用 Tooltip 代替把布局改好，或去加一个量文字的库。
- 本来放得下的区域也被改了文案、数据或布局。
- 还没对诊断表点头就开始改；或把只在约 73 秒演示视频里出现的细节写成规则。
- 把介绍帖的四条、站点的展开和 Prompt 的默认（300–500ms、约 85%、两行标题）混成一套新数。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2130102559582933352 （2026-12-08 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-07）
- Prompt 回复：https://x.com/Kubai087/status/2130106349631815799 （2026-12-08 01:05:03 UTC）
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/029-text-overflow/
- 英文页同一条：https://vibedesign.tips/029-text-overflow/ （标题 Four ways to handle content that runs out of room）
- 站点正文提到的系列 026（浮层边缘避让）、025（悬停延时），本分支基于 main，这两条尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 73 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `TEXT_OVERFLOW`、`omitText`、`omitMiddleGroups`、`syncScrollFade`、`tooltipDelayMs`、`compactFigure` 和 CSS 片段，以及把 Prompt 的区间收成常量，是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
