# Module-Shop 2.1.0 附属 UI 设计规范（Apple WWDC25 液态玻璃）

> 多平台说明：本文由 Module Shop 2.1.0 主线同步，示例以 NeoForge 1.21.1 为准；Forge 1.20.1、NeoForge 26.3、Fabric 26.3 的 Maven 坐标与平台依赖见仓库 [README](../README.md)。

> 适用版本：**Module-Shop 2.1.0+**（公共 MIT API **1.9.0**） · Minecraft 1.21.1 · NeoForge 21.1.248 · AtomLib 0.4.0+  
> 配套文档：[public-api.md](public-api.md) · [home-widgets-guide.md](home-widgets-guide.md)  
> 授权：本规范及文中全部 `ShopTheme` / `V2` / `HomeWidgetKit` 公开接口按 [MIT License](../LICENSE) 开放。

Module-Shop 2.1.0 已全面退役旧版 7 套扁平纯色皮肤，统一升级为 **Apple WWDC25 五层级液态玻璃（Liquid Glass）** 与 **`8u` 数学同心圆角栅格**，并原生支持 **浅色 / 深色**、**5 套官方壁纸（含「实景透视」实时 3D 游戏背景）** 以及 **玩家本地壁纸 / 服主随包壁纸**。

附属模组只需基于 `module_shop-2.1.0-api.jar` 中的 `ShopTheme`、`V2`、`ListTable`、`HomeWidgetKit` 与 `Draw`，严格遵守以下规范，即可在不依赖任何主模组内部类的前提下，获得与内置页面像素级一致的高级感与双色可读性。

---

## 1. 数学同心栅格与间距规范（`8u` 体系）

商店外壳窗口宽上限 `800u`、高上限 `440u`（`1u ≈ 2.5px @ 1080p`）。所有间距与圆角严格服从同心圆角公式 **\(R_{\text{outer}} = R_{\text{inner}} + \text{padding}\)**：

| 常量（`ShopTheme` / `V2`） | 数值 | 几何职责 | 同心关系 |
| --- | --- | --- | --- |
| `ShopTheme.WINDOW_RADIUS` | `20.0F` | 商店主外壳圆角 | — |
| `ShopTheme.GAP` | `8.0F` | 页面四边外边距、顶栏下边距、独立卡片间距 | `12 + 8 = 20` |
| `ShopTheme.CARD_R` | `12.0F` | 顶层独立卡片、侧栏、内容舞台 (`contentStage`) 与标准弹窗圆角 | `12 + 8 = 20` |
| `ShopTheme.STAGE_PAD` | `6.0F` | 内容舞台内部四边对称内边距 | `6 + 6 = 12` |
| `ShopTheme.STAGE_CARD_R` | `6.0F` | 舞台内轻卡片 (`stageCard`)、表头玻璃带、左侧筛选行、底栏胶囊圆角 | `6 + 6 = 12` |
| `ShopTheme.DOCK_H` | `24.0F` | 顶部悬浮 Dock 高度 | — |
| `ShopTheme.CTRL_GAP` | `5.0F` | 工具条内搜索框、分段器、胶囊按钮之间的统一水平间距 | — |
| `V2.CTRL` | `16.0F` | 标准全胶囊控件高度（按钮 / 输入框 / 分段器，圆角 `R = 8u`） | — |
| `V2.BAR` | `32.0F` | 顶部工具条占位高度（`8u` 上边距 + `16u` 控件 + `8u` 下边距） | — |
| `V2.FOOT` | `26.0F` | 底部状态栏占位高度（`12u` 胶囊 + `6u` 同心底距 + `8u` 外边距） | `6 + 6 = 12` |

### 坐标约定（第三方 `AddonPage` 与管理内嵌页）

当你的页面位于 **拓展目录（`ShopModules.registerPage`）** 或 **后台管理内嵌页（`AdminExtensions.registerAdminPage`）** 时，宿主不会自动替你铺设 `contentStage`，而是将完整内容区域 `(f.x(), f.y(), f.w(), f.h())` 直接交给你的页面在壁纸/实景之上自由构图：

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

## 2. WWDC25 五层级液态玻璃材质体系（严禁玻璃叠玻璃）

**第一铁律**：不同层级各司其职，**绝不允许在 `contentStage` 或 `glassCard` 内部再次嵌套 `glassCard` / `clearCard`（玻璃叠玻璃会导致双重折射浑浊发灰与帧率下降）**。

