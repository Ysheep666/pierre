# Svelte 审查差异变更块操作设计

## 背景

`apps/svelte-review-demo` 当前已经能通过 `@pierre/diffs/svelte/review`
展示未提交、已暂存、分支和提交范围的审查差异区域，也支持 split /
unified 两种展示模式。新的目标是在未提交代码的差异里展示变更块操作按钮，支持模拟状态（mock
state）下的“撤销修改”、“暂存”和“取消暂存”。

本次“模拟”只指业务操作不接真实 Git、文件系统、IPC 或后端持久化。按钮位置、悬停展示、滚动时范围吸顶这些渲染行为仍要按真实产品标准实现，不能只用临时 DOM 选择器猜测范围。

## 目标

- 在 `apps/svelte-review-demo` 中为未提交差异展示变更块操作按钮。
- 按钮位于变更块右上角，只在鼠标悬停到对应变更块时出现。
- 大变更块滚动时，按钮在当前变更块范围内吸顶：滚到块底部仍可见，但不会越过块边界。
- split 模式下，左侧删除区域和右侧新增区域各自算一个变更块。
- unified 模式下，同一个连续删除和新增区域算一个变更块。
- 点击按钮后更新演示应用的模拟状态，让暂存、取消暂存、撤销修改都有可观察反馈。

## 非目标

- 不执行真实 `git add`、`git restore`、`git reset` 或 patch apply。
- 不新增 LoomDesk、Electron、IPC 或后端接口约定。
- 不实现提交信息、提交按钮、分支切换、文件监听或真实已暂存 / 未暂存刷新。
- 不支持二进制、符号链接、读取失败文件的变更块操作。
- 不在本次设计里实现行级手动选择、跨块批量操作或 patch 手工编辑。

## 自问结论

- 是否只做演示应用？是。真实操作走模拟状态，但渲染层仍需要明确的变更块边界。
- 是否应该把按钮放在 hunk 分隔行？不应该。用户要的是代码变更块右上角，长块滚动时也要能操作。
- 是否能用现有 gutter
  utility？不够。它是行级入口，不能表达“右上角”和“范围吸顶”。
- 是否能只在演示应用里扫 shadow
  DOM？不推荐。虚拟滚动从大块中间开始渲染时，DOM 里可能没有块起点，容易算错。
- 是否要新增真实 Git 接口？不需要。演示应用的状态可以由模拟数据重新生成 diff 输入来模拟刷新。
- 撤销修改是否需要安全反馈？需要。业界对丢弃类操作通常提供确认、回收站或可恢复路径。演示应用使用可撤回提示，不做阻塞确认。

## 业界最佳实践

VS Code、GitHub Desktop、JetBrains
IDE 和 Git 自身都把本地改动管理拆成“查看差异、选择范围、暂存、取消暂存、丢弃”几个稳定步骤：

- Git 的 `git add --patch`
  支持按 hunk 逐段选择要进入暂存区的内容，说明“变更块”是局部暂存的自然粒度。
- VS Code 的 Source Control 文档说明，diff
  editor 的 gutter 可以对代码块或选中行执行 Stage/Revert；文件列表也按 `Changes`
  和 `Staged Changes` 区分状态。
- GitHub Desktop 支持局部提交（partial
  commit），也允许丢弃文件、选中行或一组新增行；它把丢弃内容放入系统 Trash，提供恢复机会。
- JetBrains 对本地回滚会让用户检查待回滚文件，说明破坏性操作需要额外安全反馈。

因此，本次演示应用应遵循这些产品约定：

- 操作入口靠近变更本身，而不是只放在文件头。
- 操作粒度按当前可见的变更块或选中范围表达；本次只做变更块。
- 暂存与取消暂存是可逆状态切换，不应丢失修改。
- 撤销修改是破坏性动作，即便是模拟操作，也应提供可撤回反馈。

参考资料：

- VS Code：<https://code.visualstudio.com/docs/sourcecontrol/staging-commits>
- GitHub
  Desktop：<https://docs.github.com/en/desktop/making-changes-in-a-branch/committing-and-reviewing-changes-to-your-project-in-github-desktop>
- Git `add --patch`：<https://git-scm.com/docs/git-add>
- JetBrains：<https://www.jetbrains.com.cn/en-us/help/idea/undo-changes.html>

## 方案比较

### 推荐：渲染器产出变更块操作区域

在 `DiffHunksRenderer` 遍历 `hunk.hunkContent` 时识别 `ChangeContent`
边界，为当前窗口内可见的变更块片段产出一个操作区域。操作区域作为 shadow
DOM 里的 CSS grid 子节点，跨越对应的行范围，内部按钮使用 `position: sticky`
在区域内吸顶。`ReviewDiff`
再通过可选渲染回调提供按钮内容，演示应用传入模拟操作按钮。

