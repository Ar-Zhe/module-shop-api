# Module-Shop 小组件与首页扩展 · 开发指南（API 1.10.0）

> 多平台说明：本文由 Module Shop 2.1.2 主线同步，示例以 NeoForge 1.21.1 为准；Forge 1.20.1、NeoForge 26.3、Fabric 26.3 的 Maven 坐标与平台依赖见仓库 [README](../README.md)。

> 适用版本：**Module-Shop 2.1.2+**（公共 MIT API **1.10.0**，100% 向后兼容 `1.9.0` 附属） · Minecraft 1.21.1 · NeoForge 21.1.248 · AtomLib 0.4.0+  
> 授权：本指南及文中引用的全部公开 API 接口按 [MIT License](../LICENSE) 开放。  
> 配套文档：[public-api.md](public-api.md) · [ui-design-spec.md](ui-design-spec.md)

**API 1.10.0 核心设计理念（类 Apple iOS WidgetKit 自动对接标准）**：  
第三方作者只需在注册时**声明小组件的能力契约**（语义分类、允许画布、默认落位画布、真实支持的尺寸与一句话简介），宿主就会**全自动**完成：
1. **双画布智能默认落位 + 零重复**：公域玩法/市场类默认进「发现首页」，个人成长/账务类默认进「个人总览」，同时两张画布默认均向玩家开放自由增删 DIY 与一键「同时添加到首页 / 个人总览」；
2. **严格尺寸自动过滤**：右键菜单和整理模式拖拽缩放**只呈现并吸附到你实际声明的 `supportedSizes()`**——你没做 `2×2`，玩家就绝不会看到误导性的 `大尺寸 2×2`；
3. **画廊自动分组**：按 `Category` 自动归类并标注尺寸与简介，人眼和 AI 一看就懂怎么接、该放哪。

由于 `Module-Shop` 本体源码仓库已转为私有，第三方附属作者无需、也不应依赖任何主模组内部类。本指南专为外部附属开发者编写，完整覆盖如何在**仅依赖公开 `module-shop-api-neoforge-2.1.2.jar`** 的前提下开发：

1. **首页与个人页模块化小组件**（`HomeWidget` / `HomeWidgets` / `HomeWidgetKit`）
2. **发现首页大卡片活动展位**（`HomeSpotlightApi`）
3. **管理员后台页面与拓展目录曝光**（`AdminExtensions` + `AdminAuthApi`）
4. **独立附属 Gradle 工程模板与服务端安全自检**

---

## 1. 公开 API 边界与双端隔离铁律

主模组在发布时会同时产出两份公开 MIT 制品：

- `module-shop-api-neoforge-2.1.2.jar`：只包含 `cn.autoforged.module_shop.api.**`（不含 `api.internal`）及客户端 UI 适配套件（`V2`、`Draw`、`Text`、`ListTable`、`ItemOverlay`、`ItemNames`、`SkiaTextField`、`ScrollController`、`Button`、`Motion`）。
- `module-shop-api-neoforge-2.1.2-sources.jar`：与上述接口对应的完整 Java 源码与中文 Javadoc，供 IDE 悬停提示与源码跳转。

### 双端隔离（极其重要）

小组件与页面绘制依赖客户端的 AtomLib / Skija 类。**如果专用服务端（Dedicated Server）加载了引用 `Canvas` / `HomeWidget` / `Screen` 的类，会直接抛出 `NoClassDefFoundError` 崩溃。**

正确结构必须将客户端注册隔离在独立的 `Dist.CLIENT` 入口类里：

```java
// 主类（双端安全）：绝不 import Canvas、HomeWidget、HomeWidgetKit、Screen 或任何 api.client.* 类
@Mod("my_shop_addon")
public final class MyAddon {
    public MyAddon(IEventBus bus) {
        // 仅注册网络包、服务端事件、EconomyExtensions 等双端/服务端逻辑
    }
}

// 独立客户端入口类（仅客户端加载）
@EventBusSubscriber(modid = "my_shop_addon", value = Dist.CLIENT)
public final class MyAddonClient {
    @SubscribeEvent
    public static void onClientSetup(FMLClientSetupEvent event) {
        event.enqueueWork(() -> {
            // 在这里注册 HomeWidgets / HomeWidgetKit / HomeSpotlightApi / ShopModules / AdminExtensions
        });
    }
}
```

