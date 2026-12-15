# 031 · AI Agent 的 5 种状态加载动画
**Loaders for an AI agent’s five states**

> 分类：交互 Interaction · 原帖：[2026-12-14](https://x.com/Kubai087/status/2132639274600222850) · Prompt：[作者回复](https://x.com/Kubai087/status/2132646228353851419) · 演示：[作者站点](https://vibedesign.tips/zh/031-agent-loaders/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖讲从数学曲线、物理和天体运动里找形状，并给了两条注意事项：每种状态是一组参数，形变按弧长逐点过渡。站点把五种状态、十二族曲线、对话卡片的排布和绘制细节写具体了。Prompt 里的默认值、诊断步骤、调参面板、减弱动效和读屏会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-15 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-14。Prompt 回复为 2026-12-15 01:17:38 UTC。介绍帖附约 33 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[AI Agent 的 5 种状态加载动画](https://vibedesign.tips/zh/031-agent-loaders/)」，英文页题为 [Loaders for an AI agent’s five states](https://vibedesign.tips/031-agent-loaders/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。站点正文还指向系列 017、028、030；本分支基于 main，这三条尚未合入。回复帖与作者站点、技能页上的 Prompt 是同一则。

## 原理

Agent 转起来的时候，读者最想知道它此刻在做什么：还在想，已经在调工具，还是停下来等自己。全程一个转圈，或者每换一步就换一个图标，状态分不清，过渡也是硬切。

介绍帖的办法是跳出界面，到数学曲线、物理和天体运动里找形状。那些图形多半由几条规则生成，很少重复，又因为顺着已有的规律，看起来有秩序。这和 Agent 从无序收到有序是同一类事。例子是洛伦兹吸引子：轨迹从乱，收到环结，再收到单环，对应思考、工作和等待。

介绍帖把做法收成两条，没有给点数和时长：

1. **每种状态是同一条曲线的一组参数。** 玫瑰线思考时 3 瓣；调用工具时 5 瓣，并且更快、还在转；等待确认时 4 瓣，并且放慢。
2. **形变要连续。** 前后两条曲线按弧长各取同样多的点，逐点过渡。任意两种形状都能变过去，不要换成另一张图。

作者站点把这件事写成一套画法：等大的方画布里，整条闭合曲线淡淡画成轨道，一个头部沿曲线匀速走，拖尾从轨道里长出来，越靠近头部越粗、越深。换状态不换组件，只改曲线参数、速度、旋转和轨道深浅。站点同时给了十二族，以及对话卡片里怎么摆。官方 Prompt 把同一套画法写成可执行的默认值，并要求先诊断、只改点头的地方。

这是改产品里已经在显示 Agent 进度的地方，不是另做一页演示。Prompt 要求加载动画只做一次，做成共享组件，所有进度出口共用；沿用现有组件、颜色和约定；没问过就不要加依赖或动画库；回合现在怎么排、回答现在怎么流式输出，先保持原样。布局建议是拿来对照的，不是默认套用。下面的数是演示里的默认，不是硬性指标。

站点把页面、列表的普通等待指向系列 017，把「新的一行不要把画面顶跳」指向系列 028，把回答本身的流式节奏指向系列 030。本分支基于 main，这三条尚未合入，作者站点有同一条。下文只记本条站点和本条 Prompt 写了的，不把那三条的正文搬过来。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt。动手之前，找出每一处 Agent 正在显示进度的地方：转圈、「Thinking…」一类标签、步骤和工具调用列表、审批、状态条、排队或限流，以及结束和失败时屏幕上有什么。再找出 Agent 实际会报出哪些事件（流式事件、工具起止、审批请求、报错）、框架、图标和颜色 token、暗色模式，以及减弱动效怎么处理。

每一处一行：在哪、现在显示什么、属于下面五种里的哪一种、缺了什么或不清楚什么。再为整个产品建议一种曲线，并说明为什么（见「怎么选一种」）。把现有回合和下一节的布局建议对比，列出差在哪、改了会得到什么。问清楚改哪几处、用哪一族、布局建议里要哪几条、要不要调参面板。面板只用来试运动，不拿来改文案。只改点头的那些。

### 五种状态

名字、看起来什么样、用在什么时候，来自作者站点。介绍帖正文举例只到思考、工作和等待；完成和出错的画法来自站点和 Prompt。介绍帖的标题写了「5 种」，但没有逐个命名 Done 和 Error。

| 状态 | 看起来 | 什么时候 |
|---|---|---|
| Thinking（思考） | 形状平稳，中速，不旋转 | 模型还在推理，还没开始执行 |
| Working（工作） | 形状更复杂，更快，常常在转 | 调用工具、读写文件、跑测试 |
| Waiting（等待） | 退回最简形状，变慢，轨道变淡 | 要用户确认、回答或选择，或正在排队 |
| Done（完成） | 加载动画淡出，原位逐笔写出对勾 | 单步完成，或整轮完成 |
| Error（出错） | 加载动画淡出，原位逐笔写出叉号，并轻晃一下 | 某一步失败 |

两边一致的映射：把流式事件、工具起止、审批和报错收进这五种，同一种状态始终长一样。某一步失败时先给 Error，再回到 Thinking 继续查；这一步失败不是整轮结束。

站点把 Done 写成「单步或整轮」都可以。Prompt 写了离开结束态时，符号淡出、曲线再回来，但没有规定「每一步成功都必须先把对勾播完，再进入下一步」。不要自己加这条顺序。

Prompt 第 2 节给了线条类曲线共用的运动默认（站点没有这张数表）。速度是单位 / 秒，旋转是弧度 / 秒，拖尾是占整条曲线的比例，轨道强度是另一条系数：

| 状态 | 速度 | 旋转 | 拖尾 | 轨道强度 |
|---|---|---|---|---|
| Thinking | 60 | 0 | 28% | 100% |
| Working | 96 | 0.9 | 22% | 100% |
| Waiting | 26 | 0 | 42% | 60% |

速度、旋转和轨道强度在切换时逐帧跟上，跟随量是 `min(1, dt × 7)`；进入 Error 时这个 7 再乘 16，进入 Done 时乘 4。头部不要跳。Prompt 没写 `dt` 的单位。站点没有这张数表。月相、三体、进动、洛伦兹、谐振图在 Prompt 里另有一套倍率，和这张表是什么关系，见「十二种曲线」。

### 一条曲线怎么画

这些数来自官方 Prompt。站点只描述到「淡淡的整条轨道、头部匀速、拖尾越靠近头部越粗越深」，以及「深浅用背景色和墨色混成实色，不用透明度」。

- 画布按 2 倍或 3 倍密度画，落在 **64** 单位的方块里，中心 **(32, 32)**。图形保持在中心半径 **26** 以内；线条族加上线宽大约到 **28**。各族占的地方一样大，边缘不被裁掉。
- 整条曲线是轨道：线宽 **2.8** 单位，墨色 **16%**。头部按弧长匀速走。曲线先按弧长重采样成 **240** 个等距点。
- 拖尾是一条线，拆成带圆头的短段，从尾（`s = 0`）画到头（`s = 1`）。深浅 `16% + 84% × s^1.6`，线宽 `2.8 + 2.4 × s^1.1` 单位。尾和轨道一样，头收到 **5.2** 单位。
- 深浅是背景色和墨色混出来的不透明色，不是把 alpha 降下去。圆头叠在一起时，接缝才不会堆出深色圆点。加载动画坐在哪块表面上，就按那块表面重混一次。暗色同样：用浅色正文墨色，按深色表面重混。
- 轨道的 16% 和上表的轨道强度是 Prompt 里的两行，调参面板也把它们分成两行。Prompt 没有写明相乘。站点只说等待时轨道变淡，和 60% 对得上。示例里用「16% × 强度」让等待更淡，并标明这是示例组合。
- 拖尾公式里的 84% 是 Prompt 写死的。调参面板可以单独改轨道色深。改了之后 84% 要不要变成「100% − 轨道色深」，Prompt 没有说。示例让拖尾从当前轨道色深长到满墨，以免滑块一动，尾和轨道脱开。

三体、进动、洛伦兹、谐振图在 Prompt 里另写了自己的拖尾长度，不要套上表的 28% / 22% / 42%。月相是实心，没有这条拖尾。

### 状态怎么切

形变的点数和时长，站点和 Prompt 一致：两条曲线都按弧长重采样成同样的 **240** 个点，**520ms** 内逐点过渡。Prompt 写缓动是 ease-out cubic，没有给贝塞尔控制点。任意形状都能这样变成任意形状，不要换图。介绍帖只说「同样数量的点」，没有写 240 和 520ms。

速度、旋转、轨道深浅用上一节的跟随量逐帧靠拢，不在切换的那一帧跳到新值。

完成和出错的时间轴，站点和 Prompt 没有写成同一句，不要合成第三条：

- 作者站点：加载动画先停，**240ms** 内淡出，随后 **420ms** 内逐笔写出对勾或叉号；叉号写完后横向轻晃一次。离开结束态时，符号淡出，曲线再浮现。站点没有给离开的时长，也没有给晃动的公式。
- 官方 Prompt：加载动画停止，**240ms** 内淡出；从 **140ms** 起，符号用 **420ms** 逐笔写出，线宽 **4.8** 单位，满墨。对勾的折线是 `(17, 33) → (27, 43) → (47, 22)`。叉号先 `(21, 21) → (43, 43)`，再 `(43, 21) → (21, 43)`。写完之后，叉号横向偏移 `1.6 × sin(2π × 7t) × e^(-7t)` 单位。离开时符号用 **160ms** 淡出，加载动画用 **240ms** 回来。
- Prompt 第 9 节的检查项又写：对勾或叉号开始写之前，加载动画已经不在了。这和第 3 节「140ms 就开始写、淡出却要 240ms」重叠。检查项和站点的「先淡出，再写出」更接近；第 3 节是重叠。实现时两套都列给读者，不要私自折中成一个来源里没有的时刻。

`t` 从写完的哪一刻起算、单位是不是秒，Prompt 没有写。

### 十二种曲线

左列「看起来」来自作者站点。右列参数来自官方 Prompt，形状顺序是思考 / 工作 / 等待。都画在 64 单位方块、中心 (32, 32) 里。Prompt 没有写出的方程（伯努利双纽线、内旋轮线的展开式、开普勒方程的迭代、洛伦兹微分方程）不要补成原文；示例里若用了标准式，会标明。

| 名称 | 站点：思考 → 工作 → 等待 | Prompt 的参数 |
|---|---|---|
| Rose（玫瑰线） | 3 瓣 → 5 瓣 → 4 瓣 | `r = 26 cos kθ`，`k` 为 3 / 5 / 2（3 瓣、5 瓣、4 瓣） |
| Lemniscate（双纽线） | ∞ → 旋转的 ∞ → 圆 | 伯努利双纽线，半宽 25.5；等待是半径 23 的圆。方程未给出 |
| Spirograph（繁花曲线） | 5 瓣 → 7 瓣 → 3 瓣 | 缩放到半径 26 的内旋轮线，`(R, r, d)` 为 `(5, 3, 5)` / `(7, 4, 6)` / `(3, 1, 1.2)` |
| Knot（环面结） | 三叶结 → 4 瓣 → 圆 | `x = s(sin t + 2 sin pt)`，`y = s(cos t − 2 cos pt)`。`p = 2, s = 8.6` / `p = 3, s = 8.4` / 一个圆（半径未给） |
| Superellipse（超椭圆） | 圆角方形 → 星形线 → 圆 | x、y 各自取绝对值后的 n 次方相加等于 1。`n = 4` 半径 22 / `n = 2/3` 半径 26 / `n = 2` 半径 23 |
| Ripple（波纹） | 6 道 → 9 道 → 3 道 | `r = 22 + a sin nθ`。`n = 6, a = 4` / `n = 9, a = 4.5` / `n = 3, a = 3` |
| Circle（圆） | 只改速度 | 半径 23 |
| Moon（月相） | 月相循环 → 更快且光向在转 → 月牙和半月之间缓缓往复 | 只画晨昏线从球体切出的受光面，底下是半径 24 的淡色圆边，填充伸到圆边的外缘。思考时月相以「0.5 a second」循环，工作是 0.95，同时光向以 2.4 rad/s 转；等待在相位 `0.27 ± 0.1`、1.7 rad/s 之间呼吸。完成和出错时停住。没有旋转时，晨昏线回到直立。0.5 和 0.95 的单位，Prompt 没有命名 |
| Three bodies（三体） | 8 字形 → 旋转的 8 字形 → 拉格朗日环 | 三个头，彼此相距三分之一圈，拖尾 8%。8 字形 25.5 × 14（热罗诺双纽线）/ 这个 8 字以 1.3 rad/s 转 / 半径 23 的圆。没有旋转时，8 字缓回水平 |
| Precession（进动） | 缓慢进动 → 拉长并快速进动 → 轨道静止 | 解 Kepler 方程，近处快、远处慢。半长轴 24.5，轨道居中，焦点上一个半径 3 的恒星，拖尾 12%。离心率 0.45 / 0.58 / 0.25；每圈轨道自转 0.42 / 1.6 / 0 弧度 |
| Lorenz（洛伦兹吸引子） | 蝴蝶（ρ = 28）→ 环结（ρ = 99.96）→ 单环（ρ = 160） | `σ = 10`，`β = 8/3`，ρ 在三档之间缓动。实时积分，步长 0.0045，倍率 1 时每秒 230 步。起点 `(-6, -8, 25)`，先空转 1000 步。画 x 对 z，用最近 1000 个点适配到画面。轨道取最近 260 点，拖尾取最近 44 点。微分方程本身没有写出 |
| Harmonograph（谐振图） | 只改速度 | `x = 14k(sin 2u + 0.8 sin(3u + 1.6))`，`y = 14k(sin 3.006u + 0.8 sin(2.003u + 3.1))`，`k = e^(-0.022t)`，`u = t/2`。轨道是 t 的最近 9，拖尾是最近 2.6。旋入、淡出，每 110 重新开始。110 的单位没有写 |

站点说圆和谐振图都只改速度。Prompt 把月相、三体、进动、洛伦兹、谐振图单独列为「自有时钟」：倍率思考 / 工作 / 等待是 **1 / 1.8 / 0.45**，完成和出错是 **0**。圆不在这张名单里，它的速度就是上面的 60 / 96 / 26。Prompt 没有写明自有时钟的倍率是替代那张速度表，还是叠加上去。示例里这五族只用倍率，不把 60 / 96 / 26 再乘一次，并标明这是示例取舍。

线条族工作时的旋转 0.9 rad/s 来自第 2 节。月相、三体、进动在第 4 节另有自己的转动：光向 2.4 rad/s、8 字 1.3 rad/s、每圈 0.42 / 1.6 / 0 弧度。Prompt 没有写要把 0.9 再加到这些数上。

玫瑰线的 `k = 2` 在 Prompt 里对应 4 瓣，和站点的「4 瓣」一致。不要改成 `k = 4`：偶数 k 的极坐标玫瑰线瓣数是 2k，`k = 4` 会变成 8 瓣。

### 怎么选一种

全产品只选一种，不要每种状态换一族。站点和 Prompt 的建议一致：

- 大多数产品用 Rose，已经够分辨。
- 必须朴素时用 Circle。
- 技术和开发工具用线条族（玫瑰线、双纽线、繁花、环面结、超椭圆、波纹、圆这一组；Prompt 说 “a line family”）。
- 想要实心、安静的记号用 Moon。
- 和科学或数据有关的产品，可以考虑 Three bodies、Precession 或 Lorenz。

### 放进 Agent 回合（建议，不是默认）

演示上方的对话卡片有一套排布。站点写明不必照搬，对照现有界面再用。Prompt 第 5 节写明：只在点头的地方用；否则把加载动画放进回合现在的位置。两边共有的建议：

- **只留一个实时状态。** 加载动画只出现在这一轮底部的状态行，左缘对齐正文，尺寸大约是旁边文案字号的 **1.5** 倍。右边是当前在做什么，加上这一步已经用了多久，数字用等宽（站点写「等宽数字」，Prompt 写 tabular figures）。思考和工作期间，一道柔和的亮带每 **2.2s** 扫过这段文字。亮带多宽、什么颜色，两边都没有写。
- **走完的步骤印成纯文字。** 印在状态行上方，写做了什么、用了多久，不必每行挂图标。失败用红色。改文件时，增删行数用柔和的绿和红，例子是 `+2 −1`。印出来的用时，等于状态行最后显示的那个数。总用时只在整轮结束时出现一次。
- **并排的工具共用底部这一行。** 站点的例子是「正在运行 2 个工具」，Prompt 的例子是 “Running 2 tools”。每一步仍从自己的开始时刻单独计时。
- **不要跳，也不要叠。** 新的一行先在 **300ms** 内把高度撑开，把状态行推下去；状态行自己平滑挪到新位置。站点把这件事指向系列 028。Prompt 给了跟随式：`y += (target − y) × (1 − e^(-18 dt))`。`dt` 的单位没有写。
- **等确认时给方案，不给代码。** 输入框上方滑出一张和输入框同宽的卡片，用自然语言写问题和计划步骤，再给拒绝和允许。站点的按钮是「拒绝与允许」，Prompt 是 Reject 和 Approve。
- **输入和生成中的回答。** Agent 工作期间，发送变成停止，输入框占位变成「加入队列」（Prompt 写 “Add to the queue”）。回答怎么流式出现，站点指向系列 030；Prompt 要求保持项目里现有的流式方式。

只出现在 Prompt 里的数和句子，站点正文没有：

- 方块大约是标签尺寸的 1.5 倍，例子是 20px 文字旁 30px 的方块。记号比方块略小，所以方块对齐文字左缘，再下移 **1px**，对准小写字母的中线。1.5 倍是两边都有的；30px、20px 和 1px 只在 Prompt。
- 状态行的英文例子：“Searching the code for …”、“Waiting for approval”。总用时的例子是 “Worked for 13s”。
- 确认卡片上升 **16px**、**320ms**，回答之后 **220ms** 离开。站点只写「滑出」。

采纳了第 5 节时，对勾和叉号仍是加载动画自己的结束态，不是每一行历史记录上的图标。历史行是纯文字。

### 颜色、减弱动效、读屏

加载动画只用文字墨色，不为五种状态上不同的颜色。报错文案用红色。改文件的 `+` / `−` 用柔和绿和红，那是历史行的字色，不是加载动画的色。暗色下用浅色正文墨色，按深色表面重混。这些是站点和 Prompt 一致的。本条没有给一个具体的墨水色值，用项目里的正文色。

减弱动效，站点的用词是「建议」，Prompt 写成要做的行为，内容一致：形状停住，头部不动；换状态不做形变；对勾和叉号直接出现，不逐笔写，也不晃。

读屏：状态区域 `role="status"`、`aria-live="polite"`，读的是状态文字。画布隐藏。

### 调参面板

只在对方要求时加，而且只在开发环境。官方 Prompt 的面板：加载动画同时以大尺寸和真实尺寸出现在一条标签旁边；状态五选一；曲线族可选；有 Replay 和 Reset。一行一个参数：滑块、标出默认、旁边写当前值。改动立刻生效。选定之后写成命名常量或 token，再把面板拿掉。

| 行 | 默认（思考 / 工作 / 等待，或单值） | 范围 |
|---|---|---|
| 速度 | 60 / 96 / 26 单位/秒 | 10–200 |
| 旋转 | 0 / 0.9 / 0 rad/s | 0–3 |
| 拖尾 | 28% / 22% / 42% | 5–80 |
| 轨道强度 | 100% / 100% / 60% | 20–100 |
| 轨道线宽 | 2.8 单位 | 1–5 |
| 轨道色深 | 16% | 5–40 |
| 头部线宽 | 5.2 单位 | 2–8 |
| 深浅曲线 | 1.6 | 0.5–4 |
| 线宽曲线 | 1.1 | 0.5–3 |
| 形变 | 520ms | 100–1500 |
| 淡出 | 240ms | 50–800 |
| 书写 | 420ms | 100–1200 |
| 符号线宽 | 4.8 单位 | 2–8 |
| 晃动 | 1.6 单位 | 0–4 |

有自己参数的族，再加一行：玫瑰线的 `k`、波纹的 `n`、超椭圆的 `n`、洛伦兹的 ρ。140ms 的起笔、160ms 的符号淡出、回来的 240ms、跟随用的 7 / 16 / 4，Prompt 写在绘制和切换里，没有放进这张滑块表。

### 怎么画（平台）

官方 Prompt 标明这些是建议，要对照项目现有的技术栈，不是必须换一套：

- Web（演示的做法）：每个加载动画一块画布，全部由一个 `requestAnimationFrame` 循环来画。分辨率是 `devicePixelRatio` 乘上视图缩放，至少 2 倍。离开屏幕或已经停住的，停止绘制。
- iOS：`TimelineView` 里的 SwiftUI Canvas。Android：`withFrameNanos` 驱动的 Compose Canvas。Flutter：带 `Ticker` 的 `CustomPainter`。React Native：react-native-skia。

### 诊断表

改代码之前交一张表，一行一处（来自官方 Prompt）：

| 位置 | 现在显示什么 | 五种状态里的哪一种 | 缺了什么或不清楚什么 |
|---|---|---|---|

另附：建议的那一种曲线，以及为什么；现有回合和 Prompt 里的布局建议差在哪。问要改哪几处，只改点头的那些。

### 改完怎么验

这些来自官方 Prompt。

- 把每种状态、以及它们之间的每次切换都走一遍：每次切换是一次连续形变，头部不跳，边缘没有被裁掉。
- 完成和出错：按你采用的那套时间轴检查。若采用第 3 节，140ms 起笔会和 240ms 淡出重叠；若采用检查项原文，则要等加载动画已经不在，再开始写。叉号晃一次。
- 如果采纳了回合布局：状态行上的用时和事后印出的那一行一致；印出的行不和状态行重叠；确认卡片写的是计划，不是代码。
- 中端手机上同时几个加载动画大约 60fps。暗色、减弱动效、读屏各走一遍。

## 实现要点（示例实现，非原帖代码）

下面把官方 Prompt 的默认收成常量，并给出不透明混色、参数跟随、弧长重采样、玫瑰线取样、拖尾和叉号晃动的示例。函数是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有进度指示时，把行为并进现有组件。贝塞尔控制点、`dt` 用秒、轨道色深乘强度、拖尾改从当前色深长起、自有时钟五族不叠 60/96/26、奇数瓣玫瑰线只走 0 到 π、形变时不搜索相位、叉号的 `t` 从写完起按秒计，来源都没有写死，代码里标了「示例」。

```ts
/** 官方 Prompt 的默认。对象本身是本仓库整理。 */
export const AGENT_LOADER = {
  square: 64,
  center: 32,
  radius: 26,
  strokeReach: 28,
  samples: 240,
  guideWidth: 2.8,
  guideTone: 0.16,
  toneRest: 0.84,
  toneCurve: 1.6,
  widthGrow: 2.4,
  widthCurve: 1.1,
  headWidth: 5.2,
  speed: { thinking: 60, working: 96, waiting: 26 },
  spin: { thinking: 0, working: 0.9, waiting: 0 },
  trail: { thinking: 0.28, working: 0.22, waiting: 0.42 },
  guide: { thinking: 1, working: 1, waiting: 0.6 },
  followPerSec: 7,
  intoDone: 4,
  intoError: 16,
  morphMs: 520,
  fadeOutMs: 240,
  writeFromMs: 140,
  writeMs: 420,
  markWidth: 4.8,
  shake: 1.6,
  markFadeMs: 160,
  returnMs: 240,
  ownClock: { thinking: 1, working: 1.8, waiting: 0.45, done: 0, error: 0 },
  minDensity: 2,
} as const;

/** 仅在采纳 Prompt 第 5 节时使用。20、30、1 是 Prompt 的例子，不是另一套尺寸规则。 */
export const AGENT_TURN = {
  sizeRatio: 1.5,
  exampleLabelPx: 20,
  exampleLoaderPx: 30,
  nudgePx: 1,
  bandSec: 2.2,
  rowOpenMs: 300,
  followK: 18,
  cardRisePx: 16,
  cardRiseMs: 320,
  cardLeaveMs: 220,
} as const;

export type LoaderState = "thinking" | "working" | "waiting" | "done" | "error";
export type Pt = { x: number; y: number };

const ROSE_K = { thinking: 3, working: 5, waiting: 2 } as const;

/**
 * 不透明混色。Prompt 没指定色彩空间，逐通道在 sRGB 里线性混合是示例。
 * 墨水色值用项目正文色，本条没有给色值。tone 为 0 时全是表面，为 1 时全是墨色。
 */
export function mixOpaque(surface: readonly [number, number, number], ink: readonly [number, number, number], tone: number): [number, number, number] {
  const t = Math.min(1, Math.max(0, tone));
  return [
    Math.round(surface[0] + (ink[0] - surface[0]) * t),
    Math.round(surface[1] + (ink[1] - surface[1]) * t),
    Math.round(surface[2] + (ink[2] - surface[2]) * t),
  ];
}

/**
 * 轨道色深 × 轨道强度。Prompt 把两者分成两行，没有写相乘；这是示例，用来让等待的 60% 更淡。
 */
export function guideTone(strength: number): number {
  return AGENT_LOADER.guideTone * strength;
}

/**
 * 拖尾。s 从 0（尾）到 1（头）。
 * 默认数字是 Prompt 的 16% + 84% × s^1.6、2.8 + 2.4 × s^1.1。
 * 把 16% 换成当前轨道色深、把 84% 换成剩余部分，是示例：滑块改了色深之后，尾仍从轨道长出来。
 */
export function trailStroke(s: number, guide = AGENT_LOADER.guideTone): { tone: number; width: number } {
  const u = Math.min(1, Math.max(0, s));
  const fade = u ** AGENT_LOADER.toneCurve;
  const widthT = u ** AGENT_LOADER.widthCurve;
  return {
    tone: guide + (1 - guide) * fade,
    width: AGENT_LOADER.guideWidth + AGENT_LOADER.widthGrow * widthT,
  };
}

/**
 * 速度、旋转、轨道强度的跟随。Prompt：min(1, dt × 7)，进 Done 再乘 4，进 Error 再乘 16。
 * dt 按秒，是示例。
 */
export function followParam(current: number, target: number, dtSec: number, into: LoaderState): number {
  const mul = into === "error" ? AGENT_LOADER.intoError : into === "done" ? AGENT_LOADER.intoDone : 1;
  const blend = Math.min(1, Math.max(0, dtSec) * AGENT_LOADER.followPerSec * mul);
  return current + (target - current) * blend;
}

/**
 * 闭合折线按弧长均匀取 count 个点。算法是示例；Prompt 只要求 240 个等弧长点。
 * 不把末点再补成起点，避免第 0 点和最后一点重合。
 */
export function resampleByArcLength(points: readonly Pt[], count = AGENT_LOADER.samples): Pt[] {
  if (points.length === 0 || count <= 0) return [];
  const closed = [...points, points[0]];
  const seg = [0];
  for (let i = 1; i < closed.length; i++) {
    seg.push(seg[i - 1] + Math.hypot(closed[i].x - closed[i - 1].x, closed[i].y - closed[i - 1].y));
  }
  const total = seg[seg.length - 1] || 1;
  const out: Pt[] = [];
  let j = 1;
  for (let i = 0; i < count; i++) {
    const d = (total * i) / count;
    while (j < seg.length - 1 && seg[j] < d) j += 1;
    const span = seg[j] - seg[j - 1] || 1;
    const t = (d - seg[j - 1]) / span;
    const a = closed[j - 1];
    const b = closed[j];
    out.push({ x: a.x + (b.x - a.x) * t, y: a.y + (b.y - a.y) * t });
  }
  return out;
}

/**
 * ease-out cubic。Prompt 没有给控制点。
 * 这里用多项式 1 − (1 − t)^3，不是 CSS ease-out 的那条贝塞尔。二者不要当成同一条来源。
 */
export function easeOutCubic(t: number): number {
  const u = Math.min(1, Math.max(0, t));
  return 1 - (1 - u) ** 3;
}

/** 逐点混合。起点和方向怎么对齐，Prompt 没有写；示例按下标对齐，不做相位搜索。 */
export function morphPoints(from: readonly Pt[], to: readonly Pt[], t: number): Pt[] {
  const u = easeOutCubic(t);
  const n = Math.min(from.length, to.length);
  const out: Pt[] = [];
  for (let i = 0; i < n; i++) {
    out.push({
      x: from[i].x + (to[i].x - from[i].x) * u,
      y: from[i].y + (to[i].y - from[i].y) * u,
    });
  }
  return out;
}

/**
 * 玫瑰线 r = 26 cos(kθ)，中心 (32, 32)。
 * 奇数 k 在 0 到 π 就走完一圈；0 到 2π 会再描一遍。示例对奇数 k 只取 0 到 π，
 * 避免一圈被算成两圈。采样区间 Prompt 没有写。负半径折回对面，是极坐标的常规画法。
 */
export function rosePolyline(k: number, steps = 480): Pt[] {
  const turns = k % 2 === 0 ? 1 : 0.5;
  const pts: Pt[] = [];
  for (let i = 0; i < steps; i++) {
    const theta = (Math.PI * 2 * turns * i) / steps;
    const r = AGENT_LOADER.radius * Math.cos(k * theta);
    pts.push({
      x: AGENT_LOADER.center + r * Math.cos(theta),
      y: AGENT_LOADER.center + r * Math.sin(theta),
    });
  }
  return pts;
}

export function roseFor(state: "thinking" | "working" | "waiting"): Pt[] {
  return resampleByArcLength(rosePolyline(ROSE_K[state]));
}

/** 头部用弧长比例前进，切换时不要把比例清零。比例连续是示例，用来落实「头部不跳」。 */
export function advanceHead(fraction: number, speedUnitsPerSec: number, lengthUnits: number, dtSec: number): number {
  if (lengthUnits <= 0) return fraction;
  const next = fraction + (speedUnitsPerSec * dtSec) / lengthUnits;
  return next - Math.floor(next);
}

/**
 * 叉号写完后的横向偏移。Prompt 的式子是 1.6 × sin(2π × 7t) × e^(-7t)。
 * t 从写完起、按秒计，是示例。
 */
export function crossShake(tSec: number): number {
  const t = Math.max(0, tSec);
  return AGENT_LOADER.shake * Math.sin(2 * Math.PI * 7 * t) * Math.exp(-7 * t);
}

/**
 * 只在采纳第 5 节时用。Prompt：y += (target − y) × (1 − e^(-18 dt))。dt 按秒是示例。
 */
export function glideY(y: number, target: number, dtSec: number): number {
  return y + (target - y) * (1 - Math.exp(-AGENT_TURN.followK * dtSec));
}
```

用法要点：

- 全产品只实例化一种曲线。线条族用 `speed` / `spin` / `trail` / `guide` 那一组；月相、三体、进动、洛伦兹、谐振图用 `ownClock` 的倍率，完成和出错为 0。不要把两组速度叠在一起，除非产品方明确要求；Prompt 没有写叠加。
- 换状态时，先用 `resampleByArcLength` 得到前后两条 240 点的折线，再在 520ms 里用 `morphPoints`。同时用 `followParam` 把速度、旋转和轨道强度跟上。`advanceHead` 的比例在切换时保留。
- 轨道和拖尾的颜色走 `mixOpaque`，不要设 `globalAlpha`。拖尾按 `s` 分段，圆头。画布密度至少 2 倍，再乘 `devicePixelRatio` 和视图缩放。
- 玫瑰线等待态用 `k = 2`（4 瓣）。其他族的参数用上一节的表，缺了方程就不要编一条当成 Prompt 原文。洛伦兹只给了 σ、β、ρ、步长和采样窗口，微分方程没有写出。
- 完成和出错先停住。时间轴在「140ms 起笔」和「淡出完成后再写」之间不要私自折中；两套都在规则里，实现前问清楚用哪一套。减弱动效下不形变、不书写、不晃动，符号直接出现。
- 第 5 节的排布、亮带、确认卡片和 `glideY` 只有在点头之后才接入。发送变停止、占位变「加入队列」同样如此。回答的流式方式保持项目现状。
- 状态节点用 `role="status"` 和 `aria-live="polite"`，画布对读屏隐藏。一个帧循环画完全部加载动画，离开屏幕或已经停住的取消。

## 可直接用的 Prompt（精简版）

> Give this product's agent one shared loader that shows what it is doing. Do not use one spinner for every state, and do not swap in a new icon at every step. Draw one closed curve, faint, as a guide, and run a head along it; a trail grows out of the guide and gets thicker and darker toward the head. A state change only changes that family's parameters, speed, and spin, then morphs one curve into the next by arc length. Done and Error replace the loader with a tick or a cross. Inspect first and change only the places I accept. Use the components, colours, and conventions already in the project. Do not add a dependency or an animation library unless I ask. Keep the turn's current layout and the way its answer streams. The layout notes are a comparison to report, not a default redesign. Every number is a default from the author's demo, not a hard requirement.
>
> Find every place the agent shows progress: spinners, thinking labels, step and tool lists, approvals, status bars, queued or rate-limited states, and what appears when it finishes or fails. Note the events it actually emits, the framework, icon and colour tokens, dark mode, and reduced motion. Report one row per place: where, what shows now, which of Thinking, Working, Waiting, Done, and Error it is, and what is missing. Suggest one family for the whole product and why: Rose for most products, Circle if it must stay plain, a line family for a technical tool, Moon for a solid quiet mark, Three bodies or Precession or Lorenz for a product about science or data. Compare the turn with the layout notes and list what each change would do. Ask which places, which family, which layout notes, and whether to add the development-only tuning panel. Then change only those.
>
> Thinking is the calm shape at a walking pace, before the model acts. Working is busier, faster, and often turning, while tools, files, or tests run. Waiting is the simplest shape, slow, with a dimmer guide, when the agent needs a person or is queued. Done fades the loader and writes a tick. Error does the same with a cross that shakes once. The same state always looks the same. A failed step shows Error, then goes back to Thinking; it does not end the turn. Do not invent a rule that every successful step must finish playing the tick before the next state.
>
> Draw in a 64-unit square centred at (32, 32), inside radius 26 (line families about 28 including the stroke), on a canvas at least 2× and at devicePixelRatio times the view scale. The guide is 2.8 units wide at 16% ink. Resample by arc length to 240 points. The trail, round caps, from s = 0 to s = 1, uses tone 16% + 84% × s^1.6 and width 2.8 + 2.4 × s^1.1, ending at a 5.2-unit head. Mix the surface colour and the ink into an opaque colour. Do not use alpha. Remix for each surface, including a dark surface with the light text ink. The loader uses text ink only. Do not colour it per state. Error copy may be red.
>
> For the line families, the defaults are speed / spin / trail share / guide strength: Thinking 60, 0, 28%, 100%; Working 96, 0.9, 22%, 100%; Waiting 26, 0, 42%, 60%. Ease speed, spin, and guide toward the new values by min(1, dt × 7) each frame, times 16 into Error and times 4 into Done, so the head never jumps. Moon, Three bodies, Precession, Lorenz, and Harmonograph run on their own clock at 1 / 1.8 / 0.45, and 0 in Done and Error. The reference file records that the prompt never says whether that rate replaces the 60 / 96 / 26 speeds. Do not stack them on your own. Their trail lengths are also their own: do not force 28% / 22% / 42% onto them.
>
> Morph by resampling both curves to the same 240 arc-length points and blending over 520ms, ease-out cubic. The prompt does not give the cubic's control points; do not pretend a particular bezier is required. Any family can become any other this way. For Done and Error, the reference file records two timings that disagree: the prompt's section 3 starts the 420ms stroke at 140ms while a 240ms fade is still running, and its check section says the loader is gone before the stroke starts, which matches the author site's "fade, then write". Ask which timeline to follow. Do not average them. Stroke width 4.8 in full ink. Tick through (17, 33), (27, 43), (47, 22). Cross through (21, 21) to (43, 43), then (43, 21) to (21, 43). After the cross is written, offset it by 1.6 × sin(2π × 7t) × e^(-7t). Leaving an end state, the prompt fades the mark over 160ms and brings the loader back over 240ms. The site states the leaving without those durations.
>
> Use the reference file for each family's parameters. Rose is r = 26 cos kθ with k 3 / 5 / 2, that is 3, 5, and 4 petals. Do not change the waiting k to 4. Where the prompt names a curve but does not write its equation, implement the named curve and say so. Do not present a standard formula as if the prompt had written it.
>
> If I accept layout notes, put the only loader on the live status at the foot of the turn, on the content's left edge, about 1.5 times the label (the prompt's example is 30px beside 20px text), nudged 1px down toward the middle of the lowercase letters. Beside it, the current action and this step's seconds in tabular figures. A soft band crosses that label every 2.2s during Thinking and Working. Print a finished step above as plain text, with no icon, using the same duration the status last showed. Failures in red. File edits show added and removed lines, such as +2 −1, in muted green and red. The total appears once, at the end of the turn. A new line opens its height over 300ms. The status follows with y += (target − y) × (1 − e^(-18 dt)). Side-by-side tools share that one status. Each step's clock starts when that step starts. An approval card, the composer's width, states the plan in plain words with reject and approve, not a block of code. The prompt rises it 16px over 320ms and dismisses it over 220ms. While the agent works, Send becomes Stop and the placeholder becomes a queue. Leave streaming text as it is.
>
> Reduced motion: hold the shape still, do not morph, and show the tick or cross at once, without writing or shaking. Screen readers: role="status", aria-live="polite", reading the label; hide the canvas.
>
> The tuning panel exists only if I ask, and only in development: both sizes, the five states, the family, Replay, Reset, and one slider per row in the reference file. After I choose, write named constants and remove the panel.
>
> Before editing, show the table and wait. Afterwards, step every state and every transition, check the timeline I chose, and, if the layout notes were taken, check durations, overlap, and the approval card. Check a mid-range phone at about 60fps with several loaders, plus dark mode, reduced motion, and a screen reader.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/031-agent-loaders/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2132646228353851419 。

