# Module-Shop 2.1.2 UI 设计规范与架构思路（iOS 26 液态玻璃 · visionOS 空间玻璃）

> 多平台与公私边界说明：本文由 Module Shop 2.1.2 主线同步，各平台 Maven 坐标见仓库 [README](../README.md)。文中 `ShopTheme`、`V2`、`ListTable`、`Draw`、`Text`、`HomeWidgetKit`、`SkiaTextField` 等均在公开 API JAR 中直接可用；`SkiaDialog` / `LiquidGlass` 章节用于阐述底层光学原理，第三方附属请使用 `ShopTheme.dialogPanel` / `popupPanel` / `clearCard` / `glassCard` / `contentStage` / `stageCard` 等公开方法（已自动适配浅色、深色与实景透视）。

> 适用版本：**Module-Shop 2.1.2+**（公共 MIT API **1.10.0**） · AtomLib `0.4.0+`（1.21.1 / 1.20.1）· `0.10.0-hotfix+`（26.3）  
> 配套文档：[public-api.md](public-api.md) · [home-widgets-guide.md](home-widgets-guide.md)  
> 授权：本规范及文中全部公开 `ShopTheme` / `V2` / `HomeWidgetKit` 接口按 [MIT License](../LICENSE) 开放。

这份文档同时写给**人类开发者 / 设计师**与**AI 编程代理（Coding Agents）**：
- **给人类**：讲清每一项视觉决策背后的“为什么”（光学逻辑、人眼层级、Apple HIG 依据），不只丢冷冰冰的像素值。
- **给 AI**：在开头与各章节提供确定性的常量表、材质决策树、对比度公式与二元通过/失败检查项，保证 AI 读完本文件就能一次写出像素级一致的页面、弹窗、容器与小组件。

---

## 0. 核心设计思路：为什么是「双模式光学玻璃体系」？

Module-Shop 2.1.x 彻底退役了旧版 7 套扁平纯色皮肤，改为一套受 **Apple WWDC25（iOS 26 / macOS 26 Tahoe）** 与 **Apple Vision Pro（visionOS）** 启发的**双模式光学玻璃系统**。两者共享同一套 `8u` 同心几何、四档字重与对比度算法，只按背景性质自动切换光学行为：

| 运行模式 | 触发条件 | 视觉范式 | 背后的设计思路（Why） |
| --- | --- | --- | --- |
| **壁纸模式** | 4 套官方艺术壁纸 / 极简工作台 / 玩家本地壁纸 / 服主随包壁纸 | **iOS 26 Liquid Glass（五层级凸面折射玻璃）** | 背景是受控的平面画布，通过“清透胶囊 → 柔雾卡片 → 平静内容舞台 → 强隔离弹窗”五级景深把导航、数据和浮层拉开。 |
| **实景透视模式** | 切换到第 5 套壁纸「实景透视」（`LiquidGlass.spatialActive()` 为 `true`） | **visionOS Spatial Glass（空间玻璃 + 悬空外挂导航 + 内嵌凹槽）** | 背景是随时剧烈变化的实时 3D Minecraft 世界（亮蓝天空、白雪、岩浆、黑矿洞）。若继续用平面凸面卡会显得杂乱发灰；改成一块悬浮主玻璃板 + 悬空外挂导航 + 向内雕刻的凹槽，才能同时保证“沉浸在 3D 世界里”和“任何地形上文字都极度清晰”。 |

### 四条不可动摇的底层原理

1. **内容优先，装饰让路（Content First）**：玻璃边缘反差、光影与留白本身就是秩序。严禁画不透明大色块盖住壁纸，严禁在卡片顶部/底部加彩色装饰横条或无意义描边。
2. **用物理光影分清 Z 轴，严禁“玻璃叠玻璃”（Strict L0–L3 Separation）**：两层折射玻璃叠在一起会产生双重扭曲、浑浊发灰并拖垮 GPU 帧率。**主舞台/玻璃卡内部的控件一律降级为轻量半透明平面（Nested L1）**，靠 `8%~15%` 柔和面差与 `0.55px` 细边表达层次。
3. **同心几何消除视觉毛刺（Concentric Geometry）**：每向内缩进一层，圆角精确减去内边距（\(R_{\text{inner}} = R_{\text{outer}} - \text{padding}\)）。只要圆角同心，哪怕把边框线降到极淡，人眼仍会觉得整页像 Apple 原生应用一样严丝合缝。
4. **任何亮暗壁纸与 3D 地形下文字稳过 WCAG 2.1 AA（≥ 4.5:1）**：不在死白或死黑上“赌运气”。背景通过 L0 自适应保护幕（Scrim）与实时模糊/压暗滑块可控托底；彩色文字统一经 `ShopTheme.adaptiveAccent(color)` 与 `SkiaDialog.accentOnTint(color)` 自动校准亮度。

