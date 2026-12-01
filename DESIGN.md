# Code Map 设计文档

面向已发布版本 **OpenIDEA 0.1.47（插件 API 1.10.0）**，插件 id `openidea.code-map`（发布前需换成发布者前缀）。

## 1. 约束

- **不修改 IDE 任何代码**：`crates/`、`src/`、`src-tauri/`、`wit/`、`sdk/`、`docs/` 只作参考，全部新代码在本目录内。
- **只使用 v0.1.47 已存在的能力**，每个契约都读标签核实。`editorPanels` 自 API 9 起可用，字段仅 `{id, web, width, when?}`，width 40–400，需 `editor.read`。
- 本插件**没有 wasm 组件**，只受声明字段与桥接契约约束，因此不存在 SDK 版本问题。

## 2. 功能

参照 CodeGlance Pro 的代码缩略图：每个文本编辑器组右缘一条 120px 面板，整文件按 **3px/行、1px/字符** 绘制，用编辑器**真实语法着色**；半透明色块标示当前可见区域，可拖拽、点击跳转、滚轮滚动编辑器。

## 3. 架构：纯 web，无 wasm

```
plugin.toml          # 一条 [[contributes.editorPanels]]：id / web / width=120；capabilities: editor.read
web-src/             # TS + Vite + vitest 的独立项目（自带 pnpm-lock.yaml）
  src/map.ts         # 纯数学：layout / frameTopToLine / visibleSlice / chunks / isGrey
  src/render.ts      # paint(ctx, input)：只依赖结构化 ctx 接口，返回缺失着色的行区间
  src/main.ts        # start(deps)：状态、reload 与懒加载、事件、pointer/wheel；deps 全部可注入
  src/bridge.ts      # 桥接类型 + themeVar()
  src/testing.ts     # 记录型 fake ctx
web/                 # 构建产物（gitignore）
```

移植源是仓库自带的可运行原型 `crates/ide-plugin/tests/fixtures/editor-panel/web/index.html`，算法逐行保留，只做工程化拆分（纯函数 + 可注入 deps + 类型）。

## 4. 桥接契约（v0.1.47）

面板页面通过宿主注入的 `window.openidea.editor` 工作：`get()`、`document.get()/onChange`、`viewport()/onViewport`、`scrollTo(line)`、`scrollBy(px)`、`highlights(from,to)`（每次 ≤2000 行，取自编辑器 Lezer 高亮树，UTF-16 列）、`onHighlights`、`onTarget`、`theme.vars` / `onThemeChange`。宿主按帧合并事件推送；版本只在切换文件或文档变更时 bump，滚动不变。

## 5. 关键设计

- **懒加载着色**：只取可见切片的行色，缺哪几行取哪几行；`loading` 集合按 `from:to` 去重，避免同一区间并发请求。
- **过期写回守卫**：加载开始时记下 `view.version`，回写后仅当版本仍一致才重绘。原型只在 reload 时更新版本，这里补了一处加固 —— `document.onChange` 里同步 `view.version = doc.version`，守卫才真正生效（有专门测试）。
- **地图滑动**：文件高于面板时按滚动进度平移地图，视口色块始终留在面板内；`range` 是色块顶端的可行程，点击/拖拽坐标反算成行号。
- **灰色抑制**：通道极差 <24 的颜色（正文、注释）不覆盖淡灰词块，只有真正的语法色上色。
- **视觉约定**：背景取 `--openidea-bg`（与编辑区 `--bg-editor` 同一个 token，不声明则沙箱 iframe 露白底）；右缘自画 1px `--openidea-border` 分割线（宿主只在编辑区那侧画）；可见区域是 accent 色 10% 透明填充、拖拽时 20%，不描边。

## 6. 已知限制

- **宽度不可拖**：`editorPanels` 的 `width` 是声明期常量，宿主布局后没有 resizer，桥接也没有 resize op，沙箱 iframe 更碰不到父容器 —— 1.10 上插件侧无法实现真拖宽。"声明 400 再只画一部分"的假拖会永久占用编辑区宽度，已否决。
- **无设置界面**：宽度与行高是常量；面板 iframe 是 opaque origin，连 `localStorage` 都没有，做设置必须加 wasm 侧 + `storage`，暂不做。
- 无光标/选区标记、无悬停原文预览（桥接不提供）。
- Tab 按 1 UTF-16 = 1px 画，与编辑器 tab stop 不对齐；非 BMP 字符 2px。

## 7. 测试与发布

28 个 vitest（node 环境、无 DOM，靠 fake 桥接与记录型 ctx）：布局数学与夹取、坐标↔行号往返、灰色判定、分块、绘制内容与 alpha、缺失区间返回、懒加载去重、过期写回、各事件、拖拽/点击/滚轮、按帧合并重绘。

发布前：`plugins/build.sh plugins/community/code-map`（内部 `pnpm install --frozen-lockfile` + `tsc --noEmit` + `vite build`）→ `openidea-plugin check` → 打包（zip 供 Install from Disk；发布用签名 `.oiplugin`）。
