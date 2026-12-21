# 034 · 分层波形光效果
**Layered wave light**

> 分类：质感效果 Texture & Effects · 原帖：[2026-12-20](https://x.com/Kubai087/status/2134813601856647361) · Prompt：[作者回复](https://x.com/Kubai087/status/2134818243877781910) · 演示：[作者站点](https://vibedesign.tips/zh/034-bento-cards/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。介绍帖只点出五层名字和 Playground 可调。站点把每层的范围与节奏、外围点阵、深浅模式、六组配色和可读性写具体了。Prompt 里的演示默认值、公式、诊断步骤、减弱动效和无 WebGL 回退会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-21 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-20。Prompt 回复为 2026-12-21 01:08:27 UTC。介绍帖附 33.6 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[分层波形光效果](https://vibedesign.tips/zh/034-bento-cards/)」，英文页题为 [Layered wave light](https://vibedesign.tips/034-bento-cards/)。本文中文标题用介绍帖，英文标题用英文页标题。站点路径 slug 是 `034-bento-cards`，和标题不是同一个词。技能页中文题与介绍帖相同。没有英文原帖。站点正文指向系列 004。004 已在 main。回复帖与作者站点、技能页上的 Prompt 是同一则。站点 markdown 把本条记为 published 2026-12-20，与本仓库日期约定一致。

## 原理

给 Bento 卡片、功能卡片或配置卡片做悬停反馈时，常见写法是略微上浮、加重投影，或在边框上铺一道模糊渐变。站点把问题说成：这类光整圈亮度一致、节奏单一，看起来平。介绍帖把新光效收成五层名字：底色层、色相层、高光层、边缘白光、像素格，并说明这些层已经拆成参数，可以在 Playground 里调。

站点把五层写成由宽到窄、由慢到快叠上去，每层只做一件事，并且都从边缘向内亮起：

1. **底色层**最宽、最慢。用配色里最深的色给卡面内部铺底染色，不把画面提亮，压出边缘的深色基调。
2. **色相层**宽度中等。两种撞色各占一段边缘，缓慢流转。交界要清楚，不能糊成发灰的中间色。
3. **高光层**较窄、更快。配色里最浅的高光色沿边缘走，再加两颗隔开半圈绕行的光斑，把明暗峰值拉开。
4. **边缘白光**贴着边缘，叠在最上层。白色柔光加一条极细亮边。光斑掠过、以及光标靠近的那一侧，都会更亮。
5. **像素格**跟着光强疏密。整齐的小方格成片点亮或稀疏淡出，读起来有秩序，不像随机噪点那样抢阅读。

悬停时，卡片外围再浮现一圈细密点阵，向外柔和淡出。站点列出四种动态图案：同心圆（Rings）、光栅（Lattice）、波浪（Waves）、旋臂（Arms）。整套光亮起利落、熄灭稍缓；角落和边缘过渡要圆，不留折痕或暗缝。

这是改产品里已经有的卡片，先盘点、等确认，再改。改的是悬停光，不改布局结构和文案。沿用现有组件、滑块和主题。没问过就不要加依赖，也不要另做一页演示。

站点把内外圆角指向系列 004。004 在本仓库。下文只保留站点点名的那一句公式和演示里的三个数，不把 004 的其余规则再写一遍。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。下面的数都是演示默认，不是硬性指标。Prompt 自己写了：每个值来自能跑的演示，先按这些值做，再用滑块调。

### 先看产品

这些来自官方 Prompt，站点的「交给 AI」是同一段要求的概述。站点点名可以把 Prompt 交给 Claude Code、Codex、Cursor、WorkBuddy 等工具。

动手之前，找出卡片：组件、尺寸、圆角、内边距、底色和描边、现在怎么处理悬停、里面有什么（文字、输入框、按钮、图片）。再找出项目怎么画（DOM、canvas、WebGL、原生视图树）、框架、滑块组件、深色与浅色主题、减弱动效设置，以及圆角写法（CSS `corner-shape`、超椭圆辅助、普通 `border-radius`）。用几行说清发现。

然后一次问一件事，并标出推荐答案：

1. 用在哪：一页里一两张主卡片（推荐，并列出是哪几张）、网格里的每一张，或用户点名的那些。
2. 用哪组配色：整个产品一组（推荐：第 6 节里最接近品牌色的那组）、每张卡一组，或用户自己的四个颜色。
3. 调参面板：只在开发时出现（推荐）、放在开关后面，或给所有人看。

问完复述答案，说明会按第 11 节在当前平台上怎么做，等点头再动手。

### 介绍帖的五层

介绍帖只有上面那五层名字，没有宽度、时长、色值和公式。下面各节的数，来自作者站点、官方 Prompt，或两边都有。两边用词不一样的地方分开写。

站点表把「两颗绕行光斑」写进高光层。Prompt 开篇把窄高光和两颗彗星分开列，第 3 节也把彗星单独写。实现时两套说法都留下：站点的五层表，以及 Prompt 里单独描述的彗星。

### 怎么跑

这些来自 Prompt 第 1 节。站点只写了亮起利落、熄灭稍缓，以及 Playground 里可以调。

- 内容下面用一块片元着色器，按像素画卡片表面和它的光，或画带点阵的页面。内容仍是普通 UI，叠在上面。
- 悬停：光进来的时间常数 **160ms**，出去 **320ms**，按 `value += (target - value) * (1 - e^(-dt / tau))` 逼近，避免突然跳出。读者在用滑块时，卡片保持点亮，从右上角亮起，改动能马上看见。站点写的是拖滑块或点配色时卡片保持点亮，没有写「右上角」。
- 一个时钟 `loop` 在固定周期里从 0 走到 1。演示周期 **33.6s**，再被 Flow 滑块缩放。下面每条波都按 `turn(n) = 2π * n * loop` 走，`n` 是整数，各层会错开，循环闭合时也不会跳。介绍帖视频时长也是 33.6 秒。两边都没有写「视频时长就是这个周期」，不要把这两句合成一句。
- 波在页面坐标里算（对 `p.x`、`p.y` 取 sin），不沿轮廓走，角度绕回时才不会接缝。

### 从边缘量深度

这些来自 Prompt 第 2 节。站点只写了从边缘向内亮起，以及角落不要折痕。

每层都从卡片边缘开始，向内淡出。不要用到圆角矩形的真实距离：对角线会起折痕，宽光带画上去会看到一个 X。

改成把到四边的距离平滑混在一起：`e` 是从左、右、上、下量进去的四个距离（每个至少为 0）；`depth = max(-K * log(sum of e^(-e_i / K)), 0)`，`K = 18`。两个边的光在角上加起来，没有折痕。每层的前沿再被自己的行波推进推出，边缘不会留一条暗缝。

### 五层怎么叠

`hueW` 是 Hue width 滑块，单位 px。`breath(n, phase) = 0.5 + 0.5 * sin(turn(n) + phase)`。下面公式是 Prompt 第 3 节的演示默认。

| 层 | 站点怎么说 | Prompt 的演示默认 |
|---|---|---|
| 底色 | 最宽、最慢；最深色铺底染色，不提亮 | `front = 22 * sin(0.009x + turn(3)) * cos(0.007y - turn(2) + 0.6)`；`stain = e^(-max(depth - 10 - front, 0) / (1.6 * hueW)) * (0.8 + 0.2 * breath(4))`。不提亮，而是把卡面底色往底色层颜色混 **85%** |
| 色相 | 中等；两种撞色各占一段边缘，缓慢流转，交界清楚 | `front = 18 * sin(0.017x - turn(7) + 1.3) + 12 * sin(0.021y + turn(9))`；`hue = e^(-max(depth - 4 - front, 0) / hueW) * (0.6 + 0.4 * sin(0.008x + 0.005y + turn(5))) * (0.85 + 0.15 * breath(6, 1))`。`side = smoothstep(-0.22, 0.22, sin(0.006x - 0.004y + turn(3)) + 0.4 * sin(0.011y + turn(4)))`，`colour = mix(hue A, hue B, side)`。过渡保持这么窄，两种颜色是碰上，不是糊成中间色 |
| 高光 | 较窄、更快；最浅高光色沿边缘走 | `front = 9 * sin(0.03x + turn(13)) + 7 * sin(0.034y - turn(11))`；`field = 0.75 * (0.5 + 0.5 * sin(0.012x - 0.006y - turn(8) + 0.7))^2 + 0.5 * (0.5 + 0.5 * sin(0.014y + 0.004x + turn(6) + 2))^2`；`bright = e^(-max(depth - 2 - front, 0) / (0.4 * hueW)) * field * (0.7 + 0.3 * breath(10, 2))` |
| 绕行光斑 | 站点写在高光层：两颗隔开半圈绕行 | Prompt 单独写：两颗光斑沿边缘跑，相隔半圈，每 **1/6** 个 loop 跑完一圈。落在周长上，高斯宽 **120px**（`e^(-r^2 / 120^2)`），向内按 `e^(-depth / (0.8 * hueW))` 淡出，颜色向白偏 **30%** |
| 边缘白光 | 贴边；白柔光加极细亮边；光斑经过和靠近光标的一侧更亮 | 白光加在最上面，相当于 CSS 的 lighter / plus-lighter。`sheen = e^(-depth / 7) * (0.45 + 0.55 * (0.5 + 0.5 * sin(0.02x + 0.013y - turn(12)))^2 + 1.2 * comets) * (0.8 + 0.2 * breath(14, 0.4))`。极细亮边：`e^(-((inward - 0.6) / 0.5)^2)`。`facing = e^(-(distance to the pointer / (0.9 * half the longer side))^2)`。`white = (sheen * (0.35 + 0.5 facing) + rim * (0.25 + 0.6 facing + 0.5 comets)) * hover * guard` |
| 像素格 | 随光强成片点亮或稀疏淡出 | 见下一节 |

深色上，Prompt 把色相、高光和彗星加成：`light = (hue colour * hue * 0.55 + bright colour * bright * 0.55 + comet colour * comets * 0.5) * low * guard * hover`。`low = 0.8 + 0.4 * smoothstep(-0.4, 1, y from the centre / half height)`，卡片下半略多一点光。加到底色上用 `1 - e^(-light * 1.15)`，强光滚降，不直接裁切。

卡片自己的边，平时留一道极淡轮廓。Prompt：深色上平时 **12%**，靠近指针时到 **42%**（高斯宽 **240px**），熄灭时卡片仍能认出来。站点写的是未悬停时保留极淡轮廓线，光标靠近时微微亮起，没有这两个百分数。

### 像素格

这些来自 Prompt 第 4 节。站点只写了整齐小方格随光晕强弱成片点亮或淡出。

深色演示：小方格 **5px**，每格要么全亮要么全灭。在格子中心读光：`level = clamp(0.55 * hue + 0.9 * bright + 0.8 * comets - 0.12)`。`level > bayer8(cell) + 0.02` 时点亮，用 8×8 有序（Bayer）抖动，于是像素成片跟着光走：光强处实，光弱处稀。每个点亮的格子画成格子的 **70%** 见方、抗锯齿，颜色是色相向白偏 **45%**，强度 **22%**，并受文字区减弱约束。不要用随机噪点或粒子。

浅色像素另有一套数，见「深色与浅色」。

### 卡片外的点阵

这些来自 Prompt 第 5 节。站点写了悬停时外围浮现细密点阵、向外淡出，以及四种图案的名字。

- 细点排成方格，间距 **12px**。每个格子中心：`d` 是到卡片轮廓的距离，`a` 是绕卡片中心的角，`q` 是页面上的位置。离卡片近于 **5px** 的点跳过。
- `fade = (1 - d / reach)^1.6 * hover`，`reach` 是 Dot reach 滑块。`value = v * fade + 0.05 fade`，半径 `0.35 + 1.05 * value` px，强度 `(0.2 + 0.9 value) * Intensity`。
- `v` 由四种公式之一给出，每组配色绑一种：
  - Rings：`0.5 + 0.5 * sin(0.16d - turn(16))`，圆环从卡片向外跑。
  - Lattice：`0.5 + 0.5 * sin(0.13d - turn(12)) * cos(8a + turn(4))`，圆环交叉射线。
  - Waves：`clamp(0.5 + (sin(0.035qx + turn(5)) + sin(0.05qy - turn(7)) + sin(0.022(qx + qy) + turn(4))) / 4)`，三道波在页面上漂。
  - Arms：`0.5 + 0.5 * sin(0.1d + 3a - turn(11))`，旋臂绕卡片转。
- 换配色时，旧公式和新公式、以及颜色一起过渡：自己切换用 **700ms** ease in-out，读者点选时用 **280ms** ease-out。
- 颜色：两种色相的中点，再向白偏 **50%**，深色上当光加上去；浅色页上用纯白。站点写浅色模式外围点阵改为纯白，没有写深色上的中点混白。

### 六组配色

每组是底色、色相 A、色相 B、高光，再配一种外围点阵。色相 A 和色相 B 要撞色。色值只在 Prompt 里。

| 配色 | 底色 | 色相 A | 色相 B | 高光 | 外围点阵 | 推荐背景（站点） |
|---|---|---|---|---|---|---|
| Lagoon | `#082f55` | `#28c8ff` | `#ff785a` | `#ffdcb4` | Lattice | 深色 |
| Aurora | `#16236e` | `#508cff` | `#ff6eb4` | `#ffbe8c` | Rings | 深色 |
| Halo | `#47160a` | `#ff963c` | `#ff4f8f` | `#ffe178` | Arms | 深色 |
| Spark | `#26106e` | `#8c64ff` | `#ffc86e` | `#ffebaa` | Lattice | 浅色 |
| Frost | `#063c3a` | `#50dcaf` | `#4a8cff` | `#b4f096` | Waves | 浅色 |
| Citrus | `#2b0f5c` | `#aa5aff` | `#beff5a` | `#f0ffbe` | Arms | 浅色 |

站点的色系用词和 Prompt 的色值不是同一套句子。中文页：Lagoon 青与珊瑚橙；Aurora 蓝与粉，蜜桃高光；Halo 橙与品红，金黄高光；Spark 紫罗兰与金黄；Frost 薄荷绿与蓝，青柠高光；Citrus 紫与青柠绿。英文页：Lagoon cyan and coral；Aurora blue and pink, peach highlight；Halo orange and magenta, gold highlight；Spark violet and gold；Frost mint and blue, lime highlight；Citrus violet and lime。不要把中文页的「珊瑚橙」和英文页的 coral 再合成一个来源里没有的色名。

前 3 组在深色背景上发光更通透，后 3 组在浅色背景上色彩更稳。这是站点的推荐，不是「后 3 组不能用在深色」。要配品牌色时，按同样结构组四个颜色：品牌色的深色版做底色、品牌主色、一种撞色、一抹浅色高光。

### 内容与卡片

光铺在内容下面，所以内容必须是实心或亚克力，不能只留一圈描边让彩光透过来。站点与 Prompt 都写了这条。角落里的菜单按钮同样要有承托。

Prompt 的亚克力默认：深色 `rgba(34, 33, 47, 0.72)`，浅色 `rgba(255, 255, 255, 0.7)`，背景模糊 **24px**，饱和度 **1.4**。站点只说实心或半透明亚克力面板，没有这组数。

文字区减弱：把内容盒子标出来（`data-keep` 或同等做法）。盒子上方的光降到 `(1 - Text guard)`。边缘要软，从盒子内侧 **8px** 过渡到外侧 **64px**，减弱本身不能读成又一个盒子。像素格和底色只吃一部分减弱，分别是 **60%** 和 **40%**。站点写的是适度减弱文字区域上方的光强并柔和收边，没有这些百分数。

圆角：着色器里的卡片轮廓，要和界面圆角用同一条曲线。页面若用 `corner-shape: superellipse(1.25)`，角是 `|x|^n + |y|^n = r^n`，`n = 2^1.25 ≈ 2.38`；普通 `border-radius` 则是圆弧。否则卡片和里面的面板会看起来不是同一种形状。等距内缩：演示里卡片圆角 **32px**、内边距 **8px**，内层面板圆角 **24px**（外圆角减内边距）。角落里的圆按钮距两边各 **8px**，半径 **24px**，和这个角同心。里面的标签和卡片标题对齐。站点指向系列 004。004 在本仓库。

### 深色与浅色

深色和浅色要用两套用光。站点与 Prompt 一致：深色加光，浅色染色，因为白底上再加亮光几乎看不出层次。

Prompt 的演示默认：

- 深色：页面 `#08080d`，卡面底 `#191823` 过渡到底部 `#13121c`，光按上面的加法加上去。
- 浅色：纸面从白过渡到 `#f8f8fb`。底色是淡洗，取两种色相中点的 **22%**。各层把纸面往自己的颜色混，先归一化（`tint = light / its brightest channel`），混合量 `(1 - e^(-peak * 1.8)) * 0.86`。白边光叠在上面，强度 **45%**。
- 浅色像素：更细的格子 **3.5px**，门槛更高：`level = 0.35 hue + 1.1 bright + 0.8 comets - 0.34`，只让靠近边缘的最强光点亮。颜色往 `hue colour * 0.85` 混，强度 **16%**。
- 浅色页面 `#ececf0`，点阵纯白。卡片下只落一道近距淡灰投影：暗 **1.8%**，下移 **3px**，在 **10px** 内散尽。不要彩色投影。
- 浅色上去掉卡片内部描边，面板、输入框和按钮只靠底色区分（输入框 `rgba(20, 20, 40, 0.045)`）。深色上内部细线留在白的 **8–9%**，否则卡片还没亮，里面的块就先看不见了。
- 主题切换：着色器里大约 **180ms** 交叉淡入，CSS 里 **450ms**。

站点写到：浅色只在紧贴边缘处保留轻柔白光和更细淡的像素格；外围点阵纯白；近距淡灰投影、不用彩色投影；内部去掉多余描边。没有上面这些色值和时长。

### 调参面板

站点列出五个可调项：强度、色相宽度、点阵范围、流动速度、文字区减弱。拖滑块或点配色时卡片保持点亮，Reset 恢复默认。

Prompt 第 9 节的演示默认：

| 滑块 | 默认 | 范围 | 作用 |
|---|---|---|---|
| Intensity | **75%** | 0–100 | 光和点阵 |
| Hue width | **60px** | 20–120 | 色相从前沿向内淡出的距离；底色、彗星、高光跟着它缩放 |
| Dot reach | **150px** | 40–260 | 点阵从卡片向外能到多远 |
| Flow | **100%** | 0–200 | 光和点阵走多快。改的是时钟速率，不是时钟当前值，所以不会跳 |
| Text guard | **55%** | 0–100 | 内容上方的光减弱多少 |

一行一个数：名字、滑块、带单位的值。改完立刻生效。Reset 放在标题旁，只有改过数才出现。读者拖滑块或选配色时，自动演示停住，卡片保持点亮。项目已有滑块组件就用现成的；否则用普通 range，轨道带填充、滑块竖直、旁边一个数字框。选定之后，把值写成命名常量或 token，面板按事先说好的范围留下或拿掉。

### 成本和回退

这些主要在 Prompt 第 10 节。站点写了减弱动效：悬停时仍柔和亮起，但不再流动、不再绕行。

- 一个全屏三角形、一块片元着色器。画布只盖住卡片和它们的点阵，像素密度不超过 **2x**。
- 只在卡片亮着或正在淡出时画。光灭了再画最后一帧，然后停。
- 减弱动效：把 loop 停在某一刻。悬停时仍亮起，但不漂移、不绕边跑。
- 没有 WebGL：卡片保持普通表面（深色 `#0f0e18`，浅色白），用 CSS 圆角和淡描边，没有光。

平台建议要对照现有技术栈，Prompt 自己也这么写：

- Web（演示的做法）：卡片内容后面一块 WebGL 2 画布，一个 `requestAnimationFrame` 循环。resize 时用页面像素量卡片和内容盒子，当作 uniform 传进去。内容全部留在画布上面的 DOM 里。
- iOS：iOS 17+ 的 SwiftUI，在 `TimelineView` 里给卡片背景层加 `colorEffect`；或 Metal（`MTKView`）。Android：API 33+ 用 AGSL `RuntimeShader` 做卡片背景（`RenderEffect`），否则 OpenGL ES 3。Flutter：`CustomPainter` 里的 `FragmentProgram`。React Native：`react-native-skia` 的 `RuntimeEffect`。

### 用在哪、不用在哪

站点写明：适合官网 Bento 栅格、功能亮点卡、定价卡、AI Agent 与配置卡片。高密度列表、数据表格、没有悬停态的触屏主界面、需要保持安静的工具视图，不宜普遍使用。Prompt 开篇点名的对象是 bento tiles, feature cards, settings and agent cards, pricing and dashboard cards。推荐先只做一页里一两张主卡片。两边的名单不完全相同，不要并成一份新名单。

### 做完核对

这些是 Prompt 第 12 节的检查项：悬停时从边缘向内亮，角上没有 X，边上没有接缝。两种色相各占一段边缘、碰上时清楚；高光和彗星比色相走得快；没有闪烁。像素成片跟着光，光强处实；点阵在 reach 处淡出。文字和控件在光上面仍可读；光上面没有只剩描边的控件。卡片和里面的面板是同一种圆角曲线，四周空隙均匀。每个滑块立刻改卡片；Reset 能恢复；循环闭合不跳。深色、浅色、减弱动效、无 WebGL 回退都看过。中端手机上 **60 fps**。

## 实现要点（示例实现，非原帖代码）

下面把 Prompt 已经写明的关系收成常量，并给出深度混合、悬停逼近和减弱动效的示例。函数是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有卡片时，把行为并进现有组件。`dt` 和 `tau` 用同一套时间单位，Prompt 没有单独写 `dt` 的单位；示例把两者都当成秒，并标明这是示例读法。Bayer 矩阵的具体 8×8 表，来源只写了 `bayer8`，没有把 64 个数抄出来，示例不补一张表再当成原文。

```ts
/** 官方 Prompt 的演示默认。对象本身是本仓库整理。 */
export const WAVE_LIGHT = {
  hoverInTau: 0.16,
  hoverOutTau: 0.32,
  loopSeconds: 33.6,
  depthK: 18,
  hueWidth: 60,
  intensity: 0.75,
  dotReach: 150,
  flow: 1,
  textGuard: 0.55,
  pixelCell: 5,
  pixelCellLight: 3.5,
  dotPitch: 12,
  cometWidth: 120,
  hairlineRest: 0.12,
  hairlineNear: 0.42,
  hairlineNearWidth: 240,
  cardRadius: 32,
  cardPad: 8,
  innerRadius: 24,
} as const;

/**
 * 示例：把到四边的距离平滑混成 depth。
 * edges 是从左、右、上、下量进去的距离，调用方先把负数收成 0。
 */
export function edgeDepth(edges: readonly [number, number, number, number], k = WAVE_LIGHT.depthK): number {
  const sum = edges.reduce((acc, e) => acc + Math.exp(-e / k), 0);
  return Math.max(-k * Math.log(sum), 0);
}

/** dt 与 tau 的单位 Prompt 没写。示例把两者都当成秒。进来用 160ms，出去用 320ms。 */
export function approach(value: number, target: number, dtSeconds: number, tauSeconds: number): number {
  return value + (target - value) * (1 - Math.exp(-dtSeconds / tauSeconds));
}

export function turn(n: number, loop: number): number {
  return 2 * Math.PI * n * loop;
}
```

```css
/* 示例：内容留在光上面，用实心或亚克力承托。色值是 Prompt 的演示默认。 */
.wave-card {
  position: relative;
  border-radius: 32px; /* 演示默认；项目有圆角 token 就改 token */
  padding: 8px;
}
.wave-card .sheet {
  border-radius: 24px; /* 32 - 8，与系列 004 同一条公式 */
  background: rgb(34 33 47 / 0.72);
  backdrop-filter: blur(24px) saturate(1.4);
}
@media (prefers-color-scheme: light) {
  .wave-card .sheet {
    background: rgb(255 255 255 / 0.7);
  }
}

/* 示例：没有 WebGL 时只留普通表面。#0f0e18 与白色是 Prompt 的回退底色。描边要淡，线宽和颜色来源没有给。 */
.wave-card.is-fallback {
  background: #0f0e18;
  border: 1px solid var(--wave-fallback-border); /* 1px 是示例，不是来源里的数 */
}
@media (prefers-color-scheme: light) {
  .wave-card.is-fallback {
    background: #fff;
  }
}
```

用法要点：内容全部留在画布上面的 DOM 里。着色器里的圆角曲线要和界面一致。浅色模式改染色，不要把深色那套加光原样搬到白底上。像素格用有序抖动，不要改成随机噪点。

## 可直接用的 Prompt（精简版）

> Light the cards already in this product from the inside when the pointer is over them: bento tiles, feature cards, settings and agent cards, pricing and dashboard cards. The usual hover is a lift, a shadow, or one blurred gradient on the border, all at one brightness. Split the light into layers that each start at the edge and fade inward, each with its own width and pace: a wide slow stain of the deepest shade that tints without brightening; two clashing hues that each hold a stretch of the edge and meet cleanly; narrow faster bright patches; two comets half a lap apart running round the edge; a white edge light on top; and a grid of small dithered pixels that follows the light. Outside the card, a field of fine dots fades in, in one of four patterns: Rings, Lattice, Waves, Arms. Content stays solid or acrylic, so the light sits under it. Dark mode adds light. Light mode tints, because added light on white barely shows. Look at the existing cards first. Ask, one at a time, which cards, which palette, and who can see the tuning panel. Wait for my go-ahead. Do not change layout or copy. Every number below is a demo default from the author's prompt, not a hard requirement.
>
> Drive the light with one clock. The demo loop is 33.6s, scaled by Flow. Waves use page-space sine, not the outline, so the edge does not seam. Hover eases in with a 160ms time constant and out with 320ms. Measure depth by blending the four side distances with K = 18, not with the true distance to a rounded rectangle, which creases into an X. Hue width defaults to 60px and also scales the stain, bright patches, and comets. Intensity defaults to 75%. Dot reach defaults to 150px. Text guard defaults to 55%, with a soft edge, and the pixels and the stain take only part of that guard.
>
> Six demo palettes, each a stain, two clashing hues, a pale bright, and one dot pattern: Lagoon, Aurora, Halo for dark; Spark, Frost, Citrus for light. Brand colours use the same four-colour structure. On light, drop inner strokes, use white dots, and keep only a close grey shadow. Keep corners concentric: the demo card is radius 32 with padding 8, so the inner sheet is 24. Match the shader outline to the UI corner curve. Reduced motion still lights the card on hover, but nothing drifts or runs round the edge. Without WebGL, keep a plain surface and no light. After the change, check both themes, the fallbacks, readable text, and that the loop closes without a jump.

上面是改写，不是原文。完整 Prompt 见[作者站点](https://vibedesign.tips/zh/034-bento-cards/)；回复帖是同一则 Prompt 的发布处：https://x.com/Kubai087/status/2134818243877781910 。

## 常见错误

- 悬停仍是整圈同一亮度的模糊渐变，或只做上浮和投影。五层没有拆开，节奏也没有分开。
- 用到圆角矩形的真实距离去画宽光，角上出现 X 形折痕。
- 波沿轮廓走，角度绕回时边上出现接缝。
- 两种撞色过渡太宽，交界糊成发灰的中间色。
- 把站点五层表里的「高光层」和 Prompt 里单独写的彗星合成一层，却丢掉半圈间距和绕行。
- 像素格改成随机噪点或粒子。浅色仍用深色那套 5px 格子和较低门槛。
- 白底上继续加光，层次看不出来。浅色仍用彩色投影，或内部还留着描边。
- 输入框和按钮只留描边，彩光从中间透过来。文字区的光没有减弱，或减弱的边缘硬得像又一个盒子。
- 内层面板圆角和卡片圆角写成同一个数。着色器轮廓和界面圆角不是同一种曲线。
- 高密度列表、数据表、没有悬停的触屏主界面上到处铺这套光。
- 滑块改完不立刻生效。Reset 在没改过数时也一直露着。改 Flow 时去改时钟当前值，画面跳一下。
- 减弱动效时把悬停光也关掉，或光还在流动、绕行。没有 WebGL 时卡片直接空白，而不是退回普通表面。
- 光灭了还在每帧重画。画布铺满整页，或像素密度超过 2x。
- 把介绍帖视频里的画面写成规则。把「视频 33.6 秒」和「loop 33.6s」说成来源已经声明是同一件事。
- 把中文页的色系用词和 Prompt 的色值表并成一份新的颜色名字。
- 还没列出现有卡片、没等点头，就开始改。改了布局或文案。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2134813601856647361 （2026-12-21 00:50:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-12-20）
- Prompt 回复：https://x.com/Kubai087/status/2134818243877781910 （2026-12-21 01:08:27 UTC）。回复与作者站点、技能页上的 Prompt 是同一则
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/034-bento-cards/
- 英文页同一条：https://vibedesign.tips/034-bento-cards/ （标题 Layered wave light）
- 站点上的技能页（同一则 Prompt；页面中文题为「分层波形光效果」）：https://vibedesign.tips/skills/kubai-bento-cards/SKILL.md
- 站点正文提到的系列 004（同心圆角）在本仓库：`reference/shape/004-concentric-radius-superellipse.md`
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附 33.6 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `WAVE_LIGHT`、`edgeDepth`、`approach`、`turn`，以及亚克力面板和无 WebGL 回退的 CSS，是本仓库整理 / 示例实现。感谢 [@Kubai087](https://x.com/Kubai087) 公开这条技巧与原版 Prompt。