### 光学层级全景图（L0 → L3）

```text
+----------------------------------------------------------------------------------+
| L3  模态弹窗 & 容器界面（SkiaDialog / SkiaDialog.bare / ContextMenu / Toast）      |
|     全屏聚焦隔离暗幕 drawL3Scrim -> Tier 5 popup(R=12u) -> 内部 subCard/well(R=6u)  |
+----------------------------------------------------------------------------------+
| L2  悬浮液态玻璃操作层（顶栏 Dock / 左侧栏 / 独立工具条按钮 / 悬浮 BatchBar）       |
|     壁纸模式：Tier 1 pill / Tier 2 clearCard / Tier 3 glassCard / Tier 4 stage     |
|     实景模式：悬空外挂 spatialOrnament（顶栏探出 50% / 侧栏探出 16u）+ 底部操控条    |
+----------------------------------------------------------------------------------+
| L1  高可读内容与嵌套控件层（严禁再叠折射玻璃！）                                   |
|     stageCard(R=6u) / spatialWell(内嵌凹槽) / CardGrid / ListTable                 |
|     buttonNested / segmentedNested / SkiaTextField.nested(true) / SignInCalendar |
+----------------------------------------------------------------------------------+
| L0  受控光学背景层（Shell R=20u 裁切）                                            |
|     静态/自定义壁纸：Cover 裁切 + ¼× GPU 模糊缓存 + 自适应/手动 Scrim + Blur/Dim 滑块 |
|     实景透视模式：隐藏原版 HUD/模糊幕 -> 实时帧捕获 + ¼× 高斯预模糊 -> MODE_LIVE_SHELL|
+----------------------------------------------------------------------------------+
```

---

## 1. AI 编码代理速查协议（Machine-Readable Quick Spec）

> **给 AI 阅读**：当你新建或修改 Module-Shop 页面、二级弹窗、容器界面或第三方附属小组件时，直接按下面 4 条确定性规则生成代码，禁止自由发挥圆角、纯色底板或硬编码皮肤名。

### 1.1 表面选择决策树（Surface Decision Tree）

```text
你要绘制什么元素？
├─ A. 独立在壁纸/实景之上的一级控件（顶栏按钮、工具条分段器、主搜索框、悬浮批量条）
│     -> 用 L2 浮层控件：V2.button(...) / V2.segmented(...) / SkiaTextField（默认 nested=false） / ShopTheme.glassPill(...)
├─ B. 独立在壁纸/实景之上的一级面板或小组件
│     ├─ 紧凑 KPI 指标卡 / 图标磁贴       -> ShopTheme.clearCard(c, x, y, w, h, ShopTheme.CARD_R, hover)
│     ├─ 侧栏 / 长文阅读卡 / 仪表盘大卡    -> ShopTheme.glassCard(c, x, y, w, h, ShopTheme.CARD_R, hover)
│     └─ 密集商品网格 / 列表 / 表单大舞台  -> ShopTheme.contentStage(c, x, y, w, h)  [默认 R=12u]
│     （注：以上 3 个公开 API 在「实景透视」下已自动切为 visionOS spatialWell，附属无需手写分支）
├─ C. 已经位于 contentStage / glassCard / SkiaDialog 内部的次级容器或控件（严禁再叠玻璃！）
│     ├─ 舞台内子卡片 / 分组块            -> ShopTheme.stageCard(c, x, y, w, h, ShopTheme.STAGE_CARD_R, hover)
│     ├─ 弹窗内子卡片 / 信息卡            -> SkiaDialog.subCard(c, x, y, w, h)  [默认 R=6u]
│     ├─ 弹窗内下凹槽 / 预览框 / 价格档位 -> SkiaDialog.well(c, x, y, w, h, 6.0F)
│     ├─ 弹窗内语义提示条                 -> SkiaDialog.tintedStrip(c, x, y, w, h, 6.0F, accent)
│     ├─ 弹窗内可交互列表行               -> SkiaDialog.interactiveRow(c, x, y, w, h, 6.0F, sel, hv, accent)
│     ├─ 弹窗内方形物品槽                 -> SkiaDialog.itemSlot(c, x, y, size, sel, hv, accent)
│     ├─ 嵌套输入框 / 按钮 / 分段器       -> SkiaTextField.nested(true) / V2.buttonNested(...) / V2.segmentedNested(...)
│     └─ 舞台内底栏状态胶囊               -> V2.footInStage(c, stageX, footY, stageW, left, right)
└─ D. 独立二级 Screen 弹窗或原版容器 Screen
      ├─ 常规弹窗（继承 SkiaDialog）      -> panel(c, x, y, w, h, title)  [底层自动 drawL3Scrim + LiquidGlass.popup]
      ├─ 第三方独立 Screen 弹窗           -> 先画 L3 暗幕，再用 ShopTheme.dialogPanel(c, x, y, w, h)
      └─ 容器界面（AbstractContainerScreen）-> SkiaDialog.bare(c, x, y, w, h) + slotGridWell(...) + this.slotColor = 0 + slotHover(...)
```

