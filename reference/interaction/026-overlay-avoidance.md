# 026 · 让浮层学会避让
**How overlay components handle limited space**

> 分类：交互 Interaction · 原帖：[2026-11-29](https://x.com/Kubai087/status/2127034023092605166) · Prompt：[作者回复](https://x.com/Kubai087/status/2127034293885321653) · 演示：[作者站点](https://vibedesign.tips/zh/026-overlay-avoidance/) · 作者 [@Kubai087](https://x.com/Kubai087)（枯白）
>
> 本文是对介绍帖、作者站点同一条和附带 Prompt 的改写整理，不是原文，也没有照抄原版 Prompt。四条规则来自介绍帖；可用范围、顺序（翻转 → 平移 → 限高）、参数和跟随回差等展开，来自作者站点。Prompt 里的诊断步骤、库选项和验收方式会另行标明。「实现要点」代码为本仓库整理 / 示例实现。介绍帖时间为 2026-11-29 13:36:44 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-11-29。Prompt 回复为 2026-11-29 13:37:48 UTC。介绍帖附约 66 秒演示视频，只在视频里的细节不当成新规则。中文页题为「[空间不足时，各类浮层组件的处理方式](https://vibedesign.tips/zh/026-overlay-avoidance/)」，英文页题为 [How overlay components handle limited space](https://vibedesign.tips/026-overlay-avoidance/)。本文中文标题用介绍帖，英文标题用英文页标题。没有英文原帖。

## 原理

浮层里的字可长可短，窗口也可大可小。如果只朝一个方向打开，触发器靠近边缘、落在长列表底部、或滚进吸顶栏下面时，浮层就会被裁掉，或者盖住不该盖的东西。这是 AI 生成界面时很容易漏掉的。

介绍帖的核心是：先想清楚「极限状态」里浮层还能不能完整出现，再谈默认方向。作者站点把它收成一句：先划定可用范围，再在范围内定位。

四条规则：

1. **菜单放不下就翻转，还是太长就限高。** 容器留在视窗里，内容在里面滚；光标在菜单外滚动页面时，立刻收起。
2. **弹窗头尾常驻。** 标题和底部操作始终看得见，只滚中间。内容经常很长时，改用抽屉。
3. **Tooltip 会换向。** 超出边缘就翻到对面；带箭头时在八个方位里选。
4. **避开吸顶和吸底栏。** 任何浮层，尤其是 Tooltip，都不要压在固定顶栏或底栏上。

这是改产品里已有的菜单、气泡、Tooltip、Toast 和弹窗，不是另做一页演示。下面的数是起点。项目里已有间距、组件库选项和 token，就沿用那些。没有问过，不要加依赖。

## 规则 / 数值

先看清楚，再建议。点头的那些才改。

### 先看产品

这些来自官方 Prompt。动手之前先找到现有的浮层组件：

- 下拉菜单、右键菜单、级联子菜单、选择器；Popover；Tooltip 和跟随光标的读数气泡；Toast；弹窗和抽屉。
- 每一处记下：它是自己写的，还是某个库（Floating UI、Radix、MUI、Ant Design）；默认朝哪边、距触发器多远；会不会翻转、平移、限高；参照的是视窗还是某个父容器；是否走 Portal；什么时候重新定位。
- 再找到屏幕上固定不动的东西（吸顶导航、吸底播放条 / Tab 栏 / 输入框），以及浮层和视窗之间会裁切或滚动的容器。
- 专门去极限处看：长列表最后几行、顶栏最右侧、滚动面板里面、内容最长的那个弹窗。问题要追到组件，不要只改某一页。

用几行说清发现，再往下分拣。

### 先划定可用范围

这些来自作者站点。所有浮层都待在这个范围内：

- 视窗四边各内缩 **16px**。
- 页面里的非模态浮层，再扣除吸顶导航和吸底固定栏的高度。模态层带遮罩、接管全局操作，可以盖住这些栏，范围按整个视窗算（仍留 16px）。
- 用 Portal 挂到顶层，避免被父容器 `overflow: hidden` 裁掉。
- 打开、页面滚动、窗口缩放、以及浮层自身尺寸变化时，都要重新算位置，不要只算一次。

### 放不下就翻转，超长就限高

介绍帖：菜单太长、超出视窗时，翻到另一侧；翻完仍超出高度，就把容器限制在视窗内并留出边距，内容在里面滚动。菜单打开后，光标在菜单外滚动页面，菜单立刻淡出。

作者站点把默认位置和顺序写具体了：

- 默认在触发器下方 **8px** 处打开。
- 下方不够、上方够：向上翻。级联子菜单右侧不够，同样翻到左侧。展开动画的 `transform-origin` 跟着切到靠近触发器的那一侧。
- 翻转后如果侧向还探出视窗，沿边缘平移回安全区。
- 高度仍然超出当前这一侧的可用高度时，把容器的最大高度限制在范围内，改为内部滚动，并在截断边缘做渐隐，提示下面还有内容。
- 顺序是 **翻转 → 平移 → 限高滚动**。不要一超出就直接裁掉或改内部滚动。
- 光标在菜单外滚动页面，说明人已经回到主界面，菜单应立刻淡出收起。

适用：下拉菜单、右键菜单、级联子菜单、选择器（Select）。

参数：距视窗边缘 16px，距触发器 8px；菜单外滚动即刻淡出。

官方 Prompt 对 Floating UI 的默认写法：`offset(8)`，再加上 `flip`、`shift`、`size`（padding 16），并用 `autoUpdate` 在打开期间跟上滚动和缩放。

### 弹窗头尾常驻

介绍帖：内容多时，标题行和底部操作行必须一直看得见，只在弹窗里滚动内容。若这一幕经常很长，改用抽屉；移动端直接用通栏抽屉，从下往上展开。

作者站点补充：

- 弹窗最大高度不超过视窗安全高度（上下各留 16px）。不要按内容高度居中撑开，否则标题和确认按钮会被推到视窗外。
- 标题栏和底部操作栏固定，只滚中间。内容滚到标题下面时，浮现一条 **1px** 分隔线。
- 内容经常较长时，桌面端用侧滑抽屉，移动端用通栏底部抽屉。先建议，问过再改组件类型。

适用：长列表弹窗、设置面板、表单弹窗、协议确认。

### Tooltip 换向与跟随回差

介绍帖：Tooltip 超出视窗就翻到对面。带箭头时，可设上、下、左、右和四角共 **8** 个方位，按距各边的剩余空间来选。

作者站点补充：

- 只是靠近侧边、局部超出时，也可以沿边缘平移回来；无论翻转还是平移，箭头始终对准触发器中心。
- 图表里跟随光标的气泡：默认放在光标右下方，并完全让开光标本身。靠近右边缘时翻到光标左侧；往回走时，要比换边的位置再向内多退 **24px** 才换回右侧。用这截回差避免光标停在边界附近时左右跳动。
- 提示框、跟随气泡、抽屉和弹窗该用哪一种，见系列 009。本分支基于 main，009 尚未合入，作者站点有同一条。

适用：图标按钮和头像上的 Tooltip、图表读数气泡、跟随光标的信息卡。

### 避开吸顶与吸底固定栏

介绍帖：任意浮层，尤其是 Tooltip，都要躲开固定吸顶和吸底的容器。

作者站点把「躲开」写成可执行的规则：

- 算可用范围时，先减去这些固定栏的高度（顶栏、底栏、Tab 栏、播放条、聊天输入框）。
- Toast 停在底部固定栏上方，距栏 **16px**，不要盖住播放控件或主导航。
- 滚动时不自动关闭的浮层，一旦触发器滚进吸顶栏下面，浮层跟着藏起来，不要悬空压在导航上。
- 模态弹窗带遮罩，可以盖住顶底栏；它的可用范围按整个视窗计算。

适用：吸顶导航和吸底栏附近的 Tooltip、下拉菜单，以及底部栏上方的 Toast。

### 诊断表

改代码之前交一张表，一行一个组件（来自官方 Prompt）：

| 组件 | 用在哪 | 现在（方向、偏移、翻转 / 平移 / 限高、参照物、是否 Portal） | 会坏的情况 | 原因 | 改动 | 数值 |

问要改哪几行，只改点头的那些。

### 改完怎么验

这些来自官方 Prompt。回到每一个会坏的情况，确认浮层是完整的，并且待在可用范围内：长列表最后一行的菜单会向上翻、超长时内部可滚；内容很长的弹窗头尾仍在视窗里；贴边的 Tooltip 会换向或平移，箭头还指着触发器；跟随气泡在右边缘换侧后不会来回跳；Toast 在底栏上方；触发器滚进顶栏下时，非模态浮层跟着消失。

## 实现要点（示例实现，非原帖代码）

下面把站点里的默认值收成常量，并给出「先算范围、再翻转 / 平移 / 限高」和跟随回差的示例函数。这是本仓库整理，不是原帖或官方 Prompt 里的代码。项目已在用 Floating UI 或 Radix 时，优先改库自己的 middleware / 选项，不要再平行实现一套。

```ts
export const OVERLAY_ROOM = {
  viewportInset: 16,
  triggerGap: 8,
  toastAboveBar: 16,
  followHysteresis: 24,
  dialogDivider: 1,
} as const;

export type Rect = { x: number; y: number; width: number; height: number };

/** 非模态浮层还要让出固定栏；模态层只内缩视窗。 */
export function overlayRoom(
  viewport: Rect,
  bars: { top: number; bottom: number },
  modal: boolean,
): Rect {
  const inset = OVERLAY_ROOM.viewportInset;
  const top = inset + (modal ? 0 : bars.top);
  const bottom = inset + (modal ? 0 : bars.bottom);
  return {
    x: viewport.x + inset,
    y: viewport.y + top,
    width: Math.max(0, viewport.width - inset * 2),
    height: Math.max(0, viewport.height - top - bottom),
  };
}

export type Side = "top" | "bottom" | "left" | "right";

/** 菜单：先在首选侧放下，不够就翻到对侧，再沿该侧平移，最后限高。 */
export function placeMenu(input: {
  trigger: Rect;
  menu: { width: number; height: number };
  room: Rect;
  preferred: Side;
  gap?: number;
}): { x: number; y: number; width: number; height: number; side: Side; origin: string } {
  const gap = input.gap ?? OVERLAY_ROOM.triggerGap;
  const { trigger, menu, room } = input;

  const fits = (side: Side) => {
    if (side === "bottom") return trigger.y + trigger.height + gap + menu.height <= room.y + room.height;
    if (side === "top") return trigger.y - gap - menu.height >= room.y;
    if (side === "right") return trigger.x + trigger.width + gap + menu.width <= room.x + room.width;
    return trigger.x - gap - menu.width >= room.x;
  };

  const opposite: Record<Side, Side> = { top: "bottom", bottom: "top", left: "right", right: "left" };
  let side = input.preferred;
  if (!fits(side) && fits(opposite[side])) side = opposite[side];

  let x = side === "left" ? trigger.x - gap - menu.width
    : side === "right" ? trigger.x + trigger.width + gap
    : trigger.x;
  let y = side === "top" ? trigger.y - gap - menu.height
    : side === "bottom" ? trigger.y + trigger.height + gap
    : trigger.y;

  // 平移：沿视窗边缘收回安全区
  x = Math.min(Math.max(x, room.x), room.x + room.width - menu.width);
  y = Math.min(Math.max(y, room.y), room.y + room.height - menu.height);

  const maxW = room.x + room.width - x;
  const maxH = room.y + room.height - y;
  const width = Math.min(menu.width, maxW);
  const height = Math.min(menu.height, maxH);

  const origin = side === "bottom" ? "top left"
    : side === "top" ? "bottom left"
    : side === "right" ? "top left"
    : "top right";

  return { x, y, width, height, side, origin };
}

export type Placement = Side | "top-start" | "top-end" | "bottom-start" | "bottom-end";

const TOOLTIP_ORDER: Placement[] = [
  "top", "bottom", "left", "right",
  "top-start", "top-end", "bottom-start", "bottom-end",
];

/** 带箭头 Tooltip：按剩余空间在 8 个方位里选一个能完整放下的。 */
export function chooseTooltipPlacement(
  trigger: Rect,
  tooltip: { width: number; height: number },
  room: Rect,
  gap = OVERLAY_ROOM.triggerGap,
): Placement {
  const score = (p: Placement) => {
    const placed = anchorTooltip(trigger, tooltip, p, gap);
    const overflowX = Math.max(0, room.x - placed.x) + Math.max(0, placed.x + tooltip.width - (room.x + room.width));
    const overflowY = Math.max(0, room.y - placed.y) + Math.max(0, placed.y + tooltip.height - (room.y + room.height));
    return overflowX + overflowY;
  };
  return [...TOOLTIP_ORDER].sort((a, b) => score(a) - score(b))[0];
}

export function anchorTooltip(
  trigger: Rect,
  tooltip: { width: number; height: number },
  placement: Placement,
  gap = OVERLAY_ROOM.triggerGap,
): { x: number; y: number } {
  const midX = trigger.x + trigger.width / 2;
  const midY = trigger.y + trigger.height / 2;
  const cx = midX - tooltip.width / 2;
  const cy = midY - tooltip.height / 2;
  switch (placement) {
    case "top": return { x: cx, y: trigger.y - gap - tooltip.height };
    case "bottom": return { x: cx, y: trigger.y + trigger.height + gap };
    case "left": return { x: trigger.x - gap - tooltip.width, y: cy };
    case "right": return { x: trigger.x + trigger.width + gap, y: cy };
    case "top-start": return { x: trigger.x, y: trigger.y - gap - tooltip.height };
    case "top-end": return { x: trigger.x + trigger.width - tooltip.width, y: trigger.y - gap - tooltip.height };
    case "bottom-start": return { x: trigger.x, y: trigger.y + trigger.height + gap };
    case "bottom-end": return { x: trigger.x + trigger.width - tooltip.width, y: trigger.y + trigger.height + gap };
  }
}

/**
 * 跟随光标的气泡：默认在指针右下并让开指针；
 * 贴右边缘时换到左侧，往回要多退 hysteresis 才换回来。
 */
export function followPointerSide(
  pointerX: number,
  bubbleWidth: number,
  room: Rect,
  current: "right" | "left",
  hysteresis = OVERLAY_ROOM.followHysteresis,
): "right" | "left" {
  const roomRight = room.x + room.width;
  const rightFits = pointerX + bubbleWidth <= roomRight;
  const rightFitsWithHysteresis = pointerX + bubbleWidth <= roomRight - hysteresis;
  if (current === "right") return rightFits ? "right" : "left";
  return rightFitsWithHysteresis ? "right" : "left";
}
```

用法要点：

- 每次打开、滚动、缩放、以及浮层自己变高变宽时，用当前视窗和固定栏高度重算 `overlayRoom`，再调用 `placeMenu` / `chooseTooltipPlacement`。
- 菜单的 `origin` 交给 CSS `transform-origin`，翻转到上方或左侧时动画从靠近触发器的一边长出来。
- 限高之后，在容器底部（或截断的那一边）加渐隐，提示里面还能滚。
- 菜单打开期间，若滚的是页面、且指针不在菜单里，立刻淡出关闭。
- 弹窗的最大高度用 `overlayRoom(..., modal: true).height`，标题栏和操作栏 `position: sticky`（或同等做法），内容滚动过标题时再显示 1px 分隔线。
- Toast 的底边 = 视窗底 − 底栏高度 − `toastAboveBar`。
- 非模态浮层的触发器一旦进入吸顶栏的占用范围，把浮层藏起来。
- 项目已在用 Floating UI：`offset(8)`、`flip`、`shift`、`size({ padding: 16 })`、`autoUpdate`。已在用 Radix 等带碰撞检测的库，就打开对应选项，不要在库外面再算一遍。

## 可直接用的 Prompt（精简版）

> Check the overlay components my product already has (menus and dropdowns, popovers, tooltips, toasts and dialogs). Find where each one breaks at the extremes, and fix the cause in the component so every use site gets the fix. Diagnose first, and change only the rows I approve. Work in my code and components; do not add a dependency without asking. Values below are defaults.
>
> Mark out the room first, then place the overlay inside it. The room is the window minus 16px on each side; for non-modal overlays, also minus the sticky header and any fixed bottom bar. Modal layers may cover those bars. Render overlays in a portal. Place again on open, on scroll, on resize, and when the overlay's own size changes.
>
> Menus and dropdowns sit 8px from the trigger. If the preferred side has no room, flip to the other side, then shift along it into the room. If still too tall, cap the height to the room and scroll inside; fade the clipped edge. If the page scrolls while the pointer is outside the menu, fade it out and close. Floating UI: offset(8), flip, shift, size with padding 16, and autoUpdate. Move transform-origin to the side nearest the trigger when it flips.
>
> Dialogs are no taller than the window less 16px. The title bar and the action bar stay put; only the content between them scrolls, with a 1px line once content passes under the title. Where the content is often long, suggest a side drawer on desktop and a full-width bottom sheet on phones, and ask me before changing the component type.
>
> Tooltips that overflow an edge flip to the opposite side, or shift along it; the arrow keeps pointing at the trigger center. With an arrow, choose among 8 placements (top, bottom, left, right, and the four corners) by the room on each side. A tooltip that follows the pointer sits clear of the cursor, defaults to its lower right, moves to the other side by an edge, and comes back only once the pointer is 24px further in.
>
> No non-modal overlay covers a sticky header or a bottom bar. Toasts sit 16px above the bottom bar. An overlay whose trigger scrolls under the header hides with it.
>
> Before changing anything, give me one table, one row per component: Component, Used in, Today, Cases that fail, Cause, Fix, Values. Ask me which rows to change. Afterwards, go back to every failing case and check that the overlay opens whole, inside the room.

上面是改写，不是原文。完整 Prompt 见[作者回复](https://x.com/Kubai087/status/2127034293885321653)和[作者站点](https://vibedesign.tips/zh/026-overlay-avoidance/)。

## 常见错误

- 浮层只朝一个固定方向打开，靠近边缘或列表底部时被视窗裁切。
- 参照的是某个 `overflow: hidden` 的父容器，而不是视窗；也没有走 Portal。
- 只在打开时算一次位置，滚动或缩放后不再更新。
- 非模态浮层的可用范围没有扣除吸顶、吸底栏，Tooltip 或菜单压在导航或播放条上。
- Toast 贴着视窗底部，盖住了底部 Tab 或播放控件。
- 触发器已经滚进吸顶栏下面，浮层还悬空留在导航上。
- 菜单一超出高度就直接裁掉，没有先翻转、再平移，最后才限高内滚。
- 限高后没有内部滚动，也没有截断边缘的渐隐。
- 光标在菜单外滚动页面时，菜单还开着。
- 长内容弹窗按内容高度居中撑开，标题或确认按钮跑到视窗外。
- 内容经常很长，却仍用居中弹窗，而不是侧滑抽屉或移动端通栏底部抽屉。
- 带箭头的 Tooltip 超出后只做平移、不会换向，或换向后箭头不再对准触发器。
- 跟随光标的气泡贴边换向后没有 24px 回差，在边界附近左右跳。
- 项目已有 Floating UI / Radix，却在旁边再写一套定位，而不改库的 middleware 或选项。
- 诊断表还没点头就开始改代码，或另做一页演示而不是改产品里真实的浮层。
- 把只在约 66 秒演示视频里出现的细节写成规则。
- 把介绍帖的原则、站点的参数和 Prompt 的默认混成一套新数，或补一条来源里没有的换算。

## 出处

- 介绍帖：https://x.com/Kubai087/status/2127034023092605166 （2026-11-29 13:36:44 UTC，按本仓库约定记为 America/Los_Angeles 的 2026-11-29）
- Prompt 回复：https://x.com/Kubai087/status/2127034293885321653 （2026-11-29 13:37:48 UTC）
- 作者站点同一条（中文页，含完整 Prompt）：https://vibedesign.tips/zh/026-overlay-avoidance/
- 英文页同一条：https://vibedesign.tips/026-overlay-avoidance/ （标题 How overlay components handle limited space）
- 浮层类型怎么选，见系列 009；本分支基于 main，该条尚未合入
- 作者：[@Kubai087](https://x.com/Kubai087)（枯白）
- 没有英文原帖。介绍帖附约 66 秒演示视频。只在视频里的细节没有写成新规则。
- 本文是改写整理，不是原帖，也不是原版 Prompt。示例里的 `overlayRoom` / `placeMenu` / `chooseTooltipPlacement` / `followPointerSide` 写法，以及把站点默认值收成 `OVERLAY_ROOM` 常量，是本仓库整理 / 示例实现。