| 层级 | 公开 API 方法 | 视觉特性 | 适用场景 |
| --- | --- | --- | --- |
| **Tier 1 · 悬浮胶囊** | `ShopTheme.glassPill(c, x, y, w, h, hover)` | 极清透 + 曲面边缘透镜折射 + 对角菲涅耳高光 | 悬浮操作胶囊、顶栏信息岛、工具条高阶按钮 |
| **Tier 2 · 清透卡片** | `ShopTheme.clearCard(c, x, y, w, h, r, hover)` | 通透折射玻璃，背景纹路清晰可辨 | 首页/个人页快捷图标、KPI 指标卡、轻仪表盘磁贴 |
| **Tier 3 · 柔雾卡片** | `ShopTheme.glassCard(c, x, y, w, h, r, hover)` | 克制柔雾玻璃，兼顾通透感与长文可读性 | 独立侧栏、Bento 仪表盘大卡、表单工作区、行情图表主卡 |
| **Tier 4 · 内容舞台** | `ShopTheme.contentStage(c, x, y, w, h)` | 统一 `R=12u` 大幅柔雾工作台，稳住密集数据 | 表格、商品网格、股市列表、任务树、盲仓列表、红包大厅 |
| **Tier 4 内层轻卡** | `ShopTheme.stageCard(c, x, y, w, h, ShopTheme.STAGE_CARD_R, hover)` | 轻量半透明平面 + `0.65px` 柔边，**零额外模糊** | 放在 `contentStage` 内部的单条卡片、分组子块、详情栏 |
| **Tier 5 · 强隔离浮层** | `ShopTheme.popupPanel(c, x, y, w, h, r)` / `ShopTheme.dialogPanel(...)` | 高隔离度磨砂弹窗，彻底压住底层复杂元素 | 独立二级 `Screen`、确认弹窗、下拉选择器、右键菜单 |

### 两种官方标准页面布局范式

1. **范式 A：工作台型页面（推荐用于列表、网格、交易、任务、股市等高密度页面）**
   - 顶部：`[stageX, barY]` 摆一行 `V2.CTRL (16u)` 高度的全胶囊工具条（标题 / 分段器 `V2.segmented` / 搜索框 `SkiaTextField` / 按钮 `V2.button`，统一间隔 `ShopTheme.CTRL_GAP = 5u`）。
   - 中部：画一块统一 `ShopTheme.contentStage(c, stageX, stageY, stageW, stageH)`（`R = 12u`）。
   - 舞台内部：四边内收 `ShopTheme.STAGE_PAD = 6u`；列表用 `ListTable` / `V2.tableHead` / `V2.rowBg`，卡片用 `ShopTheme.stageCard(..., ShopTheme.STAGE_CARD_R, hover)`，底部用 `V2.footInStage(c, stageX, footY, stageW, leftText, rightText)`。
2. **范式 B：Bento 仪表盘 / 多栏工作区（推荐用于活动后台、数据总览、职业概览）**
   - 不铺 `contentStage`，直接在壁纸上用 `ShopTheme.GAP = 8u` 分隔独立顶级面板：
     - 导航栏 / 阅读区 / 主编辑区：`ShopTheme.glassCard(c, x, y, w, h, ShopTheme.CARD_R, 0)`；
     - 顶部紧凑 KPI 数字卡：`ShopTheme.clearCard(c, x, y, w, h, ShopTheme.CARD_R, hover)`；
     - 面板内部次级分组行/标签：使用轻量半透明底（如 `ShopTheme.stageCard` 或 `Draw.fill(..., Draw.alpha(ShopTheme.borderDim(), ...))`），**严禁嵌套第二层玻璃**。

---

## 3. 字重与排版层级规范

2.1.0 提供完整的 **400 / 500 / 600 / 700** 四档字重，避免整页全是细字或全是粗体糊成一团：

| 语义角色 | 推荐方法 | 字重 | 推荐字号 | 颜色 |
| --- | --- | --- | --- | --- |
| 页面主标题 / 核心 KPI 大数字 | `V2.bold(...)` | 700 Bold | `V2.FS_T` (`9.5F`) ~ `14F` | `ShopTheme.text()` |
| 卡片标题 / 区块标题 / 选中页签 / 主按钮 | `V2.semibold(...)` | 600 SemiBold | `V2.FS` (`7.0F`) ~ `8.4F` | `ShopTheme.text()`（主按钮用 `0xFFFFFFFF`） |
| 徽章胶囊 / 状态标签 / 普通按钮 / 金额数值 | `V2.medium(...)` | 500 Medium | `V2.FS_XS` (`5.25F`) ~ `V2.FS_S` (`6.0F`) | `ShopTheme.adaptiveAccent(c)` / `ShopTheme.text()` |
| 正文描述 / 表头 / 副标题 / 时间戳 / 提示 | `V2.text(...)` | 400 Regular | `V2.FS_XS` (`5.25F`) ~ `V2.FS` (`7.0F`) | `ShopTheme.text2()` / `ShopTheme.text3()` |

