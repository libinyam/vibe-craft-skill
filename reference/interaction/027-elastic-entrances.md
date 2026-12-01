# 027 · 让元素的入场更精致
**Making UI entrances feel more refined**

> 分类：交互 Interaction · 原帖：[2026-11-30](https://x.com/Kubai087/status/2127553264422129781) · Prompt：[作者回复](https://x.com/Kubai087/status/2127571505987162195) · 演示：[作者站点](https://vibedesign.tips/zh/027-elastic-entrances/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。五条原则来自介绍帖；站点把每条写具体了，并指向系列 011 的先快后慢曲线。Prompt 里的默认值、分场景预设、调参面板和验收方式会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-12-01 00:00:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-11-30。Prompt 回复为 2026-12-01 01:12:30 UTC。介绍帖附约 38 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[让元素的入场更精致](https://vibedesign.tips/zh/027-elastic-entrances/)」，英文页题为 [Making UI entrances feel more refined](https://vibedesign.tips/027-elastic-entrances/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。

## 原理

入场不只是淡入淡出，也不只是滑一下。如果菜单或弹窗只在原地渐显，或者一律从中心等比放大，看起来就像凭空冒出来，和刚才那一步对不上。介绍帖的核心是：把位移、形变和透明度组合起来——往哪边走、曲线怎么走、形变多大、周围谁跟着动、透明度从哪起、以多快变实，都会影响质感。

作者站点把五条原则写具体了：

1. **适度的惯性与回弹。** 展开式组件落位时可以略微越过终点再回来，但幅度要克制：越大回弹越小。抽屉、底部面板和整页切换不回弹。退场为了尽快让出视线，也不回弹。
2. **从触发器的方向展开。** 有明确触发器的元素，原点放在靠近触发器的一侧，沿展开方向先压扁再恢复。没有明确触发点的居中面板，才从中心均匀缩放。
3. **节奏要快。** 工具型界面用先快后慢的曲线，点下去时元素已经走完大半，只在末端轻轻落定。透明度要比形变先完成；动得越快，位移和缩放的幅度就要越小。
4. **让关联元素一起变化。** 预览、弹窗、抽屉出现时，底层可以略微后退并模糊；手风琴、列表插入、Toast 则让同层邻居让位。只让新出现的元素回弹，背景不回弹。
5. **容器与内容错开入场。** 外框先动，里面的按钮或正文晚一点点跟上来。列表、卡片只需错开最前面几项，其余一并出现。

这是改产品里已有组件和模块的入场、退场和周围联动，不是另做一页演示。下面的数是起点。项目里已有动效 token、曲线和组件库选项，就沿用那些。没有问过，不要加依赖。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt。动手之前先找到会「出现、打开、展开或被替换」的东西：

- 菜单、子菜单、下拉、Popover、Tooltip、Hover Card、弹窗、底部面板、抽屉、命令面板、点击内容打开的预览；浮动工具栏；Toast 和横幅；手风琴和展开区块；列表、网格、卡片的加载与增删；标签页；页面或路由切换。
- 每一处记下：它是自己写的，还是某个库（Radix、Headless UI、Floating UI、MUI、Ant Design、Motion / Framer Motion、React Spring、View Transitions、SwiftUI、Compose）；由什么触发、从哪边来、有多大、周围该不该跟着动；现在的 transform、origin、时长、曲线、透明度；关闭会不会把正在打开的动画从起点掐掉。
- 再找到项目里的动效 token（时长、曲线、弹簧）、`prefers-reduced-motion` 怎么处理，以及现成的滑块、分段控件和面板。
- 用几行说清发现，然后问调参面板（见下文）放哪：只在开发环境（官方 Prompt 的推荐）、放在开关后面，还是不要这块。

### 适度的惯性与回弹

介绍帖：菜单、下拉、内容较少的弹窗，入场时略微回弹，更接近真实物体；幅度控制在几个百分点以内，组件越大，回弹越小。

作者站点补充：抽屉、底部面板和整页切换完全不回弹——面积越大，回弹造成的晃动越明显。退场也不回弹。

官方 Prompt 把「多大算大」写成可执行的默认：

- 从触发器打开的小东西（菜单、Popover、小弹窗、Chip）可以越过终点几个百分点再落定。
- 较大的窗口最多约 **3%**。
- 底部面板、抽屉、通栏面板和整页：**0**。
- 文字本身不单独回弹；背后的页面也不回弹。

### 从触发器的方向展开

介绍帖：Tooltip、级联菜单、手风琴这类有明确触发器的元素，从触发器所在方向展开：原点放在触发器一侧，沿展开方向先压扁再恢复。这样更连贯，也更跟手。

作者站点补充：

- 从按钮下方打开的菜单，纵向压扁、横向几乎不变，像从按钮里向下长出来，而不是从半空放大。
- 侧向级联子菜单改为横向压扁；空间不够翻到另一侧时，展开起点（origin）也跟着翻。
- 点击内容打开的预览，从点击位置长出来。
- 只有没有明确触发点的居中面板，才从中心均匀缩放。从屏幕边缘滑入的，就从那条边进来。

官方 Prompt 的默认起点（原则，不是某一个预设的特例）：原点放在触发器一侧（按钮旁的角、父级的边、或点击位置），先往触发器回退 **6–8px**；沿展开轴压到约 **0.86**，垂直于展开轴约 **0.96**。翻转时，压扁方向和偏移一起转。

### 节奏要快

介绍帖：多用先快后慢的曲线。透明度要比形变先完成，回弹时元素已经完全可见；变化越快，幅度就要越小，避免画面跳得太猛。

作者站点补充：工具型界面的动效是为了衔接，不是让人停下来看动画。点下去的瞬间，元素应该已经到位大半，只留末端轻轻落定。先快后慢的曲线见系列 011；本分支基于 main，011 尚未合入，作者站点有同一条。不要在半透明时边显影边晃。

官方 Prompt 的默认：

- 默认曲线：`cubic-bezier(0.22, 1, 0.36, 1)`；小浮层需要回弹时用 `cubic-bezier(0.2, 1.45, 0.35, 1)`。
- 多数入场 **150–360ms**。透明度大约用形变时长的一半，落定前就已经完全不透明。
- 越短越小：约 **120ms** 的入场，位移不超过 **4px**，缩放从 **0.98** 起；约 **360ms** 的才可以把沿轴缩放做到 **0.86**。
- 退场更短，约 **140–160ms**，用 ease-in，不回弹。

### 让关联元素一起变化

介绍帖：为了突出入场，或交代页面切换的层级，可以让背景向后缩小并模糊，或让周围元素让出位置。这是 iOS 里常见的做法。只让新出现的元素回弹，背景不回弹。

作者站点把「前后层」和「同层」分开写：

- 前后层：预览、弹窗或抽屉出现时，底层略微缩小并模糊，焦点自然落到前景。
- 同层：手风琴展开时下方模块同步下移；列表插入新项、弹出新 Toast 时，周围平滑让位，不要生硬挤开。
- 背景是视线的参照，一旦跟着回弹，整屏都会晃。

官方 Prompt 的默认：弹窗或预览背后的内容退到 `scale(0.95)`，模糊约 **4px**，时长 **360ms**，曲线 `cubic-bezier(0.2, 0.9, 0.1, 1)`，溶进它自己的背景色，不回弹。同层让位与入场用同一条曲线、同一段时间：展开区块下面的内容跟高度一起走，列表项靠拢或让出缝，Toast 堆跟着移。卡片打开成一页这类连续状态，应该作为同一个元素移动，而不是拆掉再换一个。

### 容器与内容错开入场

介绍帖：各部分的起点略有先后，动画会更有层次。例如工具栏先展开容器，再让内容跟上，就有延伸和生长的感觉。

作者站点补充：外框和内部图标、文字如果同一瞬间整齐出现，会像一块贴图。即使完全不回弹，错开一点也立刻有层次。手风琴先撑开面板再显正文；预览窗主体先落位，再出现角落按钮。列表或卡片组只需错开最前面几项，其余一并呈现，既有节奏又不会拖慢浏览。

官方 Prompt 的默认：容器先动；里面的内容晚 **20–30ms**，从宽度的约 **4%**（**6–10px**）滑入，透明度从 **0.72** 或 **0** 起。列表或网格项间隔 **20–40ms**，大约到第 **8** 项为止，后面的一起出现。

### 分场景预设

这些默认全部来自官方 Prompt，是上面五条原则在具体组件上的起点，不是介绍帖或站点正文里的数。项目已有 token，就对到现有名字上。

| 场景 | 起点 / 原点 | 形变与回弹 | 透明度 | 周围 |
|---|---|---|---|---|
| 菜单 / 下拉（触发器上或下） | 靠近触发器的角；`translateY(±6px) scale(0.96, 0.86)`，偏移指向触发器 | 360ms `cubic-bezier(0.2, 1.45, 0.35, 1)`（越过约 6.6%） | 170ms ease | — |
| 侧向子菜单 | 向右开：origin `left center`，`translateX(-8px) scale(0.88, 0.98)`；翻到左侧则反向 | 同菜单 | 同菜单 | — |
| 居中面板（命令面板、搜索、居中弹窗） | origin `center`，`translateY(8px) scale(0.94)` | 阻尼比约 0.68 的弹簧，约 180ms 落定（约 5% 越过）；CSS 用 Prompt 给出的 `linear()` 采样，回退为 150ms `cubic-bezier(0.18, 1.32, 0.32, 1)` | 80ms ease-out | 按键后约 280ms 还没打开，就取消入场、直接显示 |
| 点击内容打开的窗口（链接 / 文件预览、看图、卡片详情） | 原点是点击位置，并限制在窗口内；从 `scale(0.78)` 起 | 弹簧 stiffness 600、damping 26（约 540ms，尺寸上约 3% 越过） | 110ms ease-out | 背后按「关联元素」后退；窗口自己的按钮晚 60ms，从 `scale(0.7)` 起，更软的弹簧（stiffness 640、damping 38） |
| 内容上的工具栏（选中文字、浮动操作） | 不回弹。表面 140ms 淡入，并从 `translateY(-3px) scale(0.96)` 用 160ms ease 落定 | 材质从宽度 0 撑开，240ms；内容区再晚 20ms、260ms；按钮从左侧 6–10px、透明度 0.72 滑入，280ms，起点再晚 30ms。曲线均为 `cubic-bezier(0.22, 1, 0.36, 1)` | 与表面淡入一起 | — |
| Tooltip / Hover Card | 从触发器那一侧来，向触发器平移 4px、`scale(0.97)` | 140ms `cubic-bezier(0.22, 1, 0.36, 1)`，不回弹 | 100ms | — |
| 手风琴 / 展开区块 | 高度从 0 长到内容（`interpolate-size: allow-keywords`、`grid-template-rows: 0fr → 1fr`，或量出的高度） | 280ms `cubic-bezier(0.22, 1, 0.36, 1)`；收起 200ms，内容先淡出 | 内容晚 40ms 淡入并下移 6px | 下方模块跟高度一起走；chevron 用同一条曲线转动 |
| 列表 / 网格 / 卡片加载或变化 | 项上移 8px 并淡入 | 间隔 30ms，最多约 8 项，其余一起 | 与位移一起 | 新增项先把自己的高度从 0 打开、邻居让位，再淡入；删除则先淡出，再收缝 |
| Toast / 横幅 | 从所在那条边外 12px、`scale(0.96)` | 弹簧 stiffness 600、damping 30 | 与形变一起 | 已经在场的 Toast 用同一条弹簧让位 |
| 标签页、底部面板、抽屉、页面切换 | 离开的一层 120ms 淡出，并向离开方向移 8px；进来的一层从该方向 8px 外进入，240ms `cubic-bezier(0.22, 1, 0.36, 1)` | 底部面板和抽屉从边缘滑入，不回弹 | 进入层透明度 160ms | 整页背后按「关联元素」后退 |

居中面板的 `linear()` 采样值见下方 `ENTRANCE.panelSpringLinear`，来自官方 Prompt，不要改写成另一条弹簧。

### 每一种都要守的

这些来自官方 Prompt：

- 只动画 `transform` 和 `opacity`（布局必须让位时再加上高或宽）。动画结束后清掉 `will-change`。
- 关闭或下一次打开，要从当前进度打断，不要跳回起点。快速连点开关，不能把元素卡在半透明、半路或错误位置。
- 元素本身已经用 `transform` 定位时（例如 `translate(-50%)` 居中），入场要叠在上面（Web Animations API 可用 `composite: "add"`），落点必须还是原来的位置。
- 弹簧：CSS 里把弹簧采样成 `linear()`，好走合成层。接受 stiffness / damping 的库（Motion、React Spring）用上面的数，质量为 1；SwiftUI 和 Compose 用阻尼比加 duration / response。
- `prefers-reduced-motion`：不要压扁、偏移、错开和回弹，只做透明度变化；布局变化立刻到位。

### 调参面板

官方 Prompt 建议做一个小的浮动面板，在真实界面上现场调这些数，而不是另做演示页。先问放哪，再做。

- 产品里用到的每种预设一档；每档一行一个参数：名字、滑块（轨道上标出默认值）、带单位的数值。
- 菜单：起始高度缩放 0.86（0.5–1）、偏移 6px（0–24）、回弹把 `cubic-bezier(0.2, y1, 0.35, 1)` 的 y1 从 1.45 调到 1–2.2（显示为越过 +6.6%，范围 0–33%）。子菜单起始宽度缩放到 0.88，偏移 8px，回弹同菜单。居中面板起始缩放 0.94（0.6–1），阻尼比 0.68（0.35–1）。预览起始缩放 0.78（0.5–1），在 stiffness 600 下阻尼 26（16–50）。工具栏：按钮落后表面 30ms（0–120），内容区落后这段的三分之二；滑入 10px（0–40）。其余类型提供时长、偏移和错开，用上面的默认。每一档再加一个总速度系数，默认 1（0.5–2）。
- 旁边有 1x / 0.25x 和 Replay；松开滑块也重放当前元素。有改动才出现 Reset，只把当前这一档恢复默认。
- 下方画进度曲线，标出回弹峰值和对应毫秒，随滑块更新。
- 面板写入组件正在读的同一套 token；Copy 按项目的 token 格式复制当前值。优先用项目已有的滑块和分段控件。

### 诊断表

改代码之前交一张表，一行一个元素（来自官方 Prompt）：

| 元素 | 由什么触发、从哪来 | 预设（上表对应行） | 现在（transform、origin、时长、曲线、周围谁在动） | 改动 |

共享改动（动效 token、弹簧辅助函数、错开辅助函数、表面组件）和单点改动分开写。问要改哪几行，只改点头的那些。

### 改完怎么验

这些来自官方 Prompt。把动画放到 25% 速度看：每个元素从它的触发器长出来，沿展开方向压扁，落定前已经完全可见，回弹不超过它体量允许的范围。翻到左侧的子菜单从右边缘压扁并偏移；预览从精确的点击位置长大；背后的页面不回弹。手风琴下方、新列表项周围、Toast 堆用同一条曲线让位，没有跳动。容器先于内容；列表错开到约 8 项就停止。快速连点不会卡住。打开减弱动画后，只剩淡入淡出。调参面板的每个滑块都会现场作用，Reset 回到上面的默认。

## 实现要点（示例实现，非原帖代码）

下面把官方 Prompt 的默认收成常量，并给出原点、起始变换、是否允许回弹、列表错开和叠加入场的示例函数。这是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已有 Motion、React Spring 或 View Transitions 时，优先改现有 token 和库选项，不要再平行实现一套。

```ts
export const ENTRANCE = {
  easeOut: "cubic-bezier(0.22, 1, 0.36, 1)",
  bounceEase: "cubic-bezier(0.2, 1.45, 0.35, 1)", // 约 +6.6%
  recedeEase: "cubic-bezier(0.2, 0.9, 0.1, 1)",
  panelFallbackEase: "cubic-bezier(0.18, 1.32, 0.32, 1)",
  // 官方 Prompt 为居中面板给出的 spring 采样，不要改写成另一条曲线
  panelSpringLinear:
    "linear(0, 0.0617, 0.2047, 0.3798, 0.5541, 0.708, 0.8325, 0.9253, 0.9888, 1.0278, 1.0478, 1.0542, 1.0518, 1.0446, 1.0352, 1.0256, 1.0171, 1.01, 1.0047, 1.0011, 1)",
  durationMin: 150,
  durationMax: 360,
  exitMin: 140,
  exitMax: 160,
  offsetMin: 6,
  offsetMax: 8,
  squashAlong: 0.86,
  squashAcross: 0.96,
  recedeScale: 0.95,
  recedeBlur: 4,
  recedeMs: 360,
  contentLagMin: 20,
  contentLagMax: 30,
  contentSlideMin: 6,
  contentSlideMax: 10,
  contentStartOpacity: 0.72,
  staggerMin: 20,
  staggerMax: 40,
  staggerCap: 8,
  largeWindowBounce: 0.03,
} as const;

export type EntranceSide = "top" | "bottom" | "left" | "right" | "center" | "click";

/** 把 transform-origin 放到靠近触发器的那一边；点击预览用具体坐标，并限制在窗口内。 */
export function entranceOrigin(
  side: EntranceSide,
  click?: { x: number; y: number; viewport: { width: number; height: number } },
): string {
  if (side === "center") return "center";
  if (side === "click" && click) {
    const x = Math.min(Math.max(click.x, 0), click.viewport.width);
    const y = Math.min(Math.max(click.y, 0), click.viewport.height);
    return `${x}px ${y}px`;
  }
  const map = {
    bottom: "top center",
    top: "bottom center",
    right: "left center",
    left: "right center",
  } as const;
  return side in map ? map[side as keyof typeof map] : "center";
}

/** 沿展开方向压扁，并向触发器回退一点。数值取 Prompt 原则里的默认。 */
export function entranceFrom(
  side: Exclude<EntranceSide, "click">,
  opts?: { offset?: number; along?: number; across?: number },
): string {
  const offset = opts?.offset ?? (side === "left" || side === "right" ? ENTRANCE.offsetMax : ENTRANCE.offsetMin);
  const along = opts?.along ?? ENTRANCE.squashAlong;
  const across = opts?.across ?? ENTRANCE.squashAcross;
  if (side === "center") return `translateY(8px) scale(0.94)`;
  if (side === "bottom") return `translateY(-${offset}px) scale(${across}, ${along})`;
  if (side === "top") return `translateY(${offset}px) scale(${across}, ${along})`;
  if (side === "right") return `translateX(-${offset}px) scale(${along}, ${across})`;
  return `translateX(${offset}px) scale(${along}, ${across})`;
}

export function opacityDuration(transformMs: number): number {
  return Math.round(transformMs / 2);
}

/** 越大回弹越小；抽屉、底部面板、通栏和整页为 0。 */
export function maxBounce(kind: "small" | "large-window" | "none"): number {
  if (kind === "none") return 0;
  if (kind === "large-window") return ENTRANCE.largeWindowBounce;
  return 0.066; // 与菜单所用 bounceEase 的约 6.6% 越过对应，仅作上限
}

/** 列表 / 网格只错开前 staggerCap 项，其余起点相同。 */
export function staggerDelay(index: number, step = 30, cap = ENTRANCE.staggerCap): number {
  return Math.min(index, cap - 1) * step;
}

/**
 * 已有定位用的 transform 时，入场要叠加上去，而不是替换。
 * 这是本仓库对官方 Prompt「composite: add」一句的示例写法。
 */
export function playEntrance(
  el: HTMLElement,
  keyframes: Keyframe[],
  ms: number,
  easing: string,
): Animation {
  const animation = el.animate(keyframes, {
    duration: ms,
    easing,
    fill: "both",
    composite: "add",
  });
  animation.finished.finally(() => {
    el.style.willChange = "auto";
  });
  return animation;
}

/** 新的打开或关闭从当前进度接着走，不跳回 0。 */
export function interruptWith(current: Animation | undefined, next: () => Animation): Animation {
  if (current && current.playState !== "finished") current.cancel();
  return next();
}
```

用法要点：

- 入场曲线默认 `ENTRANCE.easeOut`，小菜单 / 下拉需要回弹时改 `bounceEase`。透明度时长用 `opacityDuration`，保证落定前已经完全可见。
- 菜单、子菜单翻转时，同时改 `entranceOrigin` 和 `entranceFrom` 的方向，不要只翻位置、不翻起点。
- 背后后退用 `recedeScale` / `recedeBlur` / `recedeMs` / `recedeEase`，且 `maxBounce("none")`。同层让位（手风琴高度、列表缝、Toast 堆）跟入场同一条曲线、同一段时间。
- 列表加载用 `staggerDelay`，第 8 项之后不再增加延迟。
- 退场 140–160ms、ease-in、不回弹，且比入场短。
- `prefers-reduced-motion: reduce` 时只做透明度，立刻改布局，不要压扁、偏移、错开或回弹。
- 已在用 Motion / React Spring：质量 1，弹簧数对到对应预设（居中面板用阻尼比 0.68；预览 stiffness 600、damping 26；Toast stiffness 600、damping 30）。CSS 居中面板优先用 `panelSpringLinear`，不要另采样一条。
- 命令面板如果在按键后约 280ms 还没出现，就取消入场动画，直接显示。
- 调参面板写入同一份 `ENTRANCE`（或项目里的 token），不要维护两套数。

```css
@media (prefers-reduced-motion: reduce) {
  .entrance,
  .entrance * {
    animation: none !important;
    transition: opacity 120ms linear !important;
    transform: none !important;
  }
}
```

## 可直接用的 Prompt（精简版）

> Refine how things already come into view in my product (menus, submenus, dropdowns, popovers, tooltips, hover cards, dialogs, sheets, drawers, palettes, click-to-open previews, floating toolbars, toasts, accordions, lists and cards, tab panels, and route changes). An entrance is movement, deformation and opacity together, plus whatever sits around the element. Diagnose first, and change only the rows I approve. Work in my code, stack and motion tokens; do not add a dependency without asking. Keep what each element shows, where it ends up and what triggers it. Values below are defaults.
>
> Find every entrance and the component behind it. Note the trigger, the direction, the size, what around it should move, and today's transform, origin, duration, curve, opacity, and whether a close interrupts an open from its current position. Find the motion tokens and how reduced motion is handled. Tell me what you found in a few lines, then ask where a live tuning panel should live: development only (recommended), behind a toggle, or not at all.
>
> Bounce a little, sized to the element: a few percent for small trigger-opened things, at most about 3% for a large window, none for sheets, drawers, full panels and pages. Text and the page behind never bounce. Exits never bounce.
>
> Come from the trigger. Put the origin on that side (or the point clicked) and start 6-8px back toward it. Squash about 0.86 along the opening axis and 0.96 across it; flip the squash and the offset when the side flips. A centred panel with no trigger scales evenly; an edge sheet comes from that edge.
>
> Be fast, and smaller when shorter. Use cubic-bezier(0.22, 1, 0.36, 1), or cubic-bezier(0.2, 1.45, 0.35, 1) when a small overlay should bounce. Most entrances take 150-360ms. Opacity finishes in about half the transform time. A 120ms entrance moves at most 4px and scales from 0.98; a 360ms one may squash to 0.86. Leaves take about 140-160ms on ease-in.
>
> Related elements move with it. Behind a dialog or preview, the page recedes to scale(0.95) and blurs about 4px over 360ms on cubic-bezier(0.2, 0.9, 0.1, 1), with no bounce. Neighbours that share the space make room on the same curve and time. A card that becomes a page moves as one element.
>
> The container leads; content follows 20-30ms later, from 6-10px and opacity 0.72 or 0. Lists stagger 20-40ms, about eight items, then the rest together.
>
> Use the measured presets in the reference file for menus, submenus, centred panels (spring damping ratio ~0.68, or the official linear() sample; if it opens more than about 280ms after a key press, show it at once), click previews, toolbars (no overshoot), tooltips, accordions, lists, toasts, and tab / sheet / page changes. Animate only transform and opacity (and height or width when the layout must move). Interrupt from the current position. If the element is already positioned with a transform, add the entrance on top (composite: add). Reduced motion: opacity only, no squash, offset, stagger or bounce; layout snaps.
>
> If I asked for a tuning panel, put one tab per preset we actually use, with the sliders and ranges in the reference file, a 1x / 0.25x switch, Replay, Reset, a live curve, and a Copy button in my token format. Write the same tokens the components read.
>
> Before changing anything, give me one table, one row per element: Element, Triggered by / from where, Preset, Today, Change. List shared token or helper changes separately. Ask which rows to change. Afterwards, slow the motion to 25% and check the cases in the reference file.

上面是改写，不是原文。完整 Prompt 见[作者回复](https://x.com/Kubai087/status/2127571505987162195)和[作者站点](https://vibedesign.tips/zh/027-elastic-entrances/)。

## 常见错误

- 菜单或弹窗只在原地淡入，或一律从中心等比放大，看不出是从触发器长出来的。
- 有明确触发器，却没有把 `transform-origin` 放在靠近触发器的一侧；子菜单翻转后 origin 和压扁方向没有一起翻。
- 点击预览不从点击位置展开，或原点没有限制在窗口内。
- 回弹过大，或抽屉、底部面板、整页切换、退场、背景、文字也在回弹。
- 透明度跟形变同时结束，回弹或落定过程中元素还是半透明的。
- 短动画配了大位移或大缩放，画面跳动。
- 入场用了先慢后快，或退场还带越过终点的回弹。
- 弹窗 / 预览出现时背景不动，或背景跟着回弹。
- 手风琴、列表插入、Toast 把周围元素瞬间挤开，而不是用同一条曲线让位。
- 卡片打开成详情时，旧卡片消失、新页面另做一次入场，而不是连续移动。
- 容器和内部文字、图标同一瞬间出现；或列表每一项都错开，把浏览拖得很慢。
- 已有定位用的 `translate(-50%)`，入场直接覆盖它，落点跑偏。
- 关闭或再次打开时，动画从 0 重来，快速连点后卡在半透明或半路。
- 动画结束后还留着 `will-change`。
- 打开减弱动画后仍有压扁、位移、错开或回弹。
- 命令面板在按键后已经明显滞后，还播一遍入场。
- 项目已有动效 token 或 Motion / React Spring，却再写一套互不相通的数；调参面板和组件读的不是同一份 token。
- 诊断表还没点头就开始改代码，或另做一页演示而不是改产品里真实的入场。
- 把只在约 38 秒演示视频里出现的细节写成规则。
- 把介绍帖的原则、站点的展开和 Prompt 的默认混成一套新数，或补一条来源里没有的换算。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2127553264422129781 （2026-12-01 00:00:00 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-11-30）
- Prompt 回复：https://x.com/Kubai087/status/2127571505987162195 （2026-12-01 01:12:30 UTC）
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/027-elastic-entrances/
- 英文页同一条：https://vibedesign.tips/027-elastic-entrances/ （标题 Making UI entrances feel more refined）
- 先快后慢的曲线，见系列 011；本分支基于 main，该条尚未合入
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 38 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `ENTRANCE` / `entranceOrigin` / `entranceFrom` / `opacityDuration` / `maxBounce` / `staggerDelay` / `playEntrance` / `interruptWith` 写法，以及把 Prompt 默认值收成常量，是本仓库整理 / 示例实现。
