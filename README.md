# PHANTOM MENU · Roblox 版

把 **Persona 5 风格**的 C++ / Dear ImGui 原生界面移植成 **Roblox 注入器脚本 UI**。
原项目：[`0sha0/persona-ui`](https://github.com/0sha0/persona-ui)、
[`lil1552310991-creator/native-overlay-ui-demo`](https://github.com/lil1552310991-creator/native-overlay-ui-demo)

> 纯界面移植：所有数值都是本地模拟的（原型本来就是 "PROTOTYPE · VIRTUAL DATA ONLY"），
> 不读写任何游戏数据。

![菜单](docs/screenshot-menu.png)
![悬浮球](docs/screenshot-fab.png)

## 特性

| 模块 | 说明 |
|---|---|
| 红纸片菜单 | 斜切面板、网点 halftone、放射线、爆炸碎片、三层投影，全部按原版多边形逐点还原 |
| 左侧导航 | 4 张卡片（VISUAL / CONTROL / MONITOR / SETTINGS），当前页红卡 + 白色编号块，切页有「弹一下」的 push 动画 |
| 内容行 | 开关行 / 滑块行 / 色板行 / 下拉行 / 快捷键行 / 大数值行 / 进度条行 / 曲线行，行高与 C++ 一致（66/92/68/64/88/62/170）|
| 灵动岛 | 顶部性能条（收起态）↔ 展开态 MUSIC / ENEMY / PERF 三张卡，右侧 3 个小卡切换 |
| 音乐卡 | 封面（旋转）、曲名/艺人、滚动歌词、进度条、上一首/播放/下一首、LOOP-ONE-MIX、LINE xx OF xx |
| 敌情卡 | 5 个敌人：徽章、等级、职业、4 格冷却、法术、状态（DEAD 红色）|
| 性能卡 | FPS / CPU / GPU / MEM / PING + 40 柱曲线，每 0.5s 抖动 |
| 悬浮球 | 旋转星芒 + OPEN! 标 + MENU 徽标，可拖动，点击展开；展开后隐藏 |
| 弹层 | 下拉（TARGET MODE）、Toast 横幅、重置确认弹窗（WARNING!! RESET EVERYTHING?）|
| 字体 | 执行器支持 `getcustomasset` + `Font.new` 时，自动加载**原版 Anton / Bangers / Phantom CJK** 字体（`fonts/` 目录），字形与桌面版一致；不支持时回退 Roblox 内置字体 |
| 滚动 | 右栏滚动条拖拽 + 内容区拖动 / 滚轮，触屏可滑动 |

## 安装

### 方式 A：单文件（推荐，离线可用）

把 `PhantomMenu.lua` 整段贴进执行器执行，或

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/lil1552310991-creator/persona-ui-roblox/main/PhantomMenu.lua"))()
```

首次运行会把 83 张精灵图写入执行器的 `PhantomMenu/` 目录（约 220KB），之后复用缓存。

### 方式 B：lite 版（脚本只有 ~145KB，图片走本仓库）

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/lil1552310991-creator/persona-ui-roblox/main/PhantomMenu-lite.lua"))()
```

启动时逐张下载 `assets/*.png` 再转成本地贴图，适合想替换素材的人。

### 对执行器的要求

- `writefile` / `isfile` / `makefolder` / `getcustomasset`（Delta、Arceus X、Solara、Wave、Xeno 等常见执行器都有）
- 若还支持 `Font.new(rbxasset)`，会自动启用原版字体（Anton / Bangers / Phantom CJK，随仓库一起分发，OFL 授权）
- 没有这些函数时脚本**不会报错**：会退化成同色块占位（红/黑/白块 + 完整文字），仍然可点可用
- 手机端无需键盘，全部用触摸；PC 端额外支持 `Q`/`E` 切页、`Esc` 关闭

## 交互

| 操作 | 移动端 | PC |
|---|---|---|
| 打开菜单 | 点左上角星芒球 | 点球 / `RightShift` |
| 关闭菜单 | 右上角 X | 右上角 X / `Esc` |
| 切页 | 点左侧卡片 / 上下滑 | 点卡片 / `Q` `E` |
| 滚动 | 列表内上下拖 | 滚轮 / 拖滚动条 |
| 拖动菜单 | 拖标题卡 | 拖标题卡 |
| 拖动悬浮球 | 按住星芒球拖 | 同 |

## 配置

脚本顶部 `CONFIG`：

```lua
local CONFIG = {
	StartOpen = false,   -- 启动即展开
	Sound = true,        -- 开关提示音
	Scale = 1.0,         -- 整体额外缩放
	AssetFolder = "PhantomMenu",
	UseHttp = false,     -- true = 从 AssetBase 下载图片
	AssetBase = "",      -- 例如 https://raw.githubusercontent.com/<user>/<repo>/main/assets/
}
```

设计稿为 1446×900，运行时会**等比缩放并居中**（`min(vw/1446, vh/900)`），
所以 16:9、21:9、竖屏手机都不会变形，多出部分留黑边。

运行时接口（控制台可直接调用）：

```lua
PhantomMenu.open() / close()
PhantomMenu.setPage(1..4)      -- 0 基，0=VISUAL
PhantomMenu.expandIsland(1..3) -- 1=音乐 2=敌情 3=性能
PhantomMenu.collapseIsland()
PhantomMenu.toast("HELLO")
```

## 目录

```
PhantomMenu.lua        单文件版（图片 + 字体内嵌 base64，约 680KB）
PhantomMenu-lite.lua   轻量版（图片/字体走本仓库 raw，约 154KB）
assets/*.png           83 张界面精灵（斜切纸片、网点、开关、滑块、灵动岛…）
fonts/*.ttf            原版字体（Anton / Bangers / Phantom UI CJK，OFL）
docs/                  截图与原始参考图
```

## 重新生成（改素材 / 改布局）

```
python3 tools/export_sprites.py   # Python 版 ImGui 绘制 → 裁切导出 83 张精灵 + manifest.json
python3 tools/build_lua.py        # 拼接 src/*.lua + 内嵌精灵 → dist/*.lua
lua5.4 tools/mock_run.lua dist/PhantomMenu.lua   # Roblox API 模拟层跑一遍（抓运行期错误）
python3 tools/render_tree.py spec/ui_open.jsonl spec/render_open.png  # 把脚本真实布局渲染成 PNG
```

`src/` 下的 Lua 是手写源码，`dist/` 是构建产物。

## 已知差异（相对原版）

1. **字体**：Roblox 不能加载 ttf，Anton/Bangers 用 `Oswald Bold` / `Bangers` 近似，字宽略有差异；
   中文用系统 CJK 回退。字高已按 `FontSize×1.08` 补偿。
2. **斜切文字**：Roblox 不支持文字 shear，改为整块 `Rotation`（-3°~-4°），观感接近。
3. **主题**：原版有红/蓝/黄/绿四套主题，这里只烘焙了**红色**（Persona 5 原色）。
4. **音乐**：没有真实音频，进度、歌词、切歌是模拟的（原版原型也是模拟数据）。
5. **FULL 按钮**：原版是窗口全屏，Roblox 里改为 COMPACT 模式提示。

## 素材与许可

- 界面几何、配色、文案来自上面两个仓库（MIT）。
- 字体在运行时用 Roblox 内置字体替代，不含第三方字体文件。
- `docs/reference-*.png` 是原项目截图，仅作对照。

MIT License © 2025
