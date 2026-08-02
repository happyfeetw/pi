# 备用屏幕布局系统计划

## 目的

为 `TuiAltScreen` 实现受约束的布局系统，使 coding-agent 的对话记录可以滚动，同时让排队消息、状态、挂件、编辑器和页脚区域固定在底部。

本文是实现交接文档，记录了设计讨论中形成的决定。除非实现过程发现必须重新审视某项决定，否则应把这些内容视为预期范围。

## 核心决定

1. 受约束布局系统只用于备用屏幕。
2. `TuiMainScreen` 保留现有的终端回滚历史渲染模型。
3. 交互模式使用两套不同的组合方式，但共享相同的组件实例和行为。
4. 初始公开的布局原语包括：
   - `VStack`
   - `HStack`
   - `ScrollView`
   - 现有 overlay（覆盖层）
5. 每一帧对应的布局树是内部实现。API 使用者只构造组件树，不直接操作布局框、矩形、命中测试节点或滚动祖先关系。
6. 每次请求渲染时重建内部布局树，但不重建组件状态。
7. 依赖现有叶组件的渲染缓存，尤其是 `Markdown`、`Text`、`Image` 和 `Box`。初期不再引入第二套框架级渲染缓存。
8. `Editor` 当前不缓存渲染行，但它体积小且持续活动，预计不会成为主要开销。
9. `interactive-mode.ts` 的改动应保持声明式且尽量小。布局、裁剪、滚动、命中测试和事件路由都应放在 `packages/tui` 中。
10. 鼠标滚轮属于增强能力；可配置的键盘滚动必须始终可用。

## 主屏幕与备用屏幕为何采用不同布局

主屏幕模式由终端负责滚动，应用无法可靠提供：

- 固定行；
- 可独立滚动的嵌套区域；
- 占满高度的并排面板；
- 对已经移入终端回滚历史的内容进行可靠的鼠标命中测试；
- 在不重放或清空回滚历史的情况下任意重绘屏幕外区域。

因此，不应假装 `TuiMainScreen` 也具备相同的受约束视口语义。

主屏幕交互模式仍然是纵向渲染的文档：

```text
header
loaded resources
chat
pending messages
status
widgets above
editor / replacement UI
widgets below
footer
```

备用屏幕交互模式改为：

```text
┌─────────────────────────────────────────────┐
│ scrollable transcript                       │
│                                             │
│ header                                      │
│ loaded resources                            │
│ chat/messages/tool output                   │
│                                             │
├─────────────────────────────────────────────┤
│ pending messages                            │
│ working/retry/compaction status             │
│ widgets above editor                        │
│ editor or temporary replacement UI          │
│ widgets below editor                        │
│ footer                                      │
└─────────────────────────────────────────────┘
```

排队消息和状态属于固定区域。如果用户阅读较早输出时看不到活动队列或工作状态，会让人感到意外。

## 目标

### 首次实现必须具备

- `TuiAltScreen` 中受约束的根布局。
- 纵向和横向堆叠布局。
- 支持末尾跟随的纵向滚动。
- 固定的 coding-agent 停靠区。
- 保留现有的鼠标滚轮和键盘对话记录滚动。
- 根据指针所在区域路由滚轮。
- 嵌套滚动视图的滚动链。
- 现有 overlay 渲染继续可用。
- 现有光标定位和 IME（输入法）支持继续可用。
- 现有超链接点击和鼠标文本选择继续可用。
- 对话记录场景下现有 Kitty 图片行为不得退化。
- `TuiMainScreen` 的行为和输出顺序保持不变。
- 离开备用屏幕后仍要打印完整的逻辑最终文档。

### 该设计为未来用途奠定基础

- 宽终端侧栏。
- 对话记录与侧栏独立滚动。
- 固定顶部区域。
- 感知布局的 overlay。
- 滚动条和未读行提示。
- 对话记录虚拟化。

## 首次实现不包含

- 兼容 CSS 的 flexbox。
- Grid 布局。
- 自动换行的 flex 行。
- 任意绝对定位；现有 overlay 已覆盖该需求。
- 百分比尺寸，除非可以自然复用现有尺寸工具。
- 对话记录虚拟化渲染。
- 增量修改布局树。
- 允许自定义组件创建或修改内部布局节点的公开 API。
- 改造所有现有组件以理解高度约束。
- 为主屏幕模式伪造固定区域或嵌套滚动语义。

## 公开 API

### Stack 条目

纵向和横向 stack 共用一种与轴无关的条目类型。