优点：

- 能处理虚拟滚动从变更块中间开始渲染的场景。
- split 和 unified 的块定义来自同一份 diff 结构，不依赖 DOM 猜测。
- 按钮能天然受 grid 行范围约束，不会吸到其他变更块里。
- 后续真实应用如果要复用，只需要接自己的按钮和事件，不需要重写 diff 渲染。

代价：

- 需要改 `packages/diffs` 的渲染路径和少量类型。
- 需要为窗口化渲染、split/unified、长块 sticky 增加测试。

### 备选：`ReviewDiff` 中用实例位置计算覆盖层

`ReviewDiff` 通过 `CodeView.getRenderedItems()` 获取当前可见实例，再用
`VirtualizedFileDiff.getLinePosition()` 计算变更块位置，把覆盖层放到
`diffs-container` 附近。

优点：

- 不需要大幅改 `DiffHunksRenderer`。
- 能利用已有实例位置计算能力。

缺点：

- 仍要处理 shadow
  DOM、虚拟窗口、横向滚动和列宽同步，覆盖层容易和真实代码列错位。
- 范围吸顶需要额外监听滚动和重新布局，复杂度会从渲染器转移到高阶组件。

### 不推荐：演示应用扫 DOM 后插入按钮

在 `onPostRender` 里查找 `[data-line-type='change-addition']` 和
`[data-line-type='change-deletion']`，再通过相邻节点合并出块。

优点：

- 初始代码最少。

缺点：

- 虚拟滚动窗口可能只渲染大块中间，DOM 扫描无法知道真实块边界。
- split/unified 行号和缓冲行、annotation、hunk separator 混在一起后规则脆弱。
- 后续 diff 渲染结构变化会直接破坏演示应用。

## 推荐设计

### 变更块定义

源数据以 `FileDiffMetadata.hunks[].hunkContent` 中的 `ChangeContent` 为准。每个
`ChangeContent` 表示连续的删除和新增集合。

split 模式：

- 删除列存在删除行时，生成一个 `deletions` 操作区域。
- 新增列存在新增行时，生成一个 `additions` 操作区域。
- 同一个 `ChangeContent` 同时包含删除和新增时，左右两侧仍然是两个独立区域。

unified 模式：

- 同一个 `ChangeContent` 生成一个 `unified` 操作区域。
- 区域覆盖该变更块渲染出来的删除行和新增行。

区域标识使用结构化信息生成：

```ts
type ReviewDiffChangeBlockSide = 'deletions' | 'additions' | 'unified';

interface ReviewDiffChangeBlockTarget {
  fileId: string;
  hunkIndex: number;
  contentIndex: number;
  side: ReviewDiffChangeBlockSide;
}
```

`contentIndex` 是 `hunk.hunkContent`
内的索引。patch 或文件内容改变时，演示应用按新的 diff 重新计算区域，旧区域状态不再强行套用。

### `ReviewDiff` 扩展入口

`ReviewDiff`
增加可选的变更块按钮渲染入口。它不是 Git 操作接口，只负责让调用方为当前变更块提供按钮内容：

```ts
export type ReviewDiffChangeBlockSide = 'deletions' | 'additions' | 'unified';

export interface ReviewDiffChangeBlockTarget {
  fileId: string;
  hunkIndex: number;
  contentIndex: number;
  side: ReviewDiffChangeBlockSide;
}

export interface ReviewDiffChangeBlockRenderContext {
  file: ReviewDiffFile;
  target: ReviewDiffChangeBlockTarget;
  diffStyle: 'split' | 'unified';
}

export interface ReviewDiffProps {
  renderChangeBlockActions?: (
    target: ReviewDiffChangeBlockTarget,
    context: ReviewDiffChangeBlockRenderContext
  ) => HTMLElement | undefined;
}
```

未传 `renderChangeBlockActions` 时，现有 `ReviewDiff` 行为不变。传入后，
`ReviewDiff` 接管变更块按钮区域的渲染和悬停活动状态，并继续转发调用方在
`codeViewOptions` 中提供的其他行交互回调。

### 操作区域渲染

渲染器为每个当前窗口内可见的变更块片段生成 shadow DOM 节点：

- `data-review-change-action-region`
- `data-review-change-block-id`
- `data-review-change-block-side`
- `grid-row: <visibleStart> / span <visibleRows>`

区域内有一个 `slot`，由 `ReviewDiff` 或演示应用填入按钮。按钮容器样式：

- `position: sticky`
- `top: var(--pierre-review-change-action-top, 0px)`
- `display: flex`
- `justify-content: flex-end`
- `pointer-events: none` 放在区域层，按钮自身恢复 `pointer-events: auto`