---

## 2. 首页与个人总览双画布定位 + 声明式自动对接协议（API 1.10.0）

Module-Shop 提供两张定位清晰、互相独立保存玩家自定义布局的小组件画布：

| 画布枚举（`HomeWidget.Surface`） | 页面定位（设计思路） | 默认落位的语义分类（`Category`） | 宽屏网格参考 |
| --- | --- | --- | --- |
| **`Surface.DISCOVERY`**（发现首页） | **全服广场**：“今天有什么好买、有什么活动、全服都在玩什么？” | `MARKET`（市场行情）、`ACTIVITY`（活动玩法）、`UTILITY`（实用工具） | 最多 6 列响应式方格 |
| **`Surface.PERSONAL`**（个人总览） | **个人档案与资产中枢**：“我是谁、我有多少钱和货、我的个人进度/待办是什么？”（内置 3D 身份名片 + 多币种核心资产 + 我的动态与待办） | `PERSONAL`（个人与成长）、`FINANCE`（资产与账务）、`GENERAL`（兼容 1.9 旧附属） | 独立 Bento 画布 |

### 给人类开发者 & AI 的声明式决策表（按需直接照抄）

| 你要开发的小组件类型 | `category(...)` | `surfaces(...)` | `defaultSurfaces(...)` | 推荐 `sizes(...)` |
| --- | --- | --- | --- | --- |
| 全服行情 / 交易类（如股市、拍卖热榜、出货箱） | `Category.MARKET` | 默认全开放（可省） | 自动落 `DISCOVERY`（可省） | 只写实际排了版的尺寸（如 `SMALL, MEDIUM`） |
| 全服活动 / 社交玩法（如盲仓、祈愿、红包） | `Category.ACTIVITY` | 默认全开放（可省） | 自动落 `DISCOVERY`（可省） | `SMALL, MEDIUM`（有丰富明细再加 `LARGE`） |
| 个人成长 / 任务进度（如职业专精、通行证、悬赏） | `Category.PERSONAL` | 默认全开放（可省） | 自动落 `PERSONAL`（可省） | `SMALL, MEDIUM, LARGE` |
| 个人资产 / 账务工具（如独立收支、自定义币种卡） | `Category.FINANCE` | 默认全开放（可省） | 自动落 `PERSONAL`（若不默认占格改用 `.optionalOnly()`） | `SMALL, MEDIUM` |
| 强绑定单画布的专属卡（如仅个人名片） | 对应分类 | `.personalOnly()` 或 `.discoveryOnly()` | 自动锁定同画布 | 按需声明 |

> **关键能力方法速查（`HomeWidgetKit.builder(id)` 链式调用）**：
> - `.category(Category)`：决定画廊分组 + 自动推导默认落位画布；
> - `.description(...)`：一句话用途说明，展示在小组件画廊提示中；
> - `.surfaces(Surface...)` / `.allSurfaces()` / `.discoveryOnly()` / `.personalOnly()`：控制玩家允许把该卡添加到哪些画布（默认全开放）；
> - `.defaultSurfaces(Surface...)` / `.optionalOnly()`：控制首次安装默认落位在哪（`.optionalOnly()` 表示不默认占格，由玩家主动右键添加）；
> - `.sizes(Size...)` + `.defaultSize(Size)` + `.defaultSizeFor(Surface, Size)`：**严格契约**——只声明真正实现了排版的尺寸！宿主右键菜单与拖拽缩放绝对不会暴露未声明的尺寸；
> - `ctx.surface()`：渲染时可读取当前所在画布（`DISCOVERY` / `PERSONAL`），按需微调文案或信息密度。

### 尺寸档位（`HomeWidget.Size`）与自适应准则