```ts
export interface StackEntryOptions {
	/** Initial size on the stack's main axis. Defaults to "auto". */
	basis?: number | "auto";
	/** Share of positive remaining space. Defaults to 0. */
	grow?: number;
	/** Relative willingness to shrink when content overflows. Defaults to 1. */
	shrink?: number;
	/** Minimum allocated size on the main axis. Defaults to 0. */
	minSize?: number;
	/** Maximum allocated size on the main axis. */
	maxSize?: number;
	/** Conditionally omit this entry for a viewport size. */
	visible?: (viewport: { width: number; height: number }) => boolean;
}

export interface StackEntry extends StackEntryOptions {
	component: Component;
}

export type StackChild = Component | StackEntry;

export interface StackOptions {
	gap?: number;
	align?: "stretch" | "start" | "center" | "end";
}
```

实现中使用显式字段。根配置下的源码必须能在 Node strip-only（仅剥离类型）模式中擦除，因此不要使用 TypeScript 参数属性。

### `VStack`

```ts
export class VStack implements Component {
	constructor(children?: StackChild[], options?: StackOptions);

	addChild(component: Component, options?: StackEntryOptions): void;
	removeChild(component: Component): void;
	clear(): void;
	invalidate(): void;
	render(width: number): string[];
}
```

行为：

- 公开的 `render(width)` 提供不限高度的渲染，便于兼容和调试。
- 受约束行为由 `TuiAltScreen` 通过内部布局引擎调用。
- 子组件从上到下排列。
- `gap` 行只出现在可见子组件之间。
- 交叉轴默认使用 `stretch`。

### `HStack`

```ts
export class HStack implements Component {
	constructor(children?: StackChild[], options?: StackOptions);

	addChild(component: Component, options?: StackEntryOptions): void;
	removeChild(component: Component): void;
	clear(): void;
	invalidate(): void;
	render(width: number): string[];
}
```

行为：

- 子组件从左到右排列。
- 子组件宽度根据 `basis`、`grow`、`shrink`、`minSize` 和 `maxSize` 分配。
- 较短的子组件根据 `align` 补齐。
- 使用现有感知 ANSI 的切片和组合工具合成 ANSI 行。绝不能用普通字符串长度或原始 substring 表示终端列。
- 初始图片支持只需保留现有的纵向对话记录行为。横向限制见图片一节。

### `ScrollView`

```ts
export interface ScrollViewOptions {
	axis?: "vertical";
	/** Follow content growth while positioned at the end. */
	follow?: "none" | "end";
	/** Designate this view as the fallback target for global scroll actions. */
	primary?: boolean;
	/** Bubble unused wheel delta to an outer scroll view. */
	overscroll?: "chain" | "contain";
	/** Reserved for a later visible scrollbar implementation. */
	scrollbar?: "hidden" | "auto" | "always";
}

export class ScrollView implements Component {
	constructor(component: Component, options?: ScrollViewOptions);

	get scrollTop(): number;
	get isFollowingEnd(): boolean;

	scrollBy(lines: number): number;
	scrollToStart(): void;
	scrollToEnd(): void;
	invalidate(): void;
	render(width: number): string[];
}
```

`scrollBy()` 返回未消费的增量，使嵌套滚动可以继续传递：

```ts
const remaining = scrollView.scrollBy(delta);
```

示例：

- 请求 `+3`，实际移动 `+3`：返回 `0`。
- 请求 `+3`，只剩一行：移动一行并返回 `+2`。
- 请求 `-3`，已经在顶部：返回 `-3`。

行为：

- 在受约束布局中，子组件以不限高度测量和渲染，再裁剪到分配的视口。
- 公开的不限高度 `render(width)` 会渲染完整子组件。它用于最终文档输出和调试，不是在主屏幕模式中模拟视口行为。
- `follow: "end"` 的行为与当前 `TuiAltScreen.stickToBottom` 一致：
  - 初始处于跟随模式；
  - 内容增长时保持在末尾；
  - 离开末尾后禁用跟随；
  - 回到末尾或显式滚动到末尾时重新启用跟随。
- 滚动必须请求重新渲染。
- 视口高度变化时保留 `scrollTop`，除非当前正在跟随末尾。

### 视口能力

不要把受约束布局方法添加到每个 `TUI` 实现中，造成主屏幕模式也支持它们的假象。

增加显式能力：

```ts
export interface ViewportTUI extends TUI {
	setLayoutRoot(component: Component | undefined): void;
}

export function isViewportTUI(tui: TUI): tui is ViewportTUI;
```