### 1.2 对比度与字色速查公式

| 场景 | 必须调用的方法 / 色值 | 实测对比度 |
| --- | --- | --- |
| 常规主文字 / 次级文字 / 弱化文字 | `ShopTheme.text()` / `ShopTheme.text2()` / `ShopTheme.text3()` | AA ~ AAA |
| 玻璃或暗凹槽上的彩色文字（蓝/绿/金/红） | `ShopTheme.adaptiveAccent(color)`（深色向白提亮 **46%**，浅色向墨压实 **38%**） | `5.9 – 10.5:1` |
| 着色胶囊 / 选中行内的彩色前景字（弹窗/表单） | `SkiaDialog.accentOnTint(accent)`（深色向白提亮 **84%**，防双层蓝底吃对比） | `7.7 – 12.7:1` |
| 主操作按钮 / 亮饱和实心徽标 | 主按钮白字 `0xFFFFFFFF`（深色 `flatButton` ACCENT 自动压深 24%~28% 保 `>5.1:1`）；亮绿 `#34D399` / 亮金 `#FBBF24` 实心底配深墨字 `0xFF111827` | `> 5.1:1` |
| L3 深色弹窗嵌套子卡 / 下凹槽 | `subCard`=`0x42060B16`、`well`=`0x4E040812`（冷黑曜石底压住背后杂色） | `6.8 – 10.5:1` |

---

## 2. 数学同心栅格与几何规范（`8u` 体系）

商店主窗口逻辑尺寸上限 `800u × 440u`（`1u ≈ 2.5px @ 1080p`）。全站圆角与边距严格遵循同心公式：

$$R_{\text{outer}} = R_{\text{inner}} + \text{padding}$$

| 常量（`ShopTheme` / `V2` / `ShellV2`） | 数值 | 几何职责 | 同心验证 |
| --- | --- | --- | --- |
| `ShopTheme.WINDOW_RADIUS` | `20.0F` | 商店主外壳圆角（L0 裁切与实景玻璃板） | — |
| `ShopTheme.GAP` | `8.0F` | 页面四边外边距、顶栏下边距、独立卡片间距 | `12 + 8 = 20` |
| `ShopTheme.CARD_R` | `12.0F` | 顶层独立卡片、普通侧栏、内容舞台 (`contentStage`)、L3 弹窗圆角 | `12 + 8 = 20` |
| `ShopTheme.STAGE_PAD` | `6.0F` | 内容舞台内部四边对称内边距 | `6 + 6 = 12` |
| `ShopTheme.STAGE_CARD_R` | `6.0F` | 舞台内轻卡 (`stageCard`)、弹窗内 `subCard`/`well`、底栏胶囊圆角 | `6 + 6 = 12` |
| `ShopTheme.DOCK_H` | `24.0F` | 顶部悬浮 Dock 高度（外圆角 `R = 12u`） | 内置 `16u` 按钮 `R=8u`（边距 `4u`：`8+4=12`）或内缩 `2.5u` 药丸 `R=9.5u` |
| 左侧导航栏条目圆角 | `7.0F` / `9.0F` | 普通侧栏 `R=12u` 内缩 `5u` → `itemR=7u`；实景外挂侧栏 `R=14u` 内缩 `5u` → `itemR=9u` | `7+5=12` / `9+5=14` |
| `ShopTheme.CTRL_GAP` | `5.0F` | 工具条内搜索框、分段器、胶囊按钮之间的统一水平间距 | — |
| `V2.CTRL` | `16.0F` | 标准全胶囊控件高度（按钮 / 输入框 / 分段器，全胶囊 `R = h × 0.5 = 8u`） | — |
| `V2.BAR` | `32.0F` | 顶部工具条占位高度（`8u` 上边距 + `16u` 控件 + `8u` 下边距） | — |
| `V2.FOOT` | `26.0F` | 底部状态栏占位高度（`12u` 胶囊 + `6u` 同心底距 + `8u` 外边距） | `6 + 6 = 12` |
| 容器槽位与底盘（`SkiaDialog`） | `4.5F` / `1.5F` | `slotFrame` 为 `18×18u` 圆角 `4.5u`；`slotGridWell` 四边对称外扩 `1.5u`、底盘 `R=6u` | `4.5 + 1.5 = 6.0` |
| `PriceSpecEditor` 价格档位 | `6.0F` / `4.0F` | 档位凹槽 `R=6u`，内缩 `2u` 放档位胶囊 `R=4u`，底部专留滚动条轨 `STRIP_H=26u` | `4 + 2 = 6` |