- 第三方附属推荐优先适配三档核心尺寸：**`SMALL`（1×1）**、**`MEDIUM`（2×1）**、**`LARGE`（2×2）**；特殊需求也可声明 `TALL`（1×2）、`BANNER`（3×1）、`HERO`（3×2）。
- **只声明真正能优雅排版的尺寸**，并在 `render(canvas, ctx)` 中**始终根据 `ctx.w()`、`ctx.h()`、`ctx.size()` 与 `ctx.pad()` 弹性排版**，切勿假设 `SMALL` 一定是固定像素宽或屏幕三分之一宽。
- **宿主统一液态玻璃 & visionOS 空间玻璃外框**：默认 `hostDrawsCardChrome() == true`，由宿主按当前模式自动切换外壳——壁纸模式绘制 `12u` 同心圆角 Apple WWDC25 液态玻璃卡片，实景透视模式自动切换为 visionOS 内嵌凹槽（`spatialWell`）+ 光标跟随镜面扫光（`spatialHoverLift`），并统一接管整理模式对齐边框、右下角拖拽改尺寸手柄与右键管理菜单。你的小组件只需在透明底上专心画内部内容——**严禁在卡片里自绘不透明纯色底板、满幅插图或顶/底彩色装饰横线**（详见 [ui-design-spec.md](ui-design-spec.md)）。
- **故障隔离**：任何回调抛出异常（含 `LinkageError`）都会被宿主按 60 秒节流记录日志并隔离为单卡异常提示，绝不拖垮商店首页。

---

## 3. 快速上手：用 `HomeWidgetKit` 15 行写出原生质感小组件

`HomeWidgetKit` 是 API 1.9 为第三方附属专门包装的小组件开发套件，内置链式构造器与标准 Apple WWDC25 液态玻璃绘图原语（600 SemiBold 标题 + WCAG AA 双色自适应状态胶囊），无需手写匿名实现类或反复算边框坐标。

### 示例 A：一键响应式指标卡（`metricCard`）

```java
import cn.autoforged.module_shop.api.client.HomeWidget;
import cn.autoforged.module_shop.api.client.HomeWidgetKit;
import cn.autoforged.module_shop.api.client.ShopTheme;
import net.minecraft.network.chat.Component;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;

// 在 MyAddonClient#onClientSetup 的 event.enqueueWork(...) 内调用：
HomeWidgetKit.builder("my_addon_bounty")
        .displayName(() -> Component.translatable("widget.my_addon.bounty"))
        .description(() -> Component.translatable("widget.my_addon.bounty.desc"))
        .category(HomeWidget.Category.PERSONAL) // 自动默认落位个人总览，同时允许玩家自由添进首页
        .sizes(HomeWidget.Size.SMALL, HomeWidget.Size.MEDIUM) // 严格只声明真正做了排版的尺寸
        .defaultSize(HomeWidget.Size.SMALL)
        .defaultSizeFor(HomeWidget.Surface.PERSONAL, HomeWidget.Size.MEDIUM)
        .order(45)
        .visibleWhen(MyAddonClientState::isEnabledOnServer)
        .tooltip(() -> Component.translatable("widget.my_addon.bounty.tip"))
        .openModuleOnClick("my_addon_bounty_page") // 左键直接跳到 ShopModules 注册的页面
        .renderer((canvas, ctx) -> {
            if (!MyAddonClientState.hasSynced()) {
                // 空态/待同步一律用 emptyState，避免中段大片留白
                HomeWidgetKit.emptyState(canvas, ctx,
                        "今日悬赏", "待同步", ShopTheme.text3(),
                        "点击同步今日悬赏", "进入悬赏页拉取最新委托",
                        new ItemStack(Items.EMERALD), ShopTheme.accent());
                return;
            }
            HomeWidgetKit.metricCard(
                    canvas,
                    ctx,
                    Component.translatable("widget.my_addon.bounty").getString(),
                    MyAddonClientState.hasClaimable() ? "可领奖" : "进行中",
                    MyAddonClientState.hasClaimable() ? ShopTheme.green() : ShopTheme.accent(),
                    MyAddonClientState.completed() + " / " + MyAddonClientState.total(),
                    "点击查看今日悬赏明细",
                    new ItemStack(Items.EMERALD),
                    ShopTheme.accent(),
                    MyAddonClientState.progressRatio() // 0.0F ~ 1.0F；传 -1F 则隐藏进度条
            );
        })
        .register();
```

---

## 4. 进阶自定义：多尺寸分档排版与右键快捷菜单

当 `MEDIUM` 和 `LARGE` 需要展示不同信息层级（例如 `SMALL` 显示核心数值、`MEDIUM` 增加横向对比、`LARGE` 展开前 3 项排行列表）时，可以直接实现 `HomeWidget` 或继续配合 `HomeWidgetKit` 的绘制原语。

### 4.1 `HomeWidgetKit` 全部内置绘图原语