`TuiAltScreen` 实现 `ViewportTUI`，`TuiMainScreen` 不实现。

类型守卫应检查稳定能力，不能依赖应用层 `instanceof`。具体实现可以使用 symbol 或方法存在性检查。

没有设置显式布局根时，`TuiAltScreen` 必须继续兼容现有 `addChild()` 使用者：把现有子组件视为隐式纵向文档，并包在隐式的主要 `ScrollView` 中。

## 内部布局 API

这些类型不要从 `packages/tui/src/index.ts` 导出。

建议模块：`packages/tui/src/layout.ts`。

```ts
interface LayoutConstraints {
	width: number;
	/** Undefined means unbounded height. */
	height: number | undefined;
}

interface LayoutRect {
	x: number;
	y: number;
	width: number;
	height: number;
}

interface LayoutBox {
	component: Component;
	rect: LayoutRect;
	clip: LayoutRect;
	children: LayoutBox[];
	parent?: LayoutBox;
	/** Leaf-rendered lines. Keep the returned array by reference. */
	lines?: readonly string[];
	/** Present when this box represents a ScrollView viewport. */
	scrollView?: ScrollView;
	/** Z/layer ordering for hit testing when needed. */
	layer: number;
}

interface LayoutFrame {
	root: LayoutBox;
	width: number;
	height: number;
	lines: string[];
	primaryScrollView?: ScrollView;
}
```

具体结构可以在实现中调整，但必须支持：

- 绘制可见终端行；
- 裁剪嵌套子组件；
- 根据终端坐标做命中测试；
- 转换为组件局部坐标；
- 沿祖先向上遍历；
- 识别滚动祖先；
- 定位光标标记；
- 保留足够的映射信息供选择和超链接使用。

### 组件树与布局树

公开组件树长期存在并携带状态：

```text
VStack
├─ ScrollView
│  └─ chat container
└─ dock VStack
   ├─ editor container
   └─ footer container
```

内部布局树只是当前帧的临时快照：

```text
box root       rect 0,0,120,40
├─ scroll box  rect 0,0,120,31 clip 0,0,120,31
│  └─ content  rect 0,-85,120,116
└─ dock box    rect 0,31,120,9
```

每次请求帧时都重建布局树。成功绘制后再原子替换已提交帧，使输入始终根据最后实际显示的几何信息路由。

除有意限制或更新 `ScrollView` 跟随状态外，不能为了生成布局几何而修改组件状态。

## 渲染与缓存策略

### 重建几何，复用叶组件渲染行

新帧执行：

```ts
const nextLayout = layout(root, terminalBounds);
const nextScreen = paint(nextLayout);
writeScreenDiff(previousScreen, nextScreen);
currentLayout = nextLayout;
```

叶组件执行：

```ts
const lines = component.render(width);
```

在布局框中按引用保留 `lines`。大多数昂贵的叶组件已经按内容和宽度缓存：

- `Markdown` 缓存文本、宽度和渲染行；
- `Text` 缓存文本、宽度和渲染行；
- `Image` 缓存宽度和渲染行；
- `Box` 根据宽度、背景和子组件输出缓存；
- 若干 coding-agent 动画和工具组件也有自己的缓存。

`Editor`、`Input`、选择器、页脚和部分小型叶组件会重新计算，初期可以接受。

在性能分析证明有必要前，不要在布局引擎中增加单独的 `WeakMap<Component, RenderCache>`。第二套缓存可能因现有组件自己负责失效而变得陈旧。

### 尽量避免不必要的扁平化

第一个正确实现可以调用现有 `Container.render(width)`，即使它会扁平化子数组。Markdown 解析和高亮仍会命中缓存，因此初始实现可以接受。

如果容易且安全，可以把类型恰好为基础 `Container` 的实例优化为结构化纵向 stack，使布局保留子组件行数组与高度，而不必扁平化整段对话记录。不要绕过 `Container` 子类重写的渲染，例如消息或工具组件；除非子类显式选择加入内部结构布局，否则把它们视为叶组件。

不要把这项优化设为正确性的前置条件。

### 没有渲染就没有布局

只有 `requestRender()` 安排渲染后才重建布局帧，不设置独立布局循环。

## Stack 布局算法

实现应使用一套按轴参数化的共享 stack 分配器。

### 可见性

1. 根据终端视口尺寸计算 `visible`。
2. 计算间隙和尺寸分配前先移除不可见条目。

### 固有尺寸