### 第三方 `AddonPage` 与管理内嵌页坐标约定

当页面位于 **拓展目录（`ShopModules.registerPage`）** 或 **后台管理内嵌页（`AdminExtensions.registerAdminPage`）** 时，宿主把完整内容区域 `(f.x(), f.y(), f.w(), f.h())` 交给页面自由构图：

```java
float stageX = f.x() + ShopTheme.GAP;                     // 左外边距 8u
float stageRight = f.x() + f.w() - ShopTheme.GAP;         // 右外边距 8u
float stageW = Math.max(40.0F, stageRight - stageX);
float barY = f.y() + ShopTheme.GAP;                       // 工具条顶边 8u（高 V2.CTRL = 16u）
float stageY = f.y() + V2.BAR;                            // 舞台顶边 32u（无工具条页改为 f.y() + ShopTheme.GAP）
float stageBottom = f.y() + f.h() - ShopTheme.GAP;        // 舞台底边距窗口底 8u
float stageH = Math.max(40.0F, stageBottom - stageY);
float footY = f.y() + f.h() - V2.FOOT;                    // 舞台内底栏胶囊顶边（高 12u，底距舞台底 6u）
```

---

## 3. L0 背景控制与 WWDC25 五层级液态玻璃材质

### 3.1 L0 受控背景层（自定义壁纸与实景透视）

- **统一源与无变形裁切**：预设壁纸、服主随包壁纸（随 `.mshop` 与 `brand_default.json` 分发）、玩家本地壁纸（`.minecraft/local/module_shop/`，绝不随模板打包）与实时 3D「实景透视」统一走 L0 管线，按 Cover 比例居中裁切并锁在 `R = 20u` 主窗口内。
- **性能缓存**：`ClientWallpaperStore` 内置三组线程安全 LRU 缓存（展示尺寸图、¼× 高斯预模糊图、外观工作台缩略图）；`SkiaFrame` 复用单块 ¼× 离屏 GPU `Surface` 做实时高斯预模糊（`sigma = 6.5F × UITheme.backdropBlur()`），避免每张卡片重复做昂贵全分辨率模糊。
- **可读性兜底与玩家可控滑块**：系统会分析壁纸平均亮度 `avgLuma` 与对比离散度 `lumaSpread`，自动计算 L0 保护幕（Scrim）浓度；外观工作台同时提供**实时背景模糊（`0%–150%`，默认 `100%`）**与**背景压暗（`Auto` 自动胶囊 / `0%–100%` 手动滑块）**。

### 3.2 WWDC25 五层级表面 API（`ShopTheme`）

| 层级 | 公开 API 方法 | 视觉与光学特性 | 适用场景 |
| --- | --- | --- | --- |
| **Tier 1 · 悬浮胶囊** | `ShopTheme.glassPill(c, x, y, w, h, hover)` | 极清透曲面透镜折射 + 对角菲涅耳高光 + 轻结构影 | 顶栏信息岛、悬浮工具条高阶按钮、悬浮操作胶囊 |
| **Tier 2 · 清透卡片** | `ShopTheme.clearCard(c, x, y, w, h, r, hover)` | 通透折射玻璃，背景纹路清晰可辨（实景下自动转 `spatialWell`） | 首页/个人页快捷磁贴、KPI 指标卡、拓展入口卡 |
| **Tier 3 · 柔雾卡片** | `ShopTheme.glassCard(c, x, y, w, h, r, hover)` | 克制柔雾玻璃，兼顾通透感与长文可读性（实景下自动转 `spatialWell`） | 独立侧栏、Bento 仪表盘大卡、表单工作区、行情图表主卡 |
| **Tier 4 · 内容舞台** | `ShopTheme.contentStage(c, x, y, w, h)` | 宽柔焦、零边缘畸变的平静工作台（实景下自动转 `spatialWell`） | 密集商品网格、表格、股市列表、任务树、盲仓与红包大厅 |
| **Tier 4 内层轻卡** | `ShopTheme.stageCard(c, x, y, w, h, ShopTheme.STAGE_CARD_R, hover)` | 轻量半透明平面 + `0.55px` 柔边，**零额外模糊** | 放在 `contentStage` 内部的单条卡片、分组子块、详情栏 |
| **Tier 5 · 强隔离浮层** | `ShopTheme.popupPanel(c, x, y, w, h, r)` / `ShopTheme.dialogPanel(...)` | 高隔离度磨砂弹窗 + 深投影，彻底压住底层元素 | 独立二级 `Screen`、确认弹窗、下拉选择器、右键菜单 |