| 方法 | 作用 | 返回值 |
| --- | --- | --- |
| `HomeWidgetKit.header(c, ctx, title, badge, badgeColor)` | 绘制顶部眉标行（左标题 + 可选右状态药丸） | 正文建议起始 Y 坐标 |
| `HomeWidgetKit.pill(c, label, color, rightEdgeX, cy)` | 从右边界向左绘制标准状态药丸（自动适配亮暗皮肤透明度） | 药丸实际宽度 |
| `HomeWidgetKit.pillLeft(c, label, color, x, cy)` | 从左边界向右绘制标准状态药丸 | 药丸实际宽度 |
| `HomeWidgetKit.progressBar(c, x, y, w, ratio, fillColor)` | 绘制 4.5px 高 Apple 风格胶囊进度条（另有自定义高度重载） | `void` |
| `HomeWidgetKit.iconBox(c, ctx.items(), stack, x, cy, tint)` | 绘制 16×16 圆角方形真实 MC 物品图标槽 | 水平占位宽度（含 6px 间距） |
| `HomeWidgetKit.metricCard(...)` | 完整响应式指标卡一键渲染 | `void` |
| `HomeWidgetKit.emptyState(...)` | **标准空态 / 待同步卡片一键渲染（API 1.10，防止大片留白）** | `void` |

### 4.2 `HomeWidget.Context` 常用能力速查

| 类别 | 方法 | 说明 |
| --- | --- | --- |
| 布局几何 | `x()`, `y()`, `w()`, `h()`, `size()`, `pad()` | 当前卡片渲染矩形、生效尺寸档位与推荐内边距（默认 `11.0F`） |
| 交互状态 | `mouseX()`, `mouseY()`, `dtMs()`, `hovered()`, `contains(px, py)` | 鼠标坐标、帧间隔与悬停判定 |
| 物品与提示 | `items()`, `textTooltip(Component)` | `ItemOverlay` 真实物品绘制层（可能为 `null` 需判空）与悬停浮窗 |
| 账户快照 | `balance()`, `currencyName()`, `canAdmin()`, `activeCurrency()`, `activeBalance()` | 当前玩家星币/实体币与管理员状态快照 |
| 页面跳转 | `openModule(String moduleId)`, `openScreen(Screen target)` | 跳转至内置页签（`mall`/`daily`/`buyback`/`extensions` 等）或附属页签 |

### 4.3 多尺寸 + 自定义右键菜单示例

```java
HomeWidgetKit.builder("my_addon_season")
        .displayName(() -> Component.translatable("widget.my_addon.season"))
        .sizes(HomeWidget.Size.SMALL, HomeWidget.Size.MEDIUM, HomeWidget.Size.LARGE)
        .defaultSize(HomeWidget.Size.MEDIUM)
        .order(50)
        .openModuleOnClick("my_addon_season_page")
        .menuActions(ctx -> List.of(
                HomeWidget.MenuAction.of(
                        "toggle_notify",
                        Component.translatable("widget.my_addon.toggle_notify"),
                        MyAddonClientState::toggleNotify),
                HomeWidget.MenuAction.of(
                        "open_rewards",
                        Component.translatable("widget.my_addon.open_rewards"),
                        () -> ctx.openModule("my_addon_season_page"))
        ))
        .renderer((c, ctx) -> {
            float ix = ctx.x() + ctx.pad();
            float iw = Math.max(24.0F, ctx.w() - ctx.pad() * 2.0F);
            float top = HomeWidgetKit.header(c, ctx, "赛季通行证", "Lv." + MyAddonClientState.level(), ShopTheme.gold());

            if (ctx.size() == HomeWidget.Size.SMALL) {
                V2.bold(c, MyAddonClientState.xpText(), V2.FS, ShopTheme.text(), ix, top + 14.0F, iw, Text.Align.LEFT);
                HomeWidgetKit.progressBar(c, ix, ctx.y() + ctx.h() - 22.0F, iw, MyAddonClientState.xpRatio(), ShopTheme.accent());
                V2.text(c, "点击领奖", V2.FS_XS, ShopTheme.text3(), ix, ctx.y() + ctx.h() - 11.0F, iw, Text.Align.LEFT);
                return;
            }

            // MEDIUM / LARGE：带物品图标与详情行
            float iconOff = HomeWidgetKit.iconBox(c, ctx.items(), MyAddonClientState.nextRewardIcon(), ix, top + 14.0F, ShopTheme.gold());
            V2.bold(c, "下一级奖励：" + MyAddonClientState.nextRewardName(), V2.FS_S, ShopTheme.text(),
                    ix + iconOff, top + 14.0F, Math.max(20.0F, iw - iconOff), Text.Align.LEFT);
            HomeWidgetKit.progressBar(c, ix, top + 30.0F, iw, MyAddonClientState.xpRatio(), ShopTheme.accent());

            if (ctx.size() == HomeWidget.Size.LARGE) {
                Draw.hairline(c, ix, top + 42.0F, iw, Draw.alpha(ShopTheme.borderDim(), 0.6F));
                V2.text(c, "本周挑战进度：" + MyAddonClientState.weeklySummary(), V2.FS_S, ShopTheme.text2(),
                        ix, top + 58.0F, iw, Text.Align.LEFT);
            }
        })
        .register();
```