- `basis: "auto"` 使用子组件在主轴上的固有尺寸。
- 数字 `basis` 使用指定单元格数。
- 用 `minSize`/`maxSize` 限制 basis。
- 对自动换行的叶组件，必须先分配宽度，才能知道固有高度。
- 因此 `HStack` 先分配宽度，再测量子组件高度。
- `VStack` 先按已分配宽度渲染和测量自动高度子组件，再分配剩余高度。

### 正向剩余空间

按 `grow` 比例，把正向剩余空间分给 `grow > 0` 的条目，并遵守 `maxSize`。

使用确定性的整数舍入。剩余单元格按子组件顺序分配，避免布局逐帧抖动。

### 溢出

总 basis 超过可用尺寸时：

1. 找出可收缩条目，即 `shrink > 0` 且当前尺寸高于 `minSize`。
2. 按 `shrink` 与当前 basis 的乘积，或另一种已记录的确定性策略，分配所需收缩量。
3. 某条目先达到 `minSize` 时继续重复分配。
4. 约束仍无法满足时，在父边界裁剪。

叶组件被纵向裁剪时，不能只因裁剪而让聚焦光标消失。若其行中包含 `CURSOR_MARKER`，应尽量选择包含该标记的可见行窗口。

### 初始交互布局尺寸

对话记录应可伸缩，停靠区优先使用固有高度：

```ts
new VStack([
	{
		component: transcriptScrollView,
		basis: 0,
		grow: 1,
		shrink: 1,
		minSize: 1,
	},
	{
		component: dock,
		basis: "auto",
		grow: 0,
		shrink: 1,
		minSize: 1,
	},
]);
```

实现必须为很小的终端和过大的自定义挂件定义合理行为，优先级建议为：

1. 终端高度允许时至少保留一行对话记录。
2. 保留聚焦编辑器或选择器的光标。
3. 尽可能至少保留一行页脚。
4. 在隐藏聚焦编辑器前，先裁剪或截断挂件、排队消息和状态内容。

这可能需要设置 coding-agent 专用 stack 条目的 `minSize`/`shrink`，不应把领域优先级规则塞进通用 TUI 布局。

## 绘制

### 帧表面

布局引擎可以继续使用每个终端行一个 ANSI 字符串的方式，不必引入完整单元格对象模型。

绘制必须：

- 在受约束备用屏幕模式中恰好创建 `terminal.rows` 个基础行；
- 遵守每个布局框的矩形和累积 clip；
- 使用感知 ANSI 的列切片；
- 在独立绘制区域之间重置样式；
- 在提取光标前保留 `CURSOR_MARKER`；
- 组合横向子组件时不泄漏样式；
- 生成不宽于终端的行。

复用：

- `sliceByColumn()`
- `compositeTuiLine()`
- `visibleWidth()`
- 现有行重置规范化逻辑

### 纵向 stack

在每个子组件分配到的 `y` 位置绘制。跳过不与累积 clip 相交的子组件和行范围。

### 横向 stack

在每个子组件分配到的 `x` 位置绘制。组合相邻子组件前，先把较短的行补到已分配宽度。应用重置边界，避免一个子组件的样式或 OSC 8 超链接泄漏到另一个子组件。

### 滚动视图

- 子内容按完整自然高度布局。
- 子组件绘制原点平移 `-scrollTop`。
- 把滚动视图矩形累积到 clip 中。
- 只绘制与视口相交的子组件行。
- 在布局树中记录滚动框，供命中测试和祖先遍历使用。

## 输入与事件路由

### 规范化鼠标事件

终端鼠标解析继续放在 `TuiAltScreen`，但路由前先把解析后的序列转换为规范事件：

```ts
interface TuiMouseEvent {
	type: "press" | "release" | "move" | "wheel";
	x: number;
	y: number;
	button: number;
	deltaX: number;
	deltaY: number;
}
```

该类型是否公开可以再定，初始滚轮路由器可以保持内部实现。

### 命中测试

对已提交的布局帧做命中测试，不能针对正在构建的帧。

1. 排除位于自身 clip 之外的布局框。
2. 优先遍历更高层或更靠前的子组件。
3. 返回包含终端坐标的最深可见布局框。
4. 保留祖先链供事件冒泡。

### 滚轮路由

滚轮事件处理：

