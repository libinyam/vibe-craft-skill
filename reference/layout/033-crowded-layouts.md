# 033 · 复杂内容的 4 个布局技巧
**Four layout techniques for complex content**

> 分类：布局 Layout · 原帖：[2026-12-17](https://x.com/Kubai087/status/2133726438163374159) · Prompt：[作者回复](https://x.com/Kubai087/status/2133730931458629696) · 演示：[作者站点](https://vibedesign.tips/zh/033-crowded-layouts/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。四条原则来自介绍帖，帖里没有倍数、线宽和角落分工。站点把每条写具体了，并用一家线上咖啡店工具里的通知设置、任务看板、航班行程和项目卡片做对照，另有一节对齐细节。Prompt 里的诊断范围、底色拉出的做法、安静标题、同心圆角的两句例外、容器查询、诊断表和验收清单会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-18 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-17。Prompt 回复为 2026-12-18 01:07:51 UTC。介绍帖附 47 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[复杂内容的 4 个布局技巧](https://vibedesign.tips/zh/033-crowded-layouts/)」，英文页题为 [Four layout techniques for complex content](https://vibedesign.tips/033-crowded-layouts/)。本文中文标题用介绍帖，英文标题用英文页标题。技能页中文题是「元素很多时的 4 个布局技巧」，和介绍帖不一样。没有英文原帖。站点正文还指向系列 004、028、029。004 已在 main；028、029 尚未合入，下文不搬它们的正文。回复帖与作者站点、技能页上的 Prompt 是同一则。

## 原理

一个界面要放下很多信息时——详情面板、任务卡片、设置页、表单——介绍帖要讲的是：信息结构比较复杂时，怎么把层级看清楚。站点补了常见写法，尤其是 AI 生成的界面：每条事实写成一行「标签：值」，每一段套一个外框再配一个标题，所有操作排成一排同样大小的按钮。元素都在，界面却显得挤。

站点把原因说成：挤，通常不是因为元素太多，而是看不出结构。哪些信息属于一组，哪些东西每次都在同一个地方，组与组的界线在哪里，每类信息用什么形式呈现。介绍帖收成四条，由轻到重、由位置到组件：

1. **用够用的最弱方式分隔。** 留白、分割线、底色、外框，强度依次增加。从轻到重试，够用就停。外框只留给可以单独操作的对象。
2. **让位置承担含义。** 同一类信息固定放在同一个位置。介绍帖举的例子是卡片的四个角：记住位置之后，扫一眼就能找到。
3. **把零散的信息组织成块。** 短小、同类、通常一起看的信息合成一块，分列排布。长内容单独占一行。
4. **让组件匹配信息的类型。** 一组人用头像组，比例用进度条，可修改的状态用选择器。操作按使用频率分出主次。介绍帖写到这里，用「如此这般」带过，并说明改造 Prompt 可以复制。头像组怎么收起、按钮怎么分级，在站点和 Prompt 里。

对齐、深色模式和从右向左，不在介绍帖的四条里。站点把它们放在「其他常见对齐细节」。Prompt 的第 5 节写对齐，第 7 节的检查项才写深色模式和阅读方向。下面按这个分工写。

这是改产品里已经挤在一起的界面，先盘点、等确认，再改。改的是位置、分组和分隔，不改文案、数据和功能。沿用现有组件、图标、菜单、头像、提示文字和设计 token。平台做得到的（CSS grid、subgrid、容器查询）先用平台。没问过就不要加依赖或新的组件库，也不要另做一页演示。

站点把嵌套圆角指向系列 004，把表格等宽数字指向系列 028，把截断文字指向系列 029。004 在本仓库；028 和 029 本分支没有。下文只保留站点点名的那一句，不展开后两条。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt，站点的「交给 AI」是同一段要求的概述。站点点名可以把 Prompt 交给 Claude Code、Codex、Cursor、WorkBuddy 等工具；Prompt 自己没有写工具名单。

动手之前，找出元素最密的界面：详情面板和抽屉、列表和看板卡片、字段很多的表格行、设置页和个人页、仪表盘卡片、表单、页头和工具栏、对话框。Prompt 的范围是「十几个或更多元素挤在一小块区域里」。每一处记下每个元素现在在哪（标题、编号、状态、负责人、成员、日期、标签、数量、进度、描述、文件、操作、元信息），并记下：

- 哪些事实是一行一个「标签：值」；
- 有多少按钮共用一个权重，主操作在哪；
- 各部分怎么分开：外框、框中框、线、底色、只为外框命名的标题。

用几行说清发现。改之前先给一张表，一行一个界面：

| Screen | Elements | Separation now -> proposed | Fixed places | Blocks | Components | Shared or local |

共享改动和单页改动分开列。共享改动要写清落在哪个组件、布局原语或 token 上，以及同一改动还会修好别处的什么。问清楚改哪几行。只改点头的那些。

先改共享的面板、卡片、列表行、属性列表、工具栏、分区和分割线，让所有用法一起变；各界面自己拼出来的，再单独改。

### 介绍帖的四条

介绍帖只有上面那 4 句，没有「大约 2 倍」、1px、四角分别放什么、列数和「+N」。下面各节的数和例子，来自作者站点、官方 Prompt，或两边都有。用词不一样的地方分开写。

### 用够用的最弱方式分隔

留白、线、底色、外框都能把内容分开。强度往上走，干扰也往上走。分隔本身不传递信息。外框还会让人以为框里是一个可以单独操作的对象。从轻到重试，够用就停。

| 方式 | 强度 | 做法 | 来源 |
|---|---|---|---|
| 留白 | 最轻，默认 | 组与组的间距明显大于组内间距，大约 2 倍。不必加线 | 站点与 Prompt |
| 分割线 | 轻 | 只在同一组的条目之间画很淡的 **1px** 细线。条目带图标时，线从文字起画。组与组之间仍靠留白，不画更粗的线 | 站点与 Prompt。颜色没有给色值，只要求淡 |
| 底色 | 中 | 一组内容必须明显独立时再用，例如属性面板、侧栏分区、设置分组。块内可以有分割线，不再套外框 | 站点与 Prompt。左边线的说法见下 |
| 外框 | 最重 | 只留给本身就是一个对象的东西 | 对象名单两边用词不同，见下 |

底色里的文字怎么对齐，两边没有写成同一句。中文页写：文字和外部标题保持同一条左边线。英文页写：框内文字和外部标题的左缘对齐。Prompt 写：文字保持面板的左缘，做法是把底色按它自己的内边距向外拉。标题的左缘和面板的左缘不一定是同一条。实现时选一种，并说明选的是哪句。

外框留给谁，名单也不一样。中文页：输入框、可选或可拖拽的卡片、附件、浮层。英文页：inputs, selectable or draggable cards, attachments, popovers。Prompt：inputs, selectable or draggable cards, files, popovers。不要把「附件」和 files 合成一个来源里已经共用的词。框里只是文字或一组属性时，站点说去掉外框通常更清楚。

同一区域只用一种分隔，不要框中框。内容已经说明自己是什么时，去掉只为外框命名的标题。Prompt 多了一句：内容需要标题时，保留安静的标题。站点没有这句。

列表：行与行用线分开，选中行用底色标出，不要每行都套卡片外框。例外是这些卡片本身要被拖拽，或被当成对象来选。中文页把例外写成「拖拽或单选」。英文页和 Prompt 写成 dragged or picked as objects。

嵌套容器的圆角保持同心：内圆角 = 外圆角 − 两者间距。站点指向系列 004，004 在本仓库。Prompt 另有两句，站点没有：圆角控件贴在角上时，用这个内圆角做成一个圆；一件东西如果离边缘至少有一个外圆角那么远，就不必再套这条公式。

站点的通知设置演示：改前每一组一圈外框，每一行再一圈描边。改后组与组靠留白，行与行靠细线，「Quiet hours」用浅底色分开，只有两个时间输入框还留着外框。这是演示，不是每张设置页都得出现两个时间框。

### 让位置承担含义

人找常用信息，靠的是位置，不是逐行读。位置一旦有了含义，「状态：」「负责人：」这类前缀就是噪声。四角最好记。站点与 Prompt 写的是同一套：

- **卡片和列表行：** 左上是它是什么（标题）。右上是现在怎么样（状态或优先级）。右下是负责人或下一步操作。左下是日期、编号这类辅助信息。
- **面板、抽屉、对话框：** 左上是编号或面包屑。右上是工具按钮和关闭。右下是固定底栏里唯一的主操作。
- 同一类信息在每个界面都占同一个位置。值本身已经说清含义时，去掉前缀。单看值会认错时，才留标签。

站点的任务看板演示：改前每张卡片把每个字段写成一行「标签：值」，「In progress」列里每张卡还重复写着 “Status: In progress”。按四角排、去掉多余标签之后，每张卡从六行收到两行，两列共十个任务能在一屏里看完。介绍帖只说了「卡片的四个角」，没有这组行数。

### 把零散的信息组织成块

扫读的单位是组，不是单个元素。贴在一起的短事实会被看成一块。Prompt 用「十四行收成三个阅读单位」说明这一点。站点的航班演示改前也是十四行，但没有把改后写成 “three units”。不要把下面的航线字段清单说成 Prompt 已经列过。

短的、同一类的、通常一起看的事实，放进同一个信息块：两到三列，标签在上、值在下，列与列对齐，块里不再套小框。原先散在标签行、一行行的列表和底部的短事实，收进这个块。

哪些字段算「短事实」，两边的例子不一样。站点举的是状态、日期、负责人、数量。Prompt 举的是 status, priority, owner, members, dates, progress, amounts。按界面上真实有的那些收，不要合成第三份名单。

长文本单独占一整行。站点点名描述和备注。文件、图片和关联项并排成小块。

容器变窄时，从三列降到两列，再降到一列，不要把文字截断。Prompt 点名用容器查询来降列。站点把「怎么处理截断」指向系列 029。029 不在本分支，截断的做法不在这里展开。

块内：各列左边线对齐，标签和值的字号、颜色一致。这句是站点的。Prompt 写 columns aligned，没有再规定字号和颜色。

站点的航班演示：出发地、目的地、起降时间和飞行时长合成一张航线卡片；航班号、航站楼、登机口、登机时间、座位和行李收进三列两行的信息块；备注单独一行。字段名单只在站点。

### 让组件匹配信息的类型

同一条信息可以是文字、图形或控件。先看它是哪一类，再选更紧凑、更好认的形式。操作按使用频率分主次。换组件的前提是信息不丢：收起来的内容，悬停、点击、菜单或详情页还能到达，键盘和读屏也要能到。站点与 Prompt 都写了这条。

| 信息 | 站点 | Prompt |
|---|---|---|
| 一组人 | 头像组，只显示前几位，其余「+N」。悬停看完整名单。英文页作 listing everyone on hover | avatar stack with +N，the names on hover |
| 比例 | 短进度条，旁边写 “6 of 10” | a short bar with "6 of 10" |
| 可改的状态 | 选择器，既能显示又能直接改，旁边不必再放「编辑」。演示里写成下拉选择 | a select or menu，显示当前状态并切换它 |
| 一长串标签 | 只显示前几项，其余「+N」。标签用于筛选和辨认，用中性色 | the first few, in a neutral colour, then +N |
| 一排同样重的按钮 | 一个主按钮；两三个常用操作收成图标按钮，各有提示文字和无障碍名称；其余进「更多」。删除等危险操作在菜单里仍要二次确认 | 同一套。危险操作写的是 destructive actions in the menu keep their confirmation |
| 卡片上的「查看详情」 | 整张卡片就是链接 | the whole card is the link |
| 每个字段一个「编辑」 | 产品已经支持原地编辑的字段，不再逐个放编辑按钮 | fields that edit in place, where my product supports it |

进度那句改前的原文，中英文页不一样。中文页是「60%（10 个里程碑完成 6 个）」。英文页是 “60% (6 of 10 milestones done)”。Prompt 只写改后的短条和 “6 of 10”，没有引用那句括号。不要把两个括号合成一句。

「悬停看完整名单」和 “the names on hover” 也没有写成同一句。不要补成带职称的名片。选择器与 “select or menu” 同样分开留着：站点的演示用的是下拉，Prompt 允许 select 或 menu。

站点的项目卡片演示：五位成员变成前 3 个头像加「+2」；进度长句变成进度条；状态改成下拉；六个彩色标签收成三个中性标签加「+3」；六个同样大的按钮收成两个图标按钮、一个「更多」和一个主按钮。这是这一张演示卡上的数量，不是每张卡的定额。

### 对齐、深色模式与阅读方向

这些不在介绍帖的四条里。站点写成一节。Prompt 第 5 节写前四条，深色模式和从右向左放在第 7 节的检查项。

- **同一行里字号不同，按基线对齐。** 价格和单位、数值和涨跌、标题和「查看全部」在同一行时，用 `align-items: baseline`，不用顶对齐，也不用居中。站点与 Prompt 一致。
- **表格按内容对齐。** 名称、状态、日期等文字列左对齐。金额、数量等要比较大小的数字列右对齐，用等宽数字，小数位一致。表头跟随所在列，不要整表居中。等宽数字和统一小数位，Prompt 自己写了。站点把这件事指向系列 028。028 不在本分支。
- **并排卡片等高。** 同一排的卡片一样高，按钮钉在底部。各行必须对齐时用 CSS `subgrid`。站点举的是价格卡、功能卡，以及标题、价格、说明、功能列表这几行。Prompt 只写等高、按钮钉底、需要时用 subgrid。
- **少用居中。** 只用于一两行短内容，例如空状态标题、按钮文字。多行正文和列表左对齐。播放图标里的三角形，按几何居中会显得偏左，向右移大约自身宽度的 **1/6**。站点与 Prompt 都有这句，没有给像素。
- **深色模式与阅读方向。** 站点把它写成规则：深色模式下底色和细线仍要看得出；从右向左的语言，四个角镜像。Prompt 没有放进第 5 节，放在做完后的检查里：Dark mode keeps the fills and lines visible; right-to-left languages mirror the corners.

### 做完核对

这些是 Prompt 第 7 节的检查项。每个元素还在，或者悬停、点击、菜单一步就能到；键盘和读屏也能到。同类信息在每个界面的同一个角；每个面板只有一个主操作。最窄宽度下，信息块会降列，文字没有被截断。数一遍改前改后的外框，没有框中框。深色模式下底色和线还看得见。从右向左时，四角跟着镜像。

## 实现要点（示例实现，非原帖代码）

下面把站点和 Prompt 已经写明的关系收成样式：组间距大约是组内的 2 倍、1px 细线、底色按自身内边距外拉、基线对齐、等宽数字、subgrid、播放三角形平移大约 1/6、容器变窄时降列。色值、断点和图标列宽来源都没有给，代码里标了「示例」。项目已有面板、卡片、列表行时，把行为并进现有组件。底色外拉是 Prompt 的读法；站点只要求文字和外部标题的左边线对齐。40% 一类的冲突这里没有：这条没有两套互相打架的长度上限。

```css
/* 组间约为组内的 2 倍。2 倍是站点与 Prompt 的关系，具体 token 用项目自己的。 */
.stack {
  --space-in: var(--space-2, 8px);
  --space-group: calc(var(--space-in) * 2);
  display: flex;
  flex-direction: column;
  gap: var(--space-group);
}

.group {
  display: flex;
  flex-direction: column;
  gap: var(--space-in);
}

/* 1px 是来源里的数。线有多淡，来源没给色值，--hairline 用项目的淡色 token。 */
.group .row + .row {
  border-top: 1px solid var(--hairline);
}

/*
 * 示例读法：图标和文字分成两列，线只画在文字列上，于是从文字起笔。
 * 图标列多宽，来源没写。
 */
.row {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  column-gap: var(--space-in);
}
.row + .row .row-text {
  border-top: 1px solid var(--hairline);
}

/*
 * Prompt：底色按它自己的内边距向外拉，文字仍贴着面板左缘。
 * 站点没有写这个拉法，只要求和外部标题的左边线对齐。
 * 标题如果另有缩进，两条左缘不是同一条，调用方按确认结果选。
 */
.panel { padding: var(--pad, 16px); }
.standout {
  margin-inline: calc(var(--pad, 16px) * -1);
  padding-inline: var(--pad, 16px);
  background: var(--fill-pale);
}

.list-row { border-bottom: 1px solid var(--hairline); }
.list-row[aria-selected="true"] { background: var(--fill-pale); }

.price-row,
.stat-row,
.section-head { display: flex; align-items: baseline; gap: var(--space-in); }

.table-text { text-align: start; }
.table-num {
  text-align: end;
  font-variant-numeric: tabular-nums;
  font-feature-settings: "tnum" 1;
}

/* 并排卡片等高，按钮钉在底部。subgrid 用于各行必须对齐时。 */
.card-row {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  grid-template-rows: auto auto 1fr auto;
}
.card {
  display: grid;
  grid-template-rows: subgrid;
  grid-row: span 4;
}
.card .actions { align-self: end; }

/* 来源：向右大约自身宽度的 1/6，没有像素。100% 指这个三角形自身。 */
.play-glyph { transform: translateX(calc(100% / 6)); }

/*
 * 容器变窄：三列、两列、一列。Prompt 点名容器查询。
 * 下面两个宽度是示例，来源没有断点。
 */
.facts {
  container-type: inline-size;
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: var(--space-in);
}
@container (max-width: 36rem) {
  .facts { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@container (max-width: 22rem) {
  .facts { grid-template-columns: minmax(0, 1fr); }
}
.facts .notes { grid-column: 1 / -1; }
```

同心圆角沿用系列 004：内圆角 = 外圆角 − 间距。Prompt 的两句例外不要写进 004 的公式里当成 004 已经有的规则：贴角的圆形控件用这个内半径做圆；离边缘至少有一个外圆角那么远的元件，不必再递减。

整张卡片当链接时，卡片本身是那个链接，不要再留一颗「查看详情」。收进「+N」或「更多」的内容，悬停、点击或菜单要能打开，并且键盘和读屏到得了。图标按钮带提示文字，同时有无障碍名称。

## 可直接用的 Prompt（精简版）

> Rearrange the crowded screens already in this product: detail panels and drawers, list and board cards, settings and profile pages, dashboard cards, forms, headers, toolbars, and dialogs, wherever many elements share a small area. The usual build writes every fact as its own "Label: value" line, puts a box and a heading around every part, and gives every action the same button weight. The elements are there; the structure is not. Four principles: separate each group with the weakest means that still works; keep the same kind of fact in the same place; gather short facts of one kind into a block; match the component to the kind of information. Folding something away is fine only when hover, click, a menu, or the detail page can still reach it, including for keyboard and screen readers. Do not change copy, data, or features. Edit the code where it already lives. Do not add a demo page, a dependency, or a component library unless I ask.
>
> Look first. For each dense screen, list the elements and where they sit, which facts are one "Label: value" row each, how many buttons share one weight, and how the parts are separated. Tell me in a few lines. Before editing, give one table with columns Screen, Elements, Separation now to proposed, Fixed places, Blocks, Components, and Shared or local. List shared changes apart from per-screen edits, and say what each shared change also fixes. Ask which rows to change. Change only those. Start with the shared panel, card, list row, property list, toolbar, section, and divider, then the screens that build their own. Use the components, icons, menus, avatars, tooltips, and tokens already here. Prefer CSS grid, subgrid, and container queries before new code.
>
> Separation, lightest that works. The gap between groups is about twice the gap inside a group. That ratio is on both the author site and the prompt, and it is the default. A faint 1px hairline goes only between items of one group, and starts at the text when the item has an icon. No heavier line between groups. The source does not give a colour for the line. A pale fill is for one group that must stand apart, such as a properties block, a sidebar section, or a settings group. Lines may sit inside it. A border does not. The Chinese page says the text keeps the same left edge as the outer heading. The prompt says the text keeps the panel's left edge, by pulling the fill out by its own padding. Those edges are not automatically the same. Report which one you used. Borders only around things that are objects on their own. The site says inputs, selectable or draggable cards, attachments, and popovers. The prompt says inputs, selectable or draggable cards, files, and popovers. Do not merge "attachments" and "files". One kind of separation per area. No box inside a box. Drop a heading whose only job is to name a box when the content already says what it is. The prompt also says to keep a quiet heading where the content needs one. The site does not add that sentence. List rows are divided by lines, with a fill on the chosen row, rather than a bordered card on every row, unless the cards are dragged or picked as objects. The Chinese page writes that exception as 「拖拽或单选」. Nested containers keep concentric corners: inner radius equals outer radius minus the gap. That formula is also tip 004, which is in this repo. Two further sentences are only in the prompt: a round control in a corner is a circle of that radius, and a piece set at least one corner radius in from the edge does not have to follow the formula.
>
> Fixed places. On a card or list row: what it is at the top left, how it stands at the top right, the owner or next action at the bottom right, the date and ID at the bottom left. On a panel, drawer, or dialog: the ID or breadcrumb at the top left, the tools and close at the top right, the one main action at the bottom right in a footer that stays put. The same kind of fact keeps that corner on every screen. Then drop a "Status:"-style prefix when the value already says what it is. Keep the label when the value alone is ambiguous.
>
> Blocks. Short facts of one kind that are read together go in one block of two or three columns, label above value, columns aligned, no box inside the block. The site's examples are status, date, owner, and counts. The prompt's examples are status, priority, owner, members, dates, progress, and amounts. Do not merge those lists into a third list. Pull in short facts that were scattered across a tag row, a stack of lines, and the footer. Descriptions and notes get a full row. Files, images, and linked items sit side by side as tiles. As the container narrows, drop to two columns, then one, instead of cutting the text. The prompt names container queries for that drop. The site points the truncation itself at series 029, which is not on this branch. Do not import 029's rules from memory.
>
> Components. A set of people becomes an avatar stack of the first few, then +N. The site says hover shows the full list. The prompt says the names on hover. A ratio written out as a sentence becomes a short bar with "6 of 10". The Chinese page's before-text is 「60%（10 个里程碑完成 6 个）」. The English page's is "60% (6 of 10 milestones done)". Do not merge those parentheticals. An editable status becomes a control that both shows it and changes it. The site says a select, and its demo uses a dropdown. The prompt says a select or a menu. Many coloured tags become the first few, in a neutral colour, then +N. A row of equal buttons becomes one main button, two or three icon buttons for frequent actions, each with a tooltip and an accessible name, and a More menu for the rest. Destructive actions in that menu keep their confirmation. A "View details" button on a card goes away: the whole card is the link. Per-field Edit buttons go away where this product already edits in place. The site's project-card counts (five people as the first three plus "+2", six coloured tags as three neutral tags plus "+3", six equal buttons as two icon buttons, a More menu, and one main button) illustrate that one demo. They are not a quota.
>
> On the same screens, text of different sizes in one row aligns on the baseline, not the top or the centre. The examples are a price and its unit, a figure and its change, and a title with a "View all" link. In tables, text columns align left and number columns align right, with tabular figures and the same number of decimals. Each header follows its column. Do not centre a whole table. The site points the tabular-figures sentence at series 028, which is not on this branch. Cards side by side share a height, with their buttons pinned to the bottom. Use subgrid where their rows must line up. Centre only one or two short lines, such as an empty-state heading or a button label. Body text and lists align left. Move a play triangle right by about a sixth of its width so it looks centred. The site states, as its own rule, that dark mode keeps fills and hairlines visible and that right-to-left languages mirror the four corners. The prompt puts those two lines in the final check, not in the alignment section.
>
> After the change, every element is still there, or one hover, click, or menu away, for keyboard and screen readers. The same facts sit in the same corners, and each panel has one main action. At the narrowest width, blocks drop columns and nothing is cut. Count the borders before and after. No box sits in a box. Dark mode keeps the fills and lines visible. Right-to-left languages mirror the corners.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/033-crowded-layouts/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2133730931458629696 。

## 常见错误

- 每一段都套外框，再配一个只是在给外框命名的标题。同一区域又用留白、又用线、又用外框。
- 列表的每一行都是一张带边框的卡片。这些行既不能拖，也不是要被当成对象选中。
- 组与组的间距和组内间距差不多，却加了一条更粗的线来「分组」。
- 把「和外部标题对齐」和「按底色自己的内边距向外拉、贴着面板左缘」写成同一句。
- 把站点的「附件」和 Prompt 的 files 合成一个词。
- 输入框、可选卡片、附件或浮层的外框也去掉了。外框是留给这些对象的。
- 内容需要的标题也删了，却把「保留安静标题」说成站点已经写了。那句只在 Prompt。
- 把 Prompt 里贴角圆形控件、以及「离边缘至少一个外圆角就不必递减」写进系列 004，当成 004 的原文。
- 每个界面的状态、负责人、日期各放各的位置，旁边仍留着「状态：」这类值已经说清的前缀。值本身会认错时，前缀不该删。
- 十四行「标签：值」原样留着。短事实和长备注塞进同一个格子。块里面再套小框。
- 容器变窄时截断文字，而不降列。把系列 029 的截断规则写进本条。029 不在本分支。
- 把站点的短事实例子和 Prompt 的短事实例子并成一份新名单。
- 一群人写成一串名字，一个比例写成一句话，一个能改的状态旁边再放一颗「编辑」。
- 一排按钮一样大。图标按钮没有提示文字，或没有无障碍名称。菜单里的删除丢掉了确认。
- 卡片上留着「查看详情」，卡片本身不是链接。产品已经能原地编辑，每个字段仍有一颗「编辑」。
- 把演示卡上的「前 3 加 +2」「3 个标签加 +3」「两个图标按钮」当成每张卡的定额。
- 把中文页的「60%（10 个里程碑完成 6 个）」和英文页的 “60% (6 of 10 milestones done)” 合成一句。
- 同一行里大字小字顶对齐或居中对齐。表格整表居中。数字列左对齐，或没有等宽数字。
- 并排卡片高矮不一，按钮跟着内容长短上下飘。该对齐的行没有用 subgrid，却把 subgrid 用在并不需要对齐的行上。
- 多行正文居中。播放三角形按外接矩形的几何中心摆，看起来偏左。
- 深色模式下底色和细线看不清。从右向左时，四角仍按从左向右摆。
- 收进「+N」或「更多」的内容，悬停、点击、菜单和读屏都到不了。
- 还没列出现有界面、没等点头，就开始改。改了文案、数据或功能。没问过就加了组件库，或另做一页演示。
- 把只在 47 秒演示视频里的画面写成规则。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2133726438163374159 （2026-12-18 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-17）
- Prompt 回复：https://x.com/Kubai087/status/2133730931458629696 （2026-12-18 01:07:51 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/033-crowded-layouts/
- 英文页同一条：https://vibedesign.tips/033-crowded-layouts/ （标题 Four layout techniques for complex content）
- 站点上的技能页（同一则 Prompt；页面中文题为「元素很多时的 4 个布局技巧」）：https://vibedesign.tips/skills/kubai-crowded-layouts/SKILL.md
- 站点正文提到的系列 004（同心圆角）在本仓库：`reference/shape/004-concentric-radius-superellipse.md`。028（表格等宽数字）、029（截断）本分支基于 main，尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附 47 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的组间距、细线、底色外拉、基线对齐、等宽数字、subgrid、播放三角形和容器查询降列是本仓库整理 / 示例实现。断点 `36rem`、`22rem`，以及 `--space-in` 的 `8px` 回退、`--pad` 的 `16px` 回退，都不是来源里的数。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