> **双模式主题适配提示**：所有颜色必须每帧从 `ShopTheme` 实时读取（`ShopTheme.text()`、`text2()`、`text3()`、`borderDim()`、`accent()`、`green()`、`gold()`、`red()`、`dark()`、`adaptiveAccent(color)`），禁止缓存到静态常量，这样才能无缝跟随浅色 / 深色、自定义壁纸与「实景透视」visionOS 空间玻璃模式实时过渡。

---

## 5. 首页大卡片活动展位（`HomeSpotlightApi`）

发现首页顶部的 Hero 主展位支持第三方附属注册 1~N 个动态活动轮播卡片：

- 当所有注册的提供器都返回 `null` 时，宿主自动回退为内置的每日精选 / 签到活动卡。
- 注册多个非空展位时，宿主每 7 秒自动轮播（鼠标悬停时暂停轮播），并在左下角展示 `1 / N` 指示器。
- **防剧透原则**：请通过 `HomeSpotlightApi.visibleOffers(module, entryIds)` 按目录稳定 `entryId` 集合从玩家本地最新可见快照中解析领衔商品名称与实时价格——被权限锁隐藏、已售罄或尚未翻牌的每日商店商品会被自动过滤。

```java
import cn.autoforged.module_shop.api.client.HomeSpotlightApi;

// 在 MyAddonClient#onClientSetup 的 event.enqueueWork(...) 内注册：
HomeSpotlightApi.register("my_addon:flash_sale", () -> {
    if (!MyAddonClientState.hasActivePromo()) {
        return null; // 返回 null 自动隐藏，宿主平滑回退默认推荐
    }
    var summary = HomeSpotlightApi.visibleOffers("buyback", MyAddonClientState.targetEntryIds()).orElse(null);
    if (summary == null) {
        return null; // 当前玩家视野内无可见合格商品时不展示
    }
    String title = summary.visibleCount() > 1
            ? summary.leadName() + "等" + summary.visibleCount() + "件 · 高价收购"
            : summary.leadName() + " · 高价收购";
    String subtitle = "当前 " + V2.money(summary.leadPrice()) + " " + summary.currencyName()
            + " / 份  ·  剩余 " + MyAddonClientState.remainingText();
    return new HomeSpotlightApi.Slide(title, subtitle, "查看收购", "buyback", 0xFF00866A);
});
```

---

## 6. 管理员后台页面与拓展目录曝光（`AdminExtensions`）

如果你的附属带有运营后台（例如活动编排、规则管理、抽奖池配置），推荐同时注册为内嵌管理页并暴露到「拓展目录」：

```java
// 客户端 FMLClientSetupEvent：
AdminExtensions.registerAdminPage(
        "my_addon_console",
        () -> Component.translatable("gui.my_addon.console_title"),
        MyAddonAdminPage::new);
AdminExtensions.exposeInDirectory("my_addon_console");
```

效果：
- 仅对拥有 OP 2 级权限的管理员在「拓展目录」显示「配置 ›」卡片，同时出现在 `/shop admin` 顶部「选择模块」下拉中。
- 点击前由宿主自动接管管理员密码锁校验。
- 你的页面需要返回拓展目录时，直接调用 `frame.host().openModule("extensions")`。
- **服务端写操作务必二次强鉴权**：
  ```java
  if (!ModuleShopApi.adminAuth().requireUnlockedAdmin(player)) return;
  ```