## 常见错误

- 所有状态共用一个转圈，或者每一步换一个图标，读者分不清是在想、在干活，还是在等人。
- 换状态时换成另一张图或另一个组件，而不是同一条曲线改参数再形变。
- 每种状态各选一种曲线。全产品应该只有一族。
- 还没看现有的进度出口，也没等点头，就开始改。
- 没问过就把回合重排一遍，或改掉现有的流式回答。布局建议是对照项。
- 没问过就加上动画库，或另做一页演示。
- 用透明度做深浅，圆头叠在接缝上堆出深色圆点。暗色仍用亮色表面的那次混合，没有按深色底重混。
- 给五种状态上五种颜色。加载动画只有墨色；红色只给报错文案。
- 把线条族的 60 / 96 / 26 再乘上自有时钟的 1 / 1.8 / 0.45，合成 Prompt 没有写过的叠加。Prompt 没有写明倍率是替代还是叠加；要叠必须先标明这是自己的取舍。
- 三体、进动、洛伦兹、谐振图仍用 28% / 22% / 42% 的拖尾。它们在 Prompt 里另有长度。
- 玫瑰线等待态写成 `k = 4`。Prompt 的 4 瓣是 `k = 2`。
- 形变时头部的弧长比例被清零，或者速度、旋转、轨道强度在一帧内跳到新值。
- 把「140ms 起笔」和「淡出完再写」折成一个来源里没有的时刻。
- 离开完成或出错时，符号不淡出，曲线也不回来；或者相反，每一步成功都被规定成必须先把对勾播完。后一条来源没有写。
- 减弱动效下仍在形变、逐笔写、或晃动叉号。
- 读屏没有 `role="status"` / `aria-live="polite"`，或者把画布读出来。
- 历史记录的每一行都挂上对勾图标。采纳布局建议时，那些行是纯文字，加载动画只在底部状态行。
- 印出来的用时和状态行最后的数字不一致；总用时在中途就出现。
- 并排的工具各画一个加载动画，而不是共用底部一行。这一条只在采纳了该建议时才算错。
- 确认卡片里贴出一大段代码，而不是用自然语言写计划和步骤。
- 新行突然撑开，和状态行叠在一起，或把已经在读的内容顶跳。
- 把只在约 33 秒演示视频里出现的细节写成规则。
- 把站点的定性描述和 Prompt 的默认值混成一套新数；或给 Prompt 没写的方程补一条，再当成原文。
- 调完把面板留在生产环境。诊断表还没点头就开始改。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2132639274600222850 （2026-12-15 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-14）
- Prompt 回复：https://x.com/Kubai087/status/2132646228353851419 （2026-12-15 01:17:38 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/031-agent-loaders/
- 英文页同一条：https://vibedesign.tips/031-agent-loaders/ （标题 Loaders for an AI agent’s five states）
- 站点上的技能页（同一则 Prompt）：https://vibedesign.tips/skills/kubai-agent-loaders/SKILL.md
- 站点正文提到的系列 017（页面与列表的等待）、028（布局偏移）、030（流式文字），本分支基于 main，这三条尚未合入，作者站点有同一条
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 33 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `AGENT_LOADER`、`AGENT_TURN`、`mixOpaque`、`guideTone`、`trailStroke`、`followParam`、`resampleByArcLength`、`easeOutCubic`、`morphPoints`、`rosePolyline`、`roseFor`、`advanceHead`、`crossShake`、`glideY` 是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