### 3.3 双轨控件降级规则（杜绝玻璃叠玻璃）

控件所处的“宿主层级”决定了它该画成什么样子：
- **放在壁纸/实景之上（L2 工具条）**：使用标准 `V2.button`、`V2.segmented`、`SkiaTextField`（默认 `nested = false`），呈现悬浮玻璃质感。
- **放在玻璃面板/弹窗内部（L1 嵌套态）**：必须切换为降级版——`V2.buttonNested`、`V2.segmentedNested`、`SkiaTextField.nested(true)`（半透明微凹填充 + 细边框，零外阴影、零折射、零死白粗描边），让输入框与按钮/标签在浅色与深色下都一眼可辨且不刺眼。

---

## 4. visionOS 空间玻璃模式（实景透视专属架构）

当玩家启用「实景透视」壁纸时，`LiquidGlass.spatialActive()`（`active() && ClientWallpaperStore.isLiveWorldActive()`）返回 `true`，商店自动从平面壁纸范式切换为完整的 **Apple Vision Pro（visionOS）空间玻璃形态**；切回其他任何壁纸时严格 100% 退回壁纸模式，零视觉漂移。

### 为什么这样设计？（visionOS HIG 落地解读）

1. **主玻璃板 `MODE_LIVE_SHELL`（Floating Glass Window Slab）**
   - 整块 `R = 20u` 主窗就是一块悬浮在实时 3D 游戏世界面前的物理光学玻璃板，自带 `18u` 曲面半月板边缘折射、微弱色散、顶部弧面高光与双层 Z 轴空间投影（远端柔云影 + 近端接触影），让窗口真正“浮在方块世界前面”而不是贴在屏幕上的半透明黑框。
2. **悬空外挂导航（Overhanging Spatial Ornaments）**
   - 为什么顶栏与左侧导航要“跨在窗口外边”而不是塞在玻璃板里面？这是 visionOS 最核心的人机工程学思想：**把持久导航 chrome 剥离到主窗体外的独立 Z 平面**，既把 100% 的主玻璃面积让给商品与数据，又用“跨边悬浮”一眼告诉玩家“哪些是全局导航、哪些是当前页面内容”。
   - **实现参数**：顶栏 Dock 跨挂于主窗顶边上方 `50%`（`topOverhang = min(12u, max(0, py - 5u))`）；左侧垂直导航栏向外探出 `16u`（`railOverhang = min(16u, max(0, px - 6u))`，在 `854×480` 小窗自动安全夹持绝不裁切）；均采用 `LiquidGlass.spatialOrnament(...)` 双层空间投影 + 中性自适应玻璃。
   - **纯白高光选中态（Pure-White Vibrancy）**：实景背后的 Minecraft 地形颜色不可预测（蓝天/草地/岩浆/雪原），因此外挂导航的选中胶囊改用高对比纯白光泽态，取代容易和背景撞色的饱和色块。
3. **底部空间操控条（Bottom Window Bar `● ━━━━━━`）**
   - 主窗底边下方 `7.5u` 居中悬浮 Vision Pro 标志性的圆形关闭珠（`●`，可点击关闭商店）与半透明抓手胶囊（`━━━━━━`），进一步锚定主窗口的物理边界。
4. **向内雕刻的内嵌凹槽（Recessed `spatialWell`）**
   - 主窗体已经是一整块悬浮折射玻璃，里面的卡片和内容舞台绝不能再凸起叠第二层玻璃。改用 `LiquidGlass.spatialWell(...)` 向玻璃内部雕刻凹槽：冷黑曜石/霜晶凹底 + 顶部内阴影（模拟顶光落进凹槽壁）+ 底部反光唇线（catchlight lip）。
   - **第三方附属零成本自动继承**：`ShopTheme.clearCard`、`ShopTheme.glassCard`、`ShopTheme.contentStage` 以及 `HomeWidget`（`hostDrawsCardChrome() == true`）均已内置 `spatialActive()` 自动分流——附属代码不用改一行，切到实景透视即自动获得原生凹槽与悬停扫光。