---

## 7. 独立附属工程模板（开箱即编）

下面是一份经过实战验证的最小 NeoForge 1.21.1 独立附属构建脚手架，只需放入 `libs/module-shop-api-neoforge-2.1.2.jar` 即可独立构建与跑单测：

### `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2G -Dfile.encoding=UTF-8
minecraft_version=1.21.1
neo_version=21.1.248
parchment_minecraft_version=1.21.1
parchment_mappings_version=2024.11.17
mod_id=my_shop_addon
mod_version=1.0.0
module_shop_version=2.1.2
atomlib_version=0.4.0
```

### `build.gradle`

```groovy
plugins {
    id 'java-library'
    id 'net.neoforged.moddev' version '2.0.144'
}

version = mod_version
group = 'com.example.my_shop_addon'
java.toolchain.languageVersion = JavaLanguageVersion.of(21)

neoForge {
    version = project.neo_version
    parchment {
        mappingsVersion = project.parchment_mappings_version
        minecraftVersion = project.parchment_minecraft_version
    }
    mods {
        "${mod_id}" { sourceSet sourceSets.main }
    }
}

repositories {
    mavenCentral()
    // 若使用公开 Maven 引入 API，可加入：
    // maven { url = uri('https://ar-zhe.github.io/module-shop-api/maven') }
}

dependencies {
    compileOnly files("libs/module_shop-${module_shop_version}-api.jar")
    compileOnly files("libs/atomlib-1.21.1-neoforge-${atomlib_version}.jar")
    // Skija 供客户端 Canvas 绘制编译期引用（运行期由 AtomLib 提供，切勿打包进附属 jar）
    compileOnly 'io.github.humbleui:skija-shared:0.116.4'

    testImplementation files("libs/module_shop-${module_shop_version}-api.jar")
    testImplementation 'org.junit.jupiter:junit-jupiter:5.10.2'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher:1.10.2'
    testCompileOnly files(sourceSets.main.compileClasspath)
}

tasks.named('test', Test).configure {
    useJUnitPlatform()
    classpath += sourceSets.main.runtimeClasspath
}
```

### `src/main/resources/META-INF/neoforge.mods.toml`

```toml
modLoader="javafml"
loaderVersion="[1,)"
license="MIT"

[[mods]]
modId="my_shop_addon"
version="1.0.0"
displayName="My Shop Addon"

[[dependencies.my_shop_addon]]
    modId="neoforge"
    type="required"
    versionRange="[21.1,21.2)"
    ordering="NONE"
    side="BOTH"

[[dependencies.my_shop_addon]]
    modId="minecraft"
    type="required"
    versionRange="[1.21.1]"
    ordering="NONE"
    side="BOTH"

[[dependencies.my_shop_addon]]
    modId="module_shop"
    type="required"
    versionRange="[2.1.2,)"
    ordering="AFTER"
    side="BOTH"

[[dependencies.my_shop_addon]]
    modId="atomlib"
    type="required"
    versionRange="[0.4.0,)"
    ordering="AFTER"
    side="CLIENT"
```

---

## 8. 发布前自检清单

1. **专用服务端安全检查**：用单测读主类 `.class` 字节码，确认不含 `humbleui/skija` 或客户端页面类名，避免开服崩溃。
2. **双主题与实景透视对比度**：在浅色、深色液态玻璃壁纸以及「实景透视」实时背景中各看一遍；彩色文字一律用 `ShopTheme.adaptiveAccent(color)`，状态胶囊用 `HomeWidgetKit.pill(...)` 或 `V2.tag(...)`，暗色实心浅亮色徽标（如 `#34D399`、`#FBBF24`）上的文字使用深墨色而不是纯白。
3. **窄窗与三档尺寸**：在 `1920×1080 GUI 4` 与 `854×480 GUI 2` 下测试声明的全部 `Size`，确保文字不越出 `ctx.x() + ctx.w()` 边界。
4. **退出世界清理状态**：监听 `ClientPlayerNetworkEvent.LoggingOut`，清空客户端缓存快照，防止切服后串显上一台服务器的数据。
5. **只编译公开 API**：严禁把 `Module-Shop` 主包放进 `compileOnly`，始终对 `module-shop-api-neoforge-2.1.2.jar` 编译。