1. 对指针位置做命中测试。
2. 从最深布局框向根节点遍历。
3. 把增量依次交给遇到的 `ScrollView`。
4. 若 `overscroll` 为 `"chain"`，把未消费增量传给下一个滚动祖先。
5. 若 `overscroll` 为 `"contain"`，即使仍有剩余增量也停止。
6. 没有命中祖先消费增量时，交给该帧的主要滚动视图。
7. 消费已识别的鼠标序列，不能让原始鼠标字节进入编辑器。

预期行为：

- 指针在对话记录上：滚动对话记录。
- 指针在未来的侧栏上：滚动侧栏。
- 指针在嵌套滚动视图上：先滚动内层，到达边界后继续传递。
- 指针在不可滚动的停靠区或页脚上：滚动主要对话记录。
- 滚轮交互不能从编辑器夺走键盘焦点。

### 触控板

对只支持纵向的滚动视图，保留忽略横向滚轮事件的现有行为。如果事件同时包含两个轴，只消费支持的纵向部分，并记录该策略。

### 鼠标禁用时的后备方案

不要依赖鼠标支持检测。终端没有足够可靠的通用能力信号。

现有可配置动作始终提供键盘导航：

- `tui.altScreen.pageUp`
- `tui.altScreen.pageDown`
- `tui.altScreen.top`
- `tui.altScreen.bottom`

这些动作依次路由到：

1. 未来多面板导航显式设置的活动滚动区域；
2. 否则路由到主要滚动视图。

首个 coding-agent 布局只有一个滚动视图，因此键盘目标始终是对话记录。

未来布局若引入多个可由键盘选择的滚动区域，应向 `TUI_KEYBINDINGS` 添加可配置动作，绝不能硬编码按键检查。

## 焦点与光标行为

- 现有 `TUI.setFocus(component)` 继续作为公开键盘焦点 API。
- 键盘焦点与滚轮目标相互独立。滚动侧栏不能自动把焦点从编辑器移走。
- 绘制期间，在最终合成帧中查找 `CURSOR_MARKER`。
- 光标行列必须包含 stack 偏移、滚动平移、overlay 偏移和横向面板偏移。
- 只根据现有 `showHardwareCursor` 行为显示硬件光标。
- overlay 恢复焦点时使用的布局包含检查必须理解布局根和嵌套布局组件。

## 选择与超链接

当前备用屏幕渲染器把选择行直接映射到一个全局逻辑文档。存在固定区域和横向区域后，该假设不再成立。

首次实现保留可见屏幕选择语义：

- 选择锚点和焦点从终端屏幕坐标开始。
- 针对当前已提交的可见帧应用高亮。
- 使用感知 ANSI 的切片和 `stripTerminalSequences()` 从选中可见行列复制文本。
- 空白或补齐区域不贡献文本，只保留必要的换行。
- 继续把选择列吸附到 grapheme（字素）边界。

若需要在帧变化后继续保持选择，应在绘制行中保存足够的来源映射，把屏幕行转换为叶组件行引用。不能把固定停靠区行映射到无关的对话记录行。

超链接点击可以继续从已提交屏幕行的点击列读取 OSC 8 元数据，但必须使用最终合成行，而不是未平移的子组件行。

保留现有行为：

- 未拖动的点击可以调用 `openUrl`；
- 拖动不会激活 URL；
- 拖动后松开通过 OSC 52 复制。

## 图片

初始必须支持的图片场景是现有的纵向滚动对话记录。

保留：

- Kitty 图片元数据和预留行；
- Kitty 图片顶部位于滚动视口上方时的裁剪；
- 包含图片的行变化时删除并重绘；
- 备用屏幕模式中 iTerm2 回退到文本。

首次实现不必把图片协议行的横向组合完全通用化。终端图片放置与普通 ANSI 文本行为不同，应记录并防御性处理限制：

- `HStack` 中包含图片的组件可能必须占满整行和宽度；
- 不能悄悄破坏相邻面板输出；
- 为选定的后备策略增加聚焦测试。

现有纵向图片测试不得退化。

## Overlay

保留当前 overlay 栈和定位 API。

初始集成顺序：

1. 把基础受约束布局绘制为终端高度的行。
2. 使用现有 overlay 逻辑把 overlay 合成到这些行上。
3. 从最终结果提取光标。
4. 应用差量渲染。

首次实现不要求现有 overlay 自身成为嵌套的 `ScrollView` 布局根，但基础布局命中测试不能破坏 overlay 焦点或输入所有权。

后续阶段可以为每个 overlay 提供自己的受约束布局树，并把 overlay 布局框作为更高的命中测试层。

## `TuiAltScreen` 重构

建议变更后的状态：