5. **跟随指针的光学悬停扫光（Pointer-Tracked `spatialHoverLift`）**
   - 鼠标滑过首页卡片、个人页 Bento、商品网格（`CardGrid`）与拓展目录磁贴时，`LiquidGlass.spatialHoverLift` 会在光标位置投射柔滑径向镜面光晕并点亮最近一侧边缘的菲涅耳高光。
   - **硬性绘制顺序铁律**：`spatialHoverLift` 必须画在卡片底板阶段（**文字绘制之前**），绝不能盖在文字之上，否则会冲淡文字对比度。正确分层下，悬停时正文依然保持 `17.69:1` 锐利可读。
6. **3D 玩家实体 Z-Lift（`CoreHeroWidget`）**
   - 个人页 3D 角色展示卡在实景模式下开启 Z 轴抬升：脚下改画分离式双层体积投射影 + 微光底座光环，人物模型略微放大（`0.315h` / `0.44h`）并加入轻量鼠标视差（`±3.5u` X / `±2.0u` Y），让角色像立体全息手办一样“浮出”玻璃表面。

---

## 5. 字重与排版层级规范

2.1.x 提供完整的 **400 / 500 / 600 / 700** 四档字重，避免整页全是细字或全粗体糊成一团：

| 语义角色 | 推荐方法 | 字重 | 推荐字号 | 颜色 |
| --- | --- | --- | --- | --- |
| 页面主标题 / 核心 KPI 大数字 | `V2.bold(...)` | 700 Bold | `V2.FS_T` (`9.5F`) ~ `14F` | `ShopTheme.text()` |
| 卡片标题 / 区块标题 / 选中页签 / 主按钮 | `V2.semibold(...)` | 600 SemiBold | `V2.FS` (`7.0F`) ~ `8.4F` | `ShopTheme.text()`（主按钮用 `0xFFFFFFFF`） |
| 徽章胶囊 / 状态标签 / 普通按钮 / 金额数值 | `V2.medium(...)` | 500 Medium | `V2.FS_XS` (`5.25F`) ~ `V2.FS_S` (`6.0F`) | `ShopTheme.adaptiveAccent(c)` / `ShopTheme.text()` |
| 正文描述 / 表头 / 副标题 / 时间戳 / 提示 | `V2.text(...)` | 400 Regular | `V2.FS_XS` (`5.25F`) ~ `V2.FS` (`7.0F`) | `ShopTheme.text2()` / `ShopTheme.text3()` |

- **图标与文字的视觉平行**：所有「图标 + 文字」按钮与标题行，图标中心 `cy` 与 `Text.drawLine` 的 `cy` 取同一几何中线。
- **徽章药丸**：统一用 `V2.tag(c, label, color, x, cy)` 或 `HomeWidgetKit.pill(...)`，勿手写低透明矩形以免在亮壁纸或实景天空上发虚。

---

## 6. 标准页面、弹窗与容器代码模板

### 6.1 两种一级页面范式（`AddonPage`）

- **范式 A：工作台型（列表 / 网格 / 交易 / 任务 / 股市 / 盲仓）**  
  顶行放 `V2.CTRL (16u)` 全胶囊工具条（间距 `ShopTheme.CTRL_GAP = 5u`）→ 中部铺整块 `ShopTheme.contentStage`（`R=12u`）→ 内部四边内收 `6u` 用 `ListTable` / `ShopTheme.stageCard(..., STAGE_CARD_R, hover)` → 底部用 `V2.footInStage`。
- **范式 B：Bento 仪表盘 / 多栏工作区（活动后台 / 数据总览 / 职业概览）**  
  不铺 `contentStage`，直接在壁纸/实景上以 `ShopTheme.GAP = 8u` 分隔独立卡片：紧凑 KPI 用 `ShopTheme.clearCard`，阅读/编辑区用 `ShopTheme.glassCard`，卡片内部次级行用 `ShopTheme.stageCard`（严禁嵌套第二层玻璃）。