### 图标与文字的视觉平行

- 所有「图标 + 文字」胶囊按钮或标题行，图标中心 `cy` 与 `Text.drawLine` 的 `cy` 必须取同一几何中线；
- 徽章药丸统一用 `V2.tag(c, label, color, x, cy)` 或 `HomeWidgetKit.pill(...)`，不要手写低透明单色圆角矩形，以免在亮樱花壁纸或「实景透视」天空上失去可读性。

---

## 4. 色彩、纯玻璃铁律与双色自适应（含「实景透视」）

1. **禁止硬编码纯色底板与自带卡片插图**：
   - 严禁在页面或小组件里用 `Draw.fill(..., 0xFFFFFFFF)`、`Draw.fill(..., ShopTheme.content())`、`Draw.fill(..., ShopTheme.card())` 铺一整块不透明底色，也不要在卡片里塞满不透明装饰底图或大面积实心蓝/紫渐变块——直接把视觉层次交给液态玻璃与壁纸反差。
   - **禁止装饰性边缘横条**：不要给卡片顶部或底部加彩色细横线（稀有度线、装饰下划线等），靠背景与玻璃边缘反差区分层级即可。
2. **语义强调色双端过 WCAG AA**：
   - 彩色文字或状态数字放在玻璃底上时，使用 `ShopTheme.adaptiveAccent(color)`（深色模式自动向白提亮 `28%`，浅色模式自动向墨压实 `18%`），避免深色下的深蓝字（如 `#2563EB`）或浅色下的亮黄/浅绿字发虚看不清。
   - 亮色高饱和实心徽标（如亮绿 `#34D399`、亮金 `#FBBF24`）上的文字用深墨色 `0xFF111827`，不要用纯白。
3. **兼容「实景透视」（实时 3D 游戏背景）**：
   - 只要你使用 `ShopTheme.contentStage` / `glassCard` / `clearCard` / `glassPill` / `popupPanel`，在玩家切换到「实景透视」时会自动对当前游戏画面做 GPU 实时折射与 ¼× 高斯柔焦，附属无需编写任何额外判断代码。

---

## 5. 标准附属页面代码模板（范式 A：工作台型）

```java
import cn.autoforged.module_shop.api.client.AddonFrame;
import cn.autoforged.module_shop.api.client.AddonPage;
import cn.autoforged.module_shop.api.client.AddonPageHost;
import cn.autoforged.module_shop.api.client.ShopTheme;
import cn.autoforged.module_shop.client.ui.render.Text;
import cn.autoforged.module_shop.client.ui.v2.ListTable;
import cn.autoforged.module_shop.client.ui.v2.V2;
import cn.autoforged.module_shop.client.ui.widget.SkiaTextField;
import io.github.humbleui.skija.Canvas;

public final class ExampleAddonPage implements AddonPage {
    private final ListTable table = new ListTable();
    private SkiaTextField search;
    private int tabIndex = 0;
    private float[][] segRects = new float[0][];

    @Override
    public void init(AddonPageHost host) {
        this.search = new SkiaTextField(host.screen(), host.font(), 48)
                .placeholder("搜索条目...")
                .clearable(true)
                .fontSize(V2.FS_S);
        host.registerInput(this.search.editBox());
    }

    @Override
    public void render(Canvas c, AddonFrame f) {
        float stageX = f.x() + ShopTheme.GAP;
        float stageRight = f.x() + f.w() - ShopTheme.GAP;
        float stageW = Math.max(40.0F, stageRight - stageX);
        float barY = f.y() + ShopTheme.GAP;
        float cy = barY + V2.CTRL * 0.5F;

        // 1. 顶部工具条（左对齐 stageX，控件统一间隔 ShopTheme.CTRL_GAP = 5u）
        float tw = V2.bold(c, "示例附属", V2.FS_T, ShopTheme.text(), stageX, cy, 80.0F, Text.Align.LEFT);
        float sx = stageX + tw + ShopTheme.GAP;
        this.segRects = V2.segmented(c, new String[]{"全部", "进行中"}, this.tabIndex, sx, barY, null);
        float searchX = V2.segmentedRight(this.segRects) + ShopTheme.CTRL_GAP;
        float actionW = V2.buttonWidth("新建");
        float actionX = stageRight - actionW;
        V2.button(c, "新建", V2.Btn.PRIMARY, actionX, barY, actionW, V2.CTRL, 0.0F);
        if (this.search != null) {
            float searchW = Math.min(140.0F, actionX - ShopTheme.CTRL_GAP - searchX);
            if (searchW >= 48.0F) {
                this.search.visible(true).bounds(searchX, barY, searchW, V2.CTRL);
                this.search.render(c, f.mouseX(), f.mouseY(), f.dtMs());
            } else {
                this.search.visible(false);
            }
        }

        // 2. Tier 4 统一柔雾内容舞台（R = 12u，四边外边距均为 8u）
        float stageY = f.y() + V2.BAR;
        float stageH = Math.max(40.0F, f.y() + f.h() - ShopTheme.GAP - stageY);
        ShopTheme.contentStage(c, stageX, stageY, stageW, stageH);

        // 3. 舞台内主体内容（内收 6u，子卡片使用 ShopTheme.stageCard + R=6u，严禁玻璃叠玻璃）
        float footY = f.y() + f.h() - V2.FOOT;
        float bodyY = stageY + ShopTheme.STAGE_PAD;
        float bodyH = Math.max(24.0F, footY - bodyY - 4.0F);
        float innerX = stageX + ShopTheme.STAGE_PAD;
        float innerW = stageW - ShopTheme.STAGE_PAD * 2.0F;
        ShopTheme.stageCard(c, innerX, bodyY, innerW, bodyH, ShopTheme.STAGE_CARD_R, 0.0F);

        // 4. 舞台内同心底栏（左右与底部均精确内收 6u，胶囊 R = 6u）
        V2.footInStage(c, stageX, footY, stageW, "显示 1-10 / 共 10 条", "点击卡片查看详情");
    }
}
```