按钮的显示不只依赖 CSS `:hover`。`ReviewDiff`
使用现有行悬停事件或区域 mouseenter / mouseleave 维护当前活动
`changeBlockId`，只有活动区域显示按钮。这样按钮不会因为覆盖层抢走 pointer 事件而闪烁。

### 按钮内容

演示应用使用紧凑的图标按钮加悬浮提示：

- 未暂存区域：`暂存`、`撤销修改`
- 已暂存区域：`取消暂存`
- 已撤销区域：不再显示变更块按钮

按钮放在变更块右上角，视觉上使用小型按钮组，不占用代码行高度。按钮只在鼠标悬停到当前变更块时淡入，键盘可聚焦时也可见。

### 模拟状态

演示应用使用本地状态模拟变更块生命周期：

```ts
type DemoChangeBlockState = 'unstaged' | 'staged' | 'discarded';
type DemoChangeBlockStateMap = Map<string, DemoChangeBlockState>;
```

点击行为：

- `暂存`：把对应块状态改为 `staged`，按钮切换为 `取消暂存`。
- `取消暂存`：把对应块状态改为 `unstaged`，按钮切换回 `暂存` 和 `撤销修改`。
- `撤销修改`：把对应块状态改为
  `discarded`，演示应用重新生成 diff 输入，让该块从当前 diff 中消失；同时显示“已撤销，可恢复”的提示。
- `恢复`：把最近撤销的块恢复为 `unstaged`。

为避免演示应用假装实现完整 Git 局部暂存，模拟状态以当前 `diffStyle`
下的块定义为准。切换 split /
unified 时，演示应用重新计算块并清空当前模拟块状态；真实应用未来应通过 Git 刷新后的已暂存 / 未暂存 diff 来恢复真实状态。

### 演示数据刷新

`apps/svelte-review-demo/src/reviewFiles.ts`
从静态文本生成改为“基础内容 + 变更定义 + 模拟状态”生成：

- 基础内容描述未修改文本。
- 变更定义描述每个可操作变更块的删除和新增内容。
- `discarded` 块生成时回到基础内容。
- `staged` 和 `unstaged` 块都保留在未提交视图里，但按钮和状态徽标不同。

大文件样例需要包含至少一个高度超过可视区域的连续新增块，用来验证范围吸顶。

### 错误处理

- `state` 文件不生成操作区域。
- `branch`、`committed` 分组默认不生成操作按钮。
- `virtual` 文件可以生成操作区域，但 hydration 后 patch 改变时清空旧块状态。
- 找不到对应块状态时默认视为 `unstaged`。
- 渲染回调返回空内容时不显示按钮，但保留区域结构。
- 操作点击后如果目标块已经不存在，忽略该点击。

## 测试计划

### 渲染器单元测试

新增或扩展 `packages/diffs/test/DiffHunksRenderer.changeBlocks.test.ts`：

- split 模式中删除列和新增列各生成一个区域。
- unified 模式中删除和新增合并为一个区域。
- 只有新增或只有删除的块只生成对应区域。
- 窗口化渲染从大变更块中间开始时，仍生成当前可见片段的操作区域。
- 操作区域 `grid-row` 不越过当前变更块。

### Svelte 组件测试

扩展 `packages/diffs/test/ReviewDiff.svelte.test.ts`：

- 传入模拟渲染回调后，未提交文本 diff 能渲染操作按钮 slot。
- `state` 文件和非未提交分组不渲染操作按钮。
- 悬停对应行后只显示当前块按钮。
- 按钮点击能把 `ReviewDiffChangeBlockTarget` 传回演示应用回调。

### 演示应用测试

新增 `apps/svelte-review-demo/test/reviewChangeActions.test.ts`：

- `暂存` 后块状态变为 `staged`。
- `取消暂存` 后块状态回到 `unstaged`。
- `撤销修改` 后重新生成的 diff 不再包含该块。
- `恢复` 后该块重新出现。
- 切换 split / unified 会清空模拟块状态。

### 浏览器验证

实现完成后用本地演示应用做浏览器验证：

- split 模式分别悬停左侧删除块和右侧新增块，按钮只在对应侧出现。
- unified 模式悬停连续删除+新增块，只出现一组按钮。
- 在大变更块中滚到底部，按钮仍停在可见区域顶部。
- 滚出变更块后按钮消失。

## 实施顺序

1. 在 diff 渲染器中增加变更块区域计算和 shadow DOM slot 渲染。
2. 在 `ReviewDiff` 中增加可选的变更块按钮渲染入口，并处理悬停活动状态。
3. 在演示应用中增加模拟状态、按钮 UI、提示和恢复逻辑。
4. 更新测试，最后用浏览器验证 split、unified 和长块吸顶行为。