```java
// 范式 A 标准骨架（第三方 AddonPage）
@Override
public void render(Canvas c, AddonFrame f) {
    float stageX = f.x() + ShopTheme.GAP;
    float stageRight = f.x() + f.w() - ShopTheme.GAP;
    float stageW = Math.max(40.0F, stageRight - stageX);
    float barY = f.y() + ShopTheme.GAP;
    float cy = barY + V2.CTRL * 0.5F;

    float tw = V2.bold(c, "示例附属", V2.FS_T, ShopTheme.text(), stageX, cy, 80.0F, Text.Align.LEFT);
    float sx = stageX + tw + ShopTheme.GAP;
    this.segRects = V2.segmented(c, new String[]{"全部", "进行中"}, this.tabIndex, sx, barY, null);
    float searchX = V2.segmentedRight(this.segRects) + ShopTheme.CTRL_GAP;
    float actionW = V2.buttonWidth("新建");
    float actionX = stageRight - actionW;
    V2.button(c, "新建", V2.Btn.PRIMARY, actionX, barY, actionW, V2.CTRL, 0.0F);
    if (this.search != null) {
        float searchW = Math.min(140.0F, actionX - ShopTheme.CTRL_GAP - searchX);
        this.search.visible(searchW >= 48.0F).bounds(searchX, barY, Math.max(48.0F, searchW), V2.CTRL);
        if (searchW >= 48.0F) this.search.render(c, f.mouseX(), f.mouseY(), f.dtMs());
    }

    float stageY = f.y() + V2.BAR;
    float stageH = Math.max(40.0F, f.y() + f.h() - ShopTheme.GAP - stageY);
    ShopTheme.contentStage(c, stageX, stageY, stageW, stageH);

    float footY = f.y() + f.h() - V2.FOOT;
    float bodyY = stageY + ShopTheme.STAGE_PAD;
    float bodyH = Math.max(24.0F, footY - bodyY - 4.0F);
    ShopTheme.stageCard(c, stageX + ShopTheme.STAGE_PAD, bodyY,
            stageW - ShopTheme.STAGE_PAD * 2.0F, bodyH, ShopTheme.STAGE_CARD_R, 0.0F);
    V2.footInStage(c, stageX, footY, stageW, "显示 1-10 / 共 10 条", "点击卡片查看详情");
}
```

### 6.2 二级模态弹窗（`SkiaDialog` / 第三方独立 `Screen`）

- **背景与壳层**：
  - 内部弹窗继承 `SkiaDialog`，框架自动绘制全屏 `LiquidGlass.drawL3Scrim` 与居中缩放进场动画；覆写 `renderBackground` 时开头必须写 `if (skia()) { super.renderBackground(g, mx, my, pt); return; }`，**严禁在 Skija 模式下画不透明死黑背景盖掉 L3 暗幕**。
  - 第三方独立 `Screen` 先画克制暗幕（如 `Draw.fill(c, 0, 0, vw, vh, 0, ShopTheme.dark() ? 0x56040812 : 0x34081222)`），再画 `ShopTheme.dialogPanel(c, px, py, pw, ph)`（`R = 12u`）。
- **弹窗内部 9 大标准化 L3 原语（`SkiaDialog.*`）**：
  - `subCard(c, x, y, w, h)`（默认 `R=6u`）：弹窗内分组信息卡 / 列表底板。
  - `well(c, x, y, w, h, 6.0F)`：下凹预览区、价格档位区、详情槽。
  - `tintedStrip(c, x, y, w, h, 6.0F, accent)`：语义提示/警告/费用条（`accent=0` 为中性柔雾条）。
  - `interactiveRow(c, x, y, w, h, 6.0F, selected, hover, accent)`：可点击/可选中列表行。
  - `itemSlot(c, x, y, size, selected, hover, accent)`：弹窗内方形物品槽。
  - `divider(c, x, y, w)`：低干扰半透明分割线。
  - `accentOnTint(accent)`：着色胶囊与选中行的高对比字色（深色 84% 提亮）。
  - 所有嵌入弹窗内的 `SkiaTextField` 建议开启 `.nested(true)`；`PriceSpecEditor` 嵌入式价格组件已原生采用 `.nested(true)` + 同心胶囊模式条 + `R=6/R=4` 档位凹槽 + `STRIP_H=26u` 独立滚动条轨。

### 6.3 原版容器界面（`AbstractContainerScreen` + `SkiaDialog.bare`）

适用于带玩家背包/物品槽的界面（如出货箱、批量添加、存入货币、管理员发放、奖励编辑）：
1. 用 `SkiaDialog.bare(c, leftPos, topPos, imageWidth, imageHeight)` 绘制外面板（内部自动对齐 `LiquidGlass.setFrame` 并铺设全屏 `drawL3Scrim`）。
2. 在构造方法或 `init()` 中设置 **`this.slotColor = 0`**，抑制原版生硬的 90° 灰方块槽位悬停高亮。
3. 多格槽位组统一用 `SkiaDialog.slotGridWell(c, firstSlotX, firstSlotY, cols, rows)` 画精确四边对称 `1.5u` 内边距的下凹底盘，单格用 `SkiaDialog.slotFrame`（`R=4.5u`），悬停用 `SkiaDialog.slotHover(c, leftPos, topPos, this.hoveredSlot)` 画圆角微光。
4. 容器内原版无边框 `EditBox` 配合 `SkiaDialog.fieldFrame` + `SkiaDialog.themeBox(box)`；操作按钮用 `SkiaDialog.flatButton`（自动过深色 `ACCENT` 对比度）。