---

## 6. 独立二级弹窗（`Screen`）规范

- 全屏背景只需画一层克制暗幕（如 `Draw.fill(c, 0, 0, vw, vh, 0, 0x7A080C16)`），不要把背后游戏或商店画面完全抹成死黑；
- 弹窗容器使用 `ShopTheme.dialogPanel(c, px, py, pw, ph)`（Tier 5 强隔离液态玻璃，`R = 12u`）；
- 弹窗内部标题栏与表单区块四边内边距统一 `10u ~ 12u`，输入框用 `SkiaTextField`，主/次按钮用 `V2.button(..., V2.CTRL, hover)` 全胶囊按钮并保持 `ShopTheme.CTRL_GAP = 5u` 间距。

---

## 7. 首页小组件规范（`HomeWidget` / `HomeWidgetKit`）

- 始终保持 `hostDrawsCardChrome() == true`，由宿主按发现首页 / 个人页层级自动绘制 Tier 2 / Tier 3 液态玻璃外壳（`R = 12u`）、整理模式精准外框与右下角缩放手柄；
- 小组件内部严禁再绘制整卡不透明背景、顶部彩色装饰线或满幅插图；
- 标题用 `V2.semibold`（600）、KPI 主值用 `V2.bold`（700）、状态胶囊用 `HomeWidgetKit.pill(...)`、副标题用 `V2.text`（400）；
- 务必同时检查 `SMALL`（1×1）、`MEDIUM`（2×1）、`LARGE`（2×2）三档尺寸，保证窄格不截断、宽格不空荡。

---

## 8. 严禁反模式清单（发布前逐项排查）

1. **严禁玻璃叠玻璃**：`contentStage` / `glassCard` 内绝不再调 `glassCard` / `clearCard`。
2. **严禁不透明色块盖背景**：不要用 `Draw.fill(..., ShopTheme.content())` 或 `ShopTheme.card() | 0xFF000000` 把整个页面抹实。
3. **严禁手写非同心圆角**：窗口 `20u` → 外框/舞台 `12u`（边距 `8u`）→ 内卡片/底栏 `6u`（边距 `6u`），控件全胶囊 `h * 0.5F`。
4. **严禁硬编码旧 7 套皮肤名**：不要 `if ("rose".equals(ShopTheme.skin()))`，统一通过 `ShopTheme.dark()` 与颜色/玻璃方法自适应。
5. **严禁边缘装饰横条**：去掉卡片顶/底装饰色条与文字下方装饰短横线。
6. **严禁忽略深色低对比度**：深色模式下的彩字一律经 `ShopTheme.adaptiveAccent(color)` 或 `V2.tag(...)`。
7. **严禁漏掉 `cancelInput()` / `LoggingOut` 清理**：页面切走时隐藏 `SkiaTextField`，退出服务器时清空客户端缓存。
8. **严禁主类引用客户端类**：`@Mod` 主类绝不 `import` `Canvas`、`ShopTheme`、`HomeWidget`、`V2` 或 `Screen`，防止专用服崩服。