```ts
private layoutRoot?: Component;
private currentLayout?: LayoutFrame;
private implicitScrollView?: ScrollView;
```

把以下职责从 `TuiAltScreen` 全局字段移到相应的 `ScrollView`：

- `scrollTop`
- `contentLineCount`
- `stickToBottom`

兼容 getter 或方法，例如 `viewportTop`、`isFollowingOutput`、`scrollBy()`、`scrollToTop()` 和 `scrollToBottom()`，可以委托给主要或隐式滚动视图。如果兼容会显著增加复杂度，除非测试或公开 API 证明已有依赖，否则不要保留；移除前先检查导出和使用情况。

`doRender()` 在概念上变为：

```ts
const root = this.layoutRoot ?? this.getImplicitLegacyRoot();
const nextLayout = layoutConstrained(root, width, height);
let screen = paint(nextLayout);
screen = this.compositeOverlays(screen, width, height);
screen = this.applySelection(screen);
const cursor = this.extractCursorPosition(screen, height);
// Normalize, crop defensive overflow, diff, write.
this.currentLayout = nextLayout;
```

### 旧版隐式根

调用方只使用 `tui.addChild()` 时：

```text
implicit ScrollView(primary, follow=end)
└─ implicit vertical document of TuiAltScreen.children
```

这样可保持现有独立 `TuiAltScreen` API 和测试兼容。

隐式根必须跟随后续 `addChild()`、`removeChild()` 和 `clear()` 变更。

### 停止时的最终文档

离开备用屏幕模式时，以不限高度渲染显式或隐式根：

- `ScrollView` 输出完整子组件，不裁剪到视口；
- coding-agent 对话记录在前，停靠区只在其后出现一次；
- 不打印补齐终端高度的空行；
- 去除光标标记；
- 保留现有行重置和图片清理。

不能只把最后一帧可见内容作为退出文档。

## 交互模式变更

文件：`packages/coding-agent/src/modes/interactive/interactive-mode.ts`

改动应保持很小。

### 添加稳定分组容器

```ts
private documentContainer: Container;
private footerContainer: Container;
```

现有组件容器保持不变：

- `headerContainer`
- `loadedResourcesContainer`
- `chatContainer`
- `pendingMessagesContainer`
- `statusContainer`
- `widgetContainerAbove`
- `editorContainer`
- `widgetContainerBelow`

只构建一次对话记录组：

```ts
this.documentContainer.addChild(this.headerContainer);
this.documentContainer.addChild(this.loadedResourcesContainer);
this.documentContainer.addChild(this.chatContainer);
```

只构建一次页脚槽：

```ts
this.footerContainer.addChild(this.footer);
```

### 主屏幕组合

严格保留现有顺序：

```ts
this.ui.addChild(this.documentContainer);
this.ui.addChild(this.pendingMessagesContainer);
this.ui.addChild(this.statusContainer);
this.ui.addChild(this.widgetContainerAbove);
this.ui.addChild(this.editorContainer);
this.ui.addChild(this.widgetContainerBelow);
this.ui.addChild(this.footerContainer);
```

`documentContainer` 在视觉上透明，其中三个子组件的渲染位置与当前完全相同。

### 备用屏幕组合

```ts
const transcript = new ScrollView(this.documentContainer, {
	follow: "end",
	primary: true,
	overscroll: "chain",
});

const dock = new VStack([
	{ component: this.pendingMessagesContainer, shrink: 1, minSize: 0 },
	{ component: this.statusContainer, shrink: 1, minSize: 0 },
	{ component: this.widgetContainerAbove, shrink: 1, minSize: 0 },
	{ component: this.editorContainer, shrink: 1, minSize: 3 },
	{ component: this.widgetContainerBelow, shrink: 1, minSize: 0 },
	{ component: this.footerContainer, shrink: 1, minSize: 1 },
]);

const root = new VStack([
	{ component: transcript, basis: 0, grow: 1, shrink: 1, minSize: 1 },
	{ component: dock, basis: "auto", grow: 0, shrink: 1, minSize: 1 },
]);

viewportTui.setLayoutRoot(root);
```

使用 `isViewportTUI(this.ui)` 缩窄类型。既然 `options.alt` 已选择渲染器，无法获得该能力就属于内部编程错误，不能静默回退。

### 替换自定义页脚

重构 `setExtensionFooter()`，使其不再移除或添加根 TUI 子组件：

```ts
this.footerContainer.clear();
this.footerContainer.addChild(this.customFooter ?? this.footer);
this.ui.requestRender();
```