---

## 7. 首页 & 个人总览小组件规范（`HomeWidget` / `HomeWidgetKit` · API 1.10.0）

- **类 iOS WidgetKit 声明式契约**：必须准确声明 `category()`（`MARKET`/`ACTIVITY`/`UTILITY` 默认落发现首页，`PERSONAL`/`FINANCE` 默认落个人总览）、`description()`、`supportedSurfaces()`（默认双画布全开放，除非强绑定单场景）与**真正实现过排版的 `supportedSizes()`**——宿主右键菜单与拖拽缩放严格只呈现你声明的尺寸，绝不会凭空生成未实现的 `2×2` 选项。
- **双画布定位零重复**：发现首页承担「全服广场（公告、活动、行情、公共玩法）」，个人总览承担「个人档案 + 多币种资产与收支中枢 + 我的动态与待办」。不希望默认占格的附属可调用 `.optionalOnly()`，交由玩家随时在任一画布右键 `+ 添加小组件` 按需启用。
- 始终保持 `hostDrawsCardChrome() == true`：宿主自动按“壁纸模式（Tier 2/3 液态玻璃）”与“实景透视（visionOS `spatialWell` + `spatialHoverLift`）”切换外壳，并接管整理模式对齐框、右下角拖拽改尺寸手柄与右键管理菜单。
- 小组件内部只画清晰内容，**绝不自绘不透明整卡底板、满幅插图或顶/底装饰横线**；无数据或待同步态一律用 `HomeWidgetKit.emptyState(...)`，杜绝卡片中段大片空白。
- 标题用 `V2.semibold`（600）、KPI 主值用 `V2.bold`（700）、状态胶囊用 `HomeWidgetKit.pill(...)`、副标题用 `V2.text`（400）。
- 逐一验证声明的全部尺寸在宽屏与窄窗下的排布，确保不裁字、不重叠。

---

## 8. 严禁反模式 & 人/AI 双端发布前验收清单

发版或代码审查前，逐项核对以下 **12 条二元检查项**（任一不通过即阻断合入）：

1. **[ ] 零玻璃叠玻璃**：`contentStage`、`glassCard`、`SkiaDialog` 内部没有二次调用 `glassCard` / `clearCard` / `LiquidGlass.pill`。
2. **[ ] 零不透明色块盖背景**：无 `Draw.fill(..., 0xFFFFFFFF)`、`ShopTheme.content()`、`ShopTheme.card() | 0xFF000000` 或 `renderBackground` 死黑遮罩。
3. **[ ] 严格同心圆角**：外壳 `20u` → 外框/舞台/弹窗 `12u`（距 `8u`）→ 内卡/凹槽/底栏 `6u`（距 `6u`）→ 槽位 `4.5u`（距 `1.5u`）；按钮/分段器全胶囊 `h × 0.5`。
4. **[ ] 双轨嵌套控件**：玻璃面板/弹窗内的 `SkiaTextField` 使用 `.nested(true)`，嵌套按钮/分段器使用 `V2.buttonNested` / `V2.segmentedNested` 或 `SkiaDialog.flatButton`。
5. **[ ] 零装饰性横条**：卡片顶部/底部、文字下方无任何彩色装饰细条。
6. **[ ] 零硬编码旧皮肤名**：不写 `if ("rose".equals(ShopTheme.skin()))`，每帧动态读取 `ShopTheme` 颜色与 `ShopTheme.dark()`。
7. **[ ] 深浅对比度过 WCAG AA（≥ 4.5:1）**：彩色文字走 `ShopTheme.adaptiveAccent`；着色底上的彩字走 `SkiaDialog.accentOnTint`；亮实心徽标配 `0xFF111827` 深墨字。
8. **[ ] 实景透视与壁纸零串扰**：任何 visionOS 专属视觉严格门控在 `LiquidGlass.spatialActive()` 后；悬停扫光 `spatialHoverLift` 必须画在文字之前。
9. **[ ] 容器槽位零直角灰块**：容器界面设置 `this.slotColor = 0`，配 `slotGridWell` + `slotFrame` + `slotHover`。
10. **[ ] 窄屏安全（854×480）**：工具条、外挂导航与弹窗在 `854×480` 视口下不越界、不裁切底部主按钮。
11. **[ ] 资源与状态清理**：页面切走隐藏 `SkiaTextField`（`cancelInput`），退服（`LoggingOut`）清空客户端缓存。
12. **[ ] 专用服零崩溃**：`@Mod` 主类绝不 `import` `Canvas`、`ShopTheme`、`HomeWidget`、`V2` 或 `Screen`；公开 API 类不泄露主模组闭源内部类型。