继续释放被替换的自定义页脚。

### 以下功能应无需修改逻辑

- 消息渲染；
- 流式更新；
- 工具更新；
- 挂件 API；
- 编辑器替换；
- 扩展选择器、输入框和编辑器；
- 内置选择器；
- 队列渲染；
- 状态指示器；
- 焦点变更；
- overlay；
- 主题失效。

这些功能修改已有稳定容器，应自动出现在正确布局中。

### 现有备用屏幕专用状态变通逻辑

重新审视：

```ts
if (hadActiveStatusIndicator && !this.options.alt && this.ui.getClearOnShrink()) {
	this.statusContainer.addChild(this.idleStatus);
}
```

主屏幕变通逻辑应继续只用于主屏幕。受约束的备用屏幕布局应自然清理已释放的行。

## 建议文件

可能新增：

- `packages/tui/src/layout.ts`：内部约束、布局框、布局、绘制和命中测试；
- `packages/tui/src/components/v-stack.ts`
- `packages/tui/src/components/h-stack.ts`
- `packages/tui/src/components/scroll-view.ts`

可能修改：

- `packages/tui/src/tui.ts`
- `packages/tui/src/tui-alt-screen.ts`
- `packages/tui/src/index.ts`
- `packages/tui/src/keybindings.ts`，仅在需要新增可配置动作时；
- `packages/coding-agent/src/modes/interactive/interactive-mode.ts`
- `packages/tui/test/tui-alt-screen.test.ts`
- `packages/tui/test/` 下新的聚焦布局测试；
- `packages/coding-agent/test/interactive-tui.test.ts`
- `packages/tui/README.md`
- `packages/coding-agent/docs/usage.md`
- `packages/coding-agent/docs/keybindings.md`，仅在键盘行为变化时；
- `packages/tui/CHANGELOG.md`
- `packages/coding-agent/CHANGELOG.md`

不要修改已发布的 changelog 小节。把新条目加入现有 `## [Unreleased]` 小节。

## 测试计划

### Stack 分配测试

为两个轴添加聚焦单元测试：

- 自动尺寸子组件；
- 数字 basis；
- 正向 grow 分配；
- shrink 分配；
- min/max 限制；
- 确定性的奇数单元格舍入；
- 间隙只出现在可见子组件之间；
- 条件可见性；
- 交叉轴对齐；
- 安全裁剪宽于分配空间的子组件输出；
- ANSI 样式和超链接不在横向子组件之间泄漏；
- 横向裁剪保持 CJK、emoji 和组合字符边界。

### ScrollView 测试

- `follow: "end"` 初始位置；
- 跟随期间内容增长；
- 手动向上滚动后禁用跟随；
- 到达底部后重新启用跟随；
- 显式 `scrollToEnd()` 重新启用跟随；
- 跟随时视口增大或缩小；
- 手动定位时视口增大或缩小；
- `scrollBy()` 返回未消费的正负增量；
- 嵌套滚动链；
- `overscroll: "contain"`；
- 子组件短于视口；
- 空子组件；
- 子组件宽度变化；
- 聚焦内容被裁剪时光标标记仍可见。

### 布局帧测试

- 嵌套 V/H stack 生成的矩形；
- 累积裁剪；
- 命中测试返回最深可见布局框；
- 被裁剪布局框不可命中；
- 局部坐标转换；
- 层级顺序；
- 只绘制滚动视图中的可见行；
- 尺寸或内容变化后每帧使用新几何；
- 接受并不修改缓存的叶组件行数组引用。

### 备用屏幕渲染器测试

扩展 `packages/tui/test/tui-alt-screen.test.ts`：

- 旧版 `addChild()` 路径继续保持当前隐式滚动；
- 显式布局根渲染终端高度的帧；
- 对话记录滚动时固定停靠区不变；
- 对话记录视口高度计入停靠区高度；
- 跟随时停靠区增大或缩小；
- 手动滚动时停靠区增大或缩小；
- Shift+PageUp/Down 指向主要 ScrollView；
- Ctrl+Home/End 指向主要 ScrollView；
- 指针在对话记录上时滚动对话记录；
- 指针在不可滚动停靠区上时回退到主要对话记录；
- 嵌套滚动先消费增量，再冒泡未消费部分；
- 禁用鼠标时仍支持键盘滚动；
- 停靠区内光标行正确；
- 滚动内容中的光标行正确；
- overlay 合成仍以屏幕坐标为准；
- overlay 焦点行为保持正确；
- 纵横偏移后 OSC 8 点击仍正确；
- 可以在对话记录中选择和复制；
- 可以在停靠区中选择和复制，且不会映射到对话记录；
- 终端尺寸变化会重新计算布局；
- 过大的停靠区不会丢失聚焦光标；
- 停止时完整对话记录和停靠区都只打印一次；
- 最终输出不含终端补齐行。

保留并通过全部现有图片测试：

- 视口顶部的 Kitty 裁剪；
- 图片删除和重绘；
- iTerm2 回退；
- 没有陈旧图片放置。

### 主屏幕回归测试

- 现有主屏幕测试不变并通过；
- 交互主屏幕子组件顺序和渲染输出不变；
- 自定义页脚继续位于普通流底部；
- 主屏幕模式不安装布局根或应用滚动。

### Coding-agent 集成测试

在 `packages/coding-agent/test/interactive-tui.test.ts` 或新建聚焦测试中验证：

- 只有备用屏幕模式暴露渲染器能力；
- 主屏幕模式挂载普通流组合；
- 备用屏幕模式挂载对话记录 ScrollView 和停靠区；
- 排队消息、状态、挂件、编辑器和页脚都位于停靠区；
- 替换自定义页脚只更新 `footerContainer`；
- 替换编辑器不会重建根布局；
- 更新挂件不会重建公开组件组合。

优先检查组件组合或使用 `VirtualTerminal`，不得调用真实提供商 API。

## 验证命令

实现改动后：

1. 按仓库规定的 Vitest 调用方式，在相应包根目录运行每个新增或修改的聚焦测试。
2. 从仓库根目录运行 `npm run check`，修复全部错误、警告和信息。
3. 不要运行 `npm test` 或完整 Vitest 套件。
4. 如需更广泛验证，可选用仓库的 `./test.sh` 运行全部非 e2e 测试。
5. 按 `AGENTS.md` 流程在 tmux 中手动验证备用屏幕模式：
   - 长对话记录；
   - 鼠标滚轮或触控板滚动；
   - Shift+PageUp/Down；
   - 手动滚动时继续接收流式输出；
   - 回到底部并恢复跟随；
   - 多行编辑器；
   - 打开自动补全；
   - settings/model/tree 选择器替换编辑器；
   - 编辑器上下方的扩展挂件；
   - 自定义页脚；
   - 终端尺寸变化；
   - 超链接点击；
   - 鼠标选择与复制；
   - 环境支持时验证 Kitty 图片。
6. 手动冒烟验证主屏幕模式，确保终端回滚历史行为不变。

## 建议实现顺序

1. 添加 stack 分配单元测试和共享轴分配器。
2. 实现 `VStack` 的不限高度渲染和内部受约束布局。
3. 实现感知 ANSI 的 `HStack` 组合。
4. 实现独立于终端 ANSI 输出的 `ScrollView` 状态与单元测试。
5. 实现内部布局帧生成和绘制。
6. 添加命中测试和滚动祖先路由。
7. 把显式和隐式布局根接入 `TuiAltScreen`。
8. 把当前全局备用屏幕滚动移到隐式主要 `ScrollView` 兼容路径之后。
9. 逐一保留选择、超链接、光标、overlay 和图片行为，每完成一个子系统就运行现有测试。
10. 添加 coding-agent 分组容器和两条小型组合分支。
11. 重构自定义页脚替换，使其使用 `footerContainer`。
12. 添加集成测试、文档和 changelog 条目。
13. 运行聚焦测试和 `npm run check`。
14. 在两种模式下完成 tmux 和手动冒烟测试。

## 验收标准

实现完成时应满足：

- 主屏幕模式行为不变并保留终端回滚历史。
- 备用屏幕模式具有可滚动对话记录和固定底部停靠区。
- 只有跟随模式活动时，流式输出才跟随对话记录末尾。
- 新输出到达时，手动滚动位置保持稳定。
- 鼠标滚轮路由到正确滚动视图，并在边界继续传递。
- 禁用鼠标时键盘导航仍可用。
- 编辑器或选择器焦点和 IME 光标定位正确。
- 挂件和自定义页脚保持扩展兼容，并固定在备用屏幕中。
- 超链接、选择、overlay 和 Kitty 对话记录图片不退化。
- 离开备用屏幕时完整逻辑文档只打印一次。
- 布局框保持内部实现，并在每次请求帧时重建。
- 昂贵的叶组件渲染继续使用已有组件缓存。
- 全部聚焦测试和 `npm run check` 通过。
