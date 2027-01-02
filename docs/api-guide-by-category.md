# Module-Shop API 分类型调用指南（v2.1.2 / 2.1.3 · API 1.10.0）

> 适用版本：**Module-Shop 2.1.2 / 2.1.3** · 公共 MIT API：**1.10.0**（2.1.3 与 2.1.2 公共 API 字节码 100% 一致，编译期统一依赖 Maven `2.1.2`；运行期请使用 `ApiVersion.atLeast(1, 10)` 检测，`1.x` 主版本内保持 100% 二进制与源码向后兼容）
> 许可边界：主模组本体为 All Rights Reserved；公共 API 组件（`cn.autoforged.module_shop.api.**`，不含 `api.internal`）及随 API 分发的 UI 适配套件与本文档均按 **MIT License** 开放，第三方附属可自由选择许可证。

---

## 一、快速接入与四端版本矩阵

### 1.1 四平台对齐清单

| 平台 | Minecraft | 加载器版本 | AtomLib（仅客户端 UI 需要） | 公共 API 版本 | API JAR 文件名 |
| --- | --- | --- | --- | --- | --- |
| NeoForge 1.21.1 | `1.21.1` | NeoForge `21.1.248` | `0.4.0+` | `1.10.0` | `module_shop-2.1.2-neoforge-1.21.1-api.jar` |
| Forge 1.20.1 | `1.20.1` | Forge `47.4.9` | `0.4.0+` | `1.10.0` | `module_shop-2.1.2-forge-1.20.1-api.jar` |
| NeoForge 26.3 | `26.3` | NeoForge `26.3.0.119` | `0.10.0-hotfix+` | `1.10.0` | `module_shop-2.1.2-neoforge-26.3-api.jar` |
| Fabric 26.3 | `26.3` | Fabric Loader `0.20.1` / API `0.170.0+26.3` | `>=0.10.0-hotfix` | `1.10.0` | `module_shop-2.1.2-fabric-26.3-api.jar` |

- 统一 `mod_id`：`module_shop`
- 统一 `group`：`cn.autoforged.module_shop`
- 纯服务端附属（只调经济、邮件、发奖、目录、事件或经济钩子）**无需**引入 AtomLib；仅在编写小组件、侧栏页签或管理内嵌页等客户端 UI 时引入 AtomLib 与 Skija 编译依赖。

### 1.2 获取并引入 API 制品

#### 方式 A：通过公开静态 Maven 引入（推荐）

```groovy
repositories {
    mavenCentral()
    maven {
        url = uri('https://ar-zhe.github.io/module-shop-api/maven')
    }
}

dependencies {
    // 按实际 Minecraft / 加载器版本四选一（同时提供 :sources 源码 Javadoc 包）
    compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge:2.1.2'              // 1.21.1 / NeoForge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-forge:2.1.2'              // 1.20.1 / Forge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge-26.3:2.1.2'      // 26.3 / NeoForge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-fabric-26.3:2.1.2'        // 26.3 / Fabric

    // 若包含客户端界面 / 小组件 / 管理内嵌页，补充以下两项编译期依赖（切勿打包进成品 jar）：
    compileOnly files('libs/atomlib-1.21.1-neoforge-0.4.0.jar')
    compileOnly 'io.github.humbleui:skija-shared:0.116.4'
}
```

#### 方式 B：本地 `libs/` 引入 API JAR + 源码 Javadoc 包

从本仓库 GitHub Releases（[v2.1.2](https://github.com/Ar-Zhe/module-shop-api/releases/tag/v2.1.2)）或 [chatmiao.cn 在线企划页](https://chatmiao.cn/projects/module-shop-api) 下载对应平台 API JAR 放入 `libs/`：

```groovy
dependencies {
    compileOnly files('libs/module-shop-api-neoforge-2.1.2.jar')
    testImplementation files('libs/module-shop-api-neoforge-2.1.2.jar')
}
```

### 1.3 加载器依赖声明（NeoForge 1.21.1 示例）

`src/main/resources/META-INF/neoforge.mods.toml`：

```toml
[[dependencies.my_shop_addon]]
    modId="module_shop"
    type="required"
    versionRange="[2.1.2,)"
    ordering="AFTER"
    side="BOTH"

# 仅在附属含客户端 UI / 小组件时声明
[[dependencies.my_shop_addon]]
    modId="atomlib"
    type="required"
    versionRange="[0.4.0,)"
    ordering="AFTER"
    side="CLIENT"
```

### 1.4 公开制品白名单与双端隔离铁律

`-api.jar` 仅包含以下公开内容，**严禁**依赖主模组闭源内部类（如 `ShopManager`、`ShopSavedData`、`SkiaDialog`、`LiquidGlass`、`UITheme`、`BatchBar` 等）：

- `cn.autoforged.module_shop.api.**`（排除 `api.internal.**`；完整源码在 `-api-sources.jar` 中）
- 随 API 分发的客户端 UI 适配套件（仅字节码打入 `-api.jar`）：`V2`、`ListTable`、`Draw`、`Text`、`StyledText`、`SkiaFrame`、`ItemOverlay`、`ItemNames`、`AtomUi`、`UiComponent`、`Button`、`SkiaTextField`、`ScrollController`、`Motion`（26.3 双端额外含 `UiRenderMode`）。

**双端隔离（专用服防崩）**：`@Mod` 主类与所有服务端类**严禁 `import` 任何 `api.client.*`、`io.github.humbleui.skija.*` 或 `Screen` 类**，所有客户端注册必须隔离在独立客户端类中：

```java
@Mod("my_shop_addon")
public final class MyAddon {
    public MyAddon(IEventBus bus) {
        // 仅做服务端事件、网络包与 EconomyExtensions / ShopAccessRegistry 注册
    }
}

@EventBusSubscriber(modid = "my_shop_addon", value = Dist.CLIENT)
public final class MyAddonClient {
    @SubscribeEvent
    public static void onClientSetup(FMLClientSetupEvent event) {
        event.enqueueWork(() -> {
            // 在此注册 HomeWidgets / HomeSpotlightApi / ShopModules / AdminExtensions
        });
    }
}
```

### 1.5 运行期版本校验与三条硬规则

切勿直接读取编译期常量 `ApiVersion.API_VERSION` 做兼容判断（`javac` 会将其内联进附属字节码），一律用运行期方法：

```java
if (!ApiVersion.atLeast(1, 10)) {
    throw new IllegalStateException("需要 Module-Shop API 1.10.0+，当前：" + ApiVersion.describe());
}
```

| 规则 | 要求 |
| --- | --- |
| **服务端主线程** | 所有写操作与受控调库必须在服务端主线程调用（`ModuleShopApi.onServerThread(server)`），否则返回 `WRONG_THREAD` 或 `-1`。异步线程需通过 `server.execute(...)` 切回主线程。 |
| **只看 `ApiResult` 判成败** | 业务分支一律判断 `result.isOk()` 与 `result.code()`，严禁解析 `result.message()` 文本。 |
| **发奖必须幂等** | 任务、签到、活动发奖一律走 `RewardApi.grantOnce(...)` 并使用跨重启稳定的 `requestId`。 |

---

## 二、星币与多币种经济（Economy / Currency / History）

核心入口：`ModuleShopApi.economy()`（`EconomyApi`）与 `ModuleShopApi.history()`（`HistoryApi`），所在包 `cn.autoforged.module_shop.api` / `api.view`。

### 2.1 虚拟星币与多币种读写接口（`EconomyApi`）

| 方法签名 | 行为与约束 |
| --- | --- |
| `long balance(UUID target)` | 查虚拟星币余额；支持离线，无账户返回 `0` |
| `BalanceView balanceView(UUID target)` | 返回 `(balance, maxBalance, currencyName)`；无账户返回 `null`；`unlimited()` 表示 `maxBalance <= 0` |
| `long maxBalance()` | 余额上限；`0` 表示不限 |
| `ApiResult<Long> add(UUID target, long amount, String reason)` | 增加虚拟星币；超上限部分自动转金钱邮件，成功 `value()` 为实际直接入账金额（可能小于 `amount`） |
| `ApiResult<Long> take(UUID target, long amount, String reason)` | 扣除虚拟星币；余额不足整笔失败返回 `INSUFFICIENT_FUNDS`，不会扣成 `0` |
| `String currencyName()` | 当前服务器自定义虚拟货币名称（默认 `"Star Coins"`） |
| `boolean isPhysicalCurrencyEnabled()` | 是否启用实体货币模式 |
| `List<CurrencyTierView> physicalTiers(UUID target)` | 查询全部实体货币面额档位；在线时附带背包持有量 `ownedCount`，离线为 `0` |
| `CurrencyUnit activeCurrency()` | 返回服务器当前配置给附属使用的默认活跃货币（实体币档位或虚拟星币） |
| `CurrencyUnit resolveCurrency(String tierKeyOrEmpty)` | 传入 `null` / `""` / `"star"` 严格返回虚拟星币；传入实体 `tierKey` 查对应档位，缺失回退第 0 档或虚拟星币 |
| `long balance(UUID target, CurrencyUnit unit)` / `balanceActive(UUID target)` | 按指定币种或活跃币种查询余额；实体币仅统计在线玩家背包链内可精确支付的最大枚数，离线返回 `0` |
| `ApiResult<Long> add(UUID target, CurrencyUnit unit, long amount, String reason)` / `addActive(...)` | 按币种发款：虚拟币溢出转金钱邮件；实体币在线发背包（超堆叠自动高阶压箱），满包或离线自动转物品邮件 |
| `ApiResult<Long> take(UUID target, CurrencyUnit unit, long amount, String reason)` / `takeActive(...)` | 按币种扣款：实体币要求玩家在线，不足或无法找零整笔失败 |

> 不开放 `setBalance` 接口，防止多附属互相覆盖余额；所有余额变动均须通过增量 `add` / `take` 记账。

### 2.2 账单流水接口（`HistoryApi`）

| 方法签名 | 行为与约束 |
| --- | --- |
| `List<TransactionInfo> history(UUID target, int limit)` | 只读查询近期流水（新记录在前；服务端每人保留上限由 `transactionHistorySize` 控制，默认 50） |
| `ApiResult<Void> record(UUID target, String type, String counterParty, long amount, String note)` | **只写账单不动余额**：`amount` 正数为收入、负数为支出，用于附属记录自定义经济事件 |

### 2.3 核心数据模型（`api.view`）

- `BalanceView(long balance, long maxBalance, String currencyName)`
- `CurrencyUnit(boolean physical, String tierKey, String displayName, long unitValue, ItemStack icon)`，提供工厂 `CurrencyUnit.star(displayName)` 与 `CurrencyUnit.physical(tierKey, displayName, unitValue, icon)`
- `CurrencyTierView(String tierKey, String label, String itemId, long value, int stepRatio, ItemStack icon, int ownedCount)`
- `TransactionInfo(long time, String type, String counterParty, long amount, long balanceAfter, String note)`

### 2.4 调用示例：自适应服务器活跃货币收发款并记账

```java
EconomyApi eco = ModuleShopApi.economy();
CurrencyUnit unit = eco.activeCurrency();

ApiResult<Long> debit = eco.takeActive(playerId, 200L, "盲仓入场费");
if (!debit.isOk()) {
    if (debit.code() == ApiErrorCode.INSUFFICIENT_FUNDS) {
        player.sendSystemMessage(Component.literal(unit.displayName() + " 不足"));
    } else if (debit.code() == ApiErrorCode.PLAYER_OFFLINE) {
        // 实体货币模式扣款要求玩家在线
    }
    return;
}

ApiResult<Long> payout = eco.addActive(playerId, 500L, "盲仓中奖");
if (payout.isOk()) {
    ModuleShopApi.history().record(playerId, "blind_vault", "遗迹盲仓", 500L, "开出稀有仓奖励");
}
```

---

## 三、邮件、物品投递与幂等发奖（Mail / ItemDelivery / Reward）

核心入口：`ModuleShopApi.mail()`、`ModuleShopApi.items()`、`ModuleShopApi.reward()`，全部要求服务端主线程调用。

### 3.1 邮件系统（`MailApi`）

仅提供发送与只读状态查询，禁止外部删除或篡改玩家邮箱内容：

| 方法签名 | 返回与说明 |
| --- | --- |
| `ApiResult<String> sendItemMail(UUID target, String title, String body, List<ItemStack> items)` | 发送物品邮件；成功 `value()` 返回新邮件 `mailId` |
| `ApiResult<String> sendMoneyMail(UUID target, long amount, String title, String body)` | 发送星币邮件；成功 `value()` 返回 `mailId` |
| `List<MailInfo> mailbox(UUID target)` | 邮箱只读快照（按时间倒序） |
| `int unclaimed(UUID target)` | 未领取邮件数 |

`MailInfo` 字段：`(String mailId, String title, String sender, long money, List<ItemStack> items, boolean claimed, boolean viewed, long sentAt, long expireAt)`，辅助方法 `pending()` 表示 `!claimed && (money > 0 || !items.isEmpty())`。

### 3.2 安全物品投递（`ItemDeliveryApi`）

| 方法签名 | 行为 |
| --- | --- |
| `ApiResult<Void> give(UUID target, ItemStack stack)` | 在线优先入背包；背包已满自动转邮件；玩家离线直接发邮件，绝不静默丢物 |
| `ApiResult<Void> giveAll(UUID target, List<ItemStack> stacks)` | 批量投递，溢出或离线部分最多合并为一封邮件 |

### 3.3 幂等发奖（`RewardApi`）

同一 `(target, requestId)` 持久去重，跨服重启依然有效；重复请求返回 `ApiErrorCode.DUPLICATE_REQUEST`：

| 方法签名 | 行为 |
| --- | --- |
| `ApiResult<Void> grantOnce(UUID target, String requestId, List<ItemStack> items, long money, String reason)` | 发放物品 + 虚拟星币并附说明邮件；`requestId` 不可为空，`money` 可为 `0`，`items` 可为空列表 |
| `ApiResult<Void> grantOnce(UUID target, String requestId, List<ItemStack> items, CurrencyUnit unit, long money, String reason)` | 指定币种幂等发奖（与虚拟币版共用同一 `requestId` 去重表） |
| `ApiResult<Void> grantOnceActive(UUID target, String requestId, List<ItemStack> items, long money, String reason)` | 自动按服务器活跃货币幂等发奖 |

### 3.4 调用示例：任务幂等发奖与离线邮件

```java
// 1. 幂等发奖：建议 key 包含「模组ID + 周期 + 业务ID」
String reqId = "my_quest:daily:" + LocalDate.now() + ":" + questId;
ApiResult<Void> grant = ModuleShopApi.reward().grantOnceActive(
        playerId,
        reqId,
        List.of(new ItemStack(Items.DIAMOND, 3)),
        150L,
        "完成每日委托：" + questId
);
if (!grant.isOk() && grant.code() != ApiErrorCode.DUPLICATE_REQUEST) {
    // 仅处理真实失败（如 MAILBOX_FULL / WRONG_THREAD）；DUPLICATE_REQUEST 视为已发完，严禁换 key 重试
}

// 2. 单独发送离线补偿邮件
ModuleShopApi.mail().sendItemMail(
        playerId,
        "赛季结算奖励",
        "你在本赛季排行榜位列前十，请及时领取附件。",
        List.of(new ItemStack(Items.NETHERITE_INGOT, 2))
);

// 3. 安全发放战利品（满包自动进邮箱）
ModuleShopApi.items().giveAll(playerId, lootDrops);
```

---

## 四、首页与个人页小组件（HomeWidget / HomeWidgetKit / HomeSpotlight）

> **仅客户端（`Dist.CLIENT`）调用**。所在包：`cn.autoforged.module_shop.api.client`。

### 4.1 双画布定位与声明式自动对接协议（API 1.10.0）

Module-Shop 提供两张独立保存玩家 DIY 布局的小组件画布（`HomeWidget.Surface`）。第三方附属只需在注册时声明**语义分类、允许画布、默认落位画布、真实支持的尺寸与一句话简介**，宿主即全自动完成智能默认落位、画廊分组、右键尺寸严格过滤以及跨画布一键投放：

| 画布枚举（`HomeWidget.Surface`） | 页面定位 | 自动落位的 `HomeWidget.Category` |
| --- | --- | --- |
| `Surface.DISCOVERY`（发现首页） | 全服广场：今天有什么好买、全服活动与实时行情 | `MARKET`（市场行情）、`ACTIVITY`（活动玩法）、`UTILITY`（实用工具） |
| `Surface.PERSONAL`（个人总览） | 个人档案与资产中枢：个人进度、职业成长与私有账务 | `PERSONAL`（个人与成长）、`FINANCE`（资产与账务）、`GENERAL`（兼容旧版默认） |

#### 声明式配置速查表

| 小组件业务类型 | `category(...)` | `surfaces(...)` | `defaultSurfaces(...)` | 推荐 `sizes(...)` |
| --- | --- | --- | --- | --- |
| 全服行情 / 交易（股市、拍卖热榜、出货箱） | `Category.MARKET` | 默认全开放（可省） | 自动落 `DISCOVERY` | 只写真正排了版的尺寸，如 `SMALL, MEDIUM` |
| 全服活动 / 社交（盲仓、祈愿、红包） | `Category.ACTIVITY` | 默认全开放（可省） | 自动落 `DISCOVERY` | `SMALL, MEDIUM`（有明细再加 `LARGE`） |
| 个人成长 / 进度（职业、通行证、每日悬赏） | `Category.PERSONAL` | 默认全开放（可省） | 自动落 `PERSONAL` | `SMALL, MEDIUM, LARGE` |
| 个人资产 / 账务（独立账本、专有币种卡） | `Category.FINANCE` | 默认全开放（可省） | 自动落 `PERSONAL`（不想默认占格改 `.optionalOnly()`） | `SMALL, MEDIUM` |
| 强绑定单画布的专属卡片 | 对应分类 | `.personalOnly()` 或 `.discoveryOnly()` | 锁定同画布 | 按需声明 |

> **严格尺寸契约**：只声明你实际实现了排版的 `HomeWidget.Size`。宿主右键菜单与整理模式拖拽缩放**绝不会**暴露未声明的尺寸。

### 4.2 尺寸档位（`HomeWidget.Size`）与上下文（`HomeWidget.Context`）

- 全部 8 档枚举：`SMALL` (1×1)、`MEDIUM` (2×1)、`LARGE` (2×2)、`TALL` (1×2)、`PORTRAIT` (1×3)、`WIDE_TALL` (2×3)、`BANNER` (3×1)、`HERO` (3×2)。第三方优先适配 `SMALL` / `MEDIUM` / `LARGE`，所有布局一律基于 `ctx.x() / y() / w() / h() / pad()` 弹性计算。
- `HomeWidget.Context` 常用方法：
  - 几何：`x()`, `y()`, `w()`, `h()`, `size()`, `surface()`, `pad()`（默认 `11.0F`）
  - 交互：`mouseX()`, `mouseY()`, `dtMs()`, `hovered()`, `contains(px, py)`, `textTooltip(Component)`
  - 账户与物品：`balance()`, `currencyName()`, `canAdmin()`, `physicalCurrencyEnabled()`, `physicalTiers()`, `activeCurrency()`, `activeBalance()`, `items()`（可能为 `null` 需判空）
  - 跳转：`openModule(String moduleId)`（内置模块键含 `"home"` / `"personal"` / `"extensions"` / `"mall"` / `"daily"` / `"buyback"` 及任意 `ShopModules` 注册 ID）、`openScreen(Screen target)`

### 4.3 `HomeWidgetKit` 链式构造器与绘图原语

`HomeWidgetKit.builder(id)` 推荐替代手写 `HomeWidget` 实现（`id` 须匹配 `[a-z0-9_]{1,48}`，同 `id` 重复注册会覆盖旧实例，返回 `AutoCloseable` 注销句柄）：

- **链式配置**：`displayName`、`description`、`category`、`surfaces` / `discoveryOnly` / `personalOnly` / `allSurfaces`、`defaultSurfaces` / `optionalOnly`、`sizes`、`defaultSize`、`defaultSizeFor(Surface, Size)`、`defaultEnabled`、`hostChrome`（保持默认 `true` 让宿主自动切换液态玻璃/visionOS 外壳）、`order`、`visibleWhen`、`tooltip`、`onClick` / `openModuleOnClick`、`menuActions`、`renderer`、`register()`。
- **内置原语**：

| 方法 | 作用 | 返回值 |
| --- | --- | --- |
| `HomeWidgetKit.header(c, ctx, title, badge, badgeColor)` | 绘制顶行 600 SemiBold 标题 + 右侧状态药丸 | 正文建议起始 `Y`（`ctx.y() + 24.5F`） |
| `HomeWidgetKit.pill(c, label, accentColor, rightEdgeX, cy)` | 右对齐自适应状态药丸 | 药丸宽度 |
| `HomeWidgetKit.pillLeft(c, label, accentColor, x, cy)` | 左对齐自适应状态药丸 | 药丸宽度 |
| `HomeWidgetKit.progressBar(c, x, y, w, ratio, fillColor)` | `4.5px` 高胶囊进度条（另有指定高度 `h` 重载） | `void` |
| `HomeWidgetKit.iconBox(c, ctx.items(), stack, x, cy, tintColor)` | `16×16` 圆角槽 + `12px` 真实物品图标 | 水平占位（`22.0F` 或 `0`） |
| `HomeWidgetKit.metricCard(...)` | 一键响应式指标卡（`progressRatio < 0` 隐藏进度条） | `void` |
| `HomeWidgetKit.emptyState(...)` | 标准空态/待同步卡片，防止中段大片留白（API 1.10） | `void` |

### 4.4 示例 A：15 行响应式指标卡 + 空态处理

```java
HomeWidgetKit.builder("my_addon_bounty")
        .displayName(() -> Component.translatable("widget.my_addon.bounty"))
        .description(() -> Component.translatable("widget.my_addon.bounty.desc"))
        .category(HomeWidget.Category.PERSONAL)
        .sizes(HomeWidget.Size.SMALL, HomeWidget.Size.MEDIUM)
        .defaultSize(HomeWidget.Size.SMALL)
        .defaultSizeFor(HomeWidget.Surface.PERSONAL, HomeWidget.Size.MEDIUM)
        .order(45)
        .visibleWhen(MyAddonClientState::isEnabledOnServer)
        .openModuleOnClick("my_addon_bounty_page")
        .renderer((canvas, ctx) -> {
            if (!MyAddonClientState.hasSynced()) {
                HomeWidgetKit.emptyState(canvas, ctx,
                        "今日悬赏", "待同步", ShopTheme.text3(),
                        "点击同步悬赏", "打开悬赏页获取最新委托",
                        new ItemStack(Items.EMERALD), ShopTheme.accent());
                return;
            }
            HomeWidgetKit.metricCard(
                    canvas, ctx,
                    "今日悬赏",
                    MyAddonClientState.hasClaimable() ? "可领奖" : "进行中",
                    MyAddonClientState.hasClaimable() ? ShopTheme.green() : ShopTheme.accent(),
                    MyAddonClientState.completed() + " / " + MyAddonClientState.total(),
                    "点击查看委托明细",
                    new ItemStack(Items.EMERALD),
                    ShopTheme.accent(),
                    MyAddonClientState.progressRatio()
            );
        })
        .register();
```

### 4.5 示例 B：多尺寸分档排版 + 自定义右键菜单

```java
HomeWidgetKit.builder("my_addon_season")
        .displayName(() -> Component.translatable("widget.my_addon.season"))
        .description(() -> Component.literal("查看赛季等级与本周挑战进度"))
        .category(HomeWidget.Category.PERSONAL)
        .sizes(HomeWidget.Size.SMALL, HomeWidget.Size.MEDIUM, HomeWidget.Size.LARGE)
        .defaultSize(HomeWidget.Size.MEDIUM)
        .order(50)
        .openModuleOnClick("my_addon_season_page")
        .menuActions(ctx -> List.of(
                HomeWidget.MenuAction.of("toggle_notify", Component.literal("切换升级提醒"), MyAddonClientState::toggleNotify),
                HomeWidget.MenuAction.of("open_rewards", Component.literal("打开奖励页"), () -> ctx.openModule("my_addon_season_page"))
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

            float iconOff = HomeWidgetKit.iconBox(c, ctx.items(), MyAddonClientState.nextRewardIcon(), ix, top + 14.0F, ShopTheme.gold());
            V2.bold(c, "下一级：" + MyAddonClientState.nextRewardName(), V2.FS_S, ShopTheme.text(),
                    ix + iconOff, top + 14.0F, Math.max(20.0F, iw - iconOff), Text.Align.LEFT);
            HomeWidgetKit.progressBar(c, ix, top + 30.0F, iw, MyAddonClientState.xpRatio(), ShopTheme.accent());

            if (ctx.size() == HomeWidget.Size.LARGE) {
                Draw.hairline(c, ix, top + 42.0F, iw, Draw.alpha(ShopTheme.borderDim(), 0.6F));
                V2.text(c, "本周挑战：" + MyAddonClientState.weeklySummary(), V2.FS_S, ShopTheme.text2(),
                        ix, top + 58.0F, iw, Text.Align.LEFT);
            }
        })
        .register();
```

### 4.6 发现首页大卡片活动展位（`HomeSpotlightApi`）

用于向发现首页顶部 Hero 展位注册轮播活动卡；多个非空展位自动 7 秒轮播（悬停暂停），所有提供器均返回 `null` 时宿主平滑回退默认推荐卡：

- `AutoCloseable HomeSpotlightApi.register(String id, Supplier<Slide> provider)`（`id` 不可空白或重复）
- `record Slide(String title, String subtitle, String action, String module, int accent)`（任一字符串不可空白）
- 防剧透查询：`Optional<VisibleSummary> visibleOffers(String module, Set<String> entryIds)`（自动过滤权限隐藏、售罄与未翻牌每日商品），`VisibleSummary(leadName, leadPrice, visibleCount, currencyName)`

```java
HomeSpotlightApi.register("my_addon:flash_sale", () -> {
    if (!MyAddonClientState.hasActivePromo()) return null;
    var summary = HomeSpotlightApi.visibleOffers("buyback", MyAddonClientState.targetEntryIds()).orElse(null);
    if (summary == null) return null;

    String title = summary.visibleCount() > 1
            ? summary.leadName() + "等" + summary.visibleCount() + "件 · 高价收购"
            : summary.leadName() + " · 高价收购";
    String subtitle = "当前 " + V2.money(summary.leadPrice()) + " " + summary.currencyName()
            + " / 份 · 剩余 " + MyAddonClientState.remainingText();
    return new HomeSpotlightApi.Slide(title, subtitle, "查看收购", "buyback", 0xFF00866A);
});
```

> 所有 `HomeWidgets` 与 `HomeSpotlightApi` 回调均带故障隔离（异常含 `LinkageError` 按 60 秒节流记录），单张卡片异常不会拖垮首页。

---

## 五、商店交易、每日签到与活动日程（Shop / Daily）

核心入口：`ModuleShopApi.shop()`（`ShopApi`）与 `ModuleShopApi.daily()`（`DailyApi`）。

### 5.1 交易执行与市场查询（`ShopApi`）

查询建议在服务端主线程调用；所有交易执行方法**必须**在服务端主线程，且 `buyDaily` / `buyMall` / `sellBuyback` / `bid` 要求玩家在线：

| 方法签名 | 说明与约束 |
| --- | --- |
| `List<ShopItemView> dailyShop(UUID playerId)` | 今日每日商店列表（含个人剩余限购） |
| `List<ShopItemView> mall()` | 常驻购物城列表（全服共享库存） |
| `List<ShopItemView> buyback(UUID playerId)` | 今日每日收购列表（含个人剩余额度） |
| `ApiResult<Void> buyDaily(UUID playerId, int index, int count, long expectedPrice)` | 购买每日商品；单价与 `expectedPrice` 不一致返回 `PRICE_CHANGED`（传 `-1` 跳过校验，不推荐） |
| `ApiResult<Void> buyMall(UUID playerId, int index, int count, long expectedPrice)` | 购买购物城商品；价格复核语义同 `buyDaily` |
| `ApiResult<Void> sellBuyback(UUID playerId, int index, int count)` | 向每日收购出售背包内物品 |
| `List<AuctionView> auctions()` | 拍卖行只读快照 |
| `ApiResult<Void> bid(UUID playerId, long auctionId, long amount)` | 拍卖出价（须高于当前价与起拍价） |
| `ApiResult<String> createDemand(UUID playerId, List<ItemStack> wanted, long rewardMoney)` | 创建求购单并返回 `demandId`：托管金币并收走玩家副手物品作为悬赏物；`wanted` 最多 12 条、每条 `1~64`；`rewardMoney` 含手续费（`0` 表示只以物换物） |
| `ApiResult<Void> cancelDemand(UUID playerId, String demandId)` | 撤销求购并退回托管货币与悬赏物 |
| `ApiResult<Void> stallList(UUID playerId, int stallIndex, int slot, int count, long price)` | 玩家摊位上架：`slot` 范围 `0~40`（快捷栏与主背包），`count` 范围 `1~64` |

`ShopItemView` 提供 `id()`（临时位置 ID）、`entryId()`（稳定持久化 ID）、`stack()`（只读）、`price()`、`stock()`、`unlimited()`、`available()`。

### 5.2 签到与活动日程只读查询（`DailyApi`）

不开放伪造签到或重复领奖，仅用于附属联动读取：

| 方法签名 | 返回模型 |
| --- | --- |
| `SignInView signIn(UUID target)` | `(signedToday, streak, bestStreak, lastSignDay, baseDailyMoney)`，无账户返回 `null` |
| `boolean canSignToday(UUID target)` | 已签过或签到功能关闭均返回 `false` |
| `List<ActivityView> activities()` | 按日期升序的未来活动列表：`(day, title, note, money, rewardCount, hour)`；`day` 为 epochDay，`hour = -1` 表示全天可领 |

```java
List<ShopItemView> mallItems = ModuleShopApi.shop().mall();
if (!mallItems.isEmpty()) {
    ShopItemView first = mallItems.get(0);
    ApiResult<Void> buy = ModuleShopApi.shop().buyMall(player.getUUID(), 0, 1, first.price());
    if (buy.code() == ApiErrorCode.PRICE_CHANGED) {
        // 报价已变动，重新拉取 mall() 刷新价格后再确认
    }
}
```

---

## 六、商品目录、双正交身份与访问控制（Catalog / Identity / Access / Eligibility）

### 6.1 稳定商品目录与自定义分类（`ShopCatalogApi`）

通过 `ModuleShopApi.catalog()` 获取，仅限服务端主线程调用，返回**管理视角全量**（不过滤访问权限）：

| 方法签名 | 说明 |
| --- | --- |
| `List<CatalogEntryView> entries(ShopScope scope)` | 读取 `MALL` / `DAILY_SHOP` / `DAILY_BUYBACK` 全量商品池 |
| `Optional<CatalogEntryView> find(ShopScope scope, String entryId)` | 按稳定 `entryId` 精确查找（跨重排与改价不变，长期配置一律存 `entryId`） |
| `Map<String, String> categories(ShopScope scope)` | 读取自定义分类映射（`categoryId -> displayName`）；未配置返回空表 |
| `Set<String> entryCategoryIds(ShopScope scope, String entryId)` | 查询商品所属自定义分类 ID 集合 |
| `void invalidatePlayerView(UUID playerId)` | 同 tick 合并，在 tick 末静默向该玩家重推最新商店快照 |
| `void invalidateAllViews()` | 同 tick 合并，静默重推全部在线玩家快照 |

`CatalogEntryView` 字段：`(scope, entryId, stack, price, stock, unlimited, maxStock, bundleCount, permanentLimit)`，其中 `stack()` 始终返回防御性副本，`price` 为整份打包价。

### 6.2 双正交身份：`EntryKey` 与 `BlueprintKey`（`api.identity`）

- **`EntryKey(String scope, String entryId)`**：绑定到某个具体市场条目的单品级键，编码格式 `scope|entryId`（`ShopScopes` 定义 `mall` / `daily_shop` / `daily_buyback` / `auction` / `stall` / `demand` / `exchange` / `shipping` / `mail`）。未分配或未翻牌条目保持 `!isValid()`，严禁用列表下标替代。
- **`BlueprintKey(String provider, String fingerprint)`**：跨市场识别“同款商品”的蓝图级键，编码格式 `provider:fingerprint`。
- **`BlueprintFingerprintRegistry`**：支持附属注册自定义 `BlueprintExtractor` 提取模组物品特征（如自定义耐久/品质 NBT）。
  > **优先级注意**：`BlueprintExtractor.priority()` 为**降序**（数值越大越先执行），与 `api.eco` 的升序相反；全部未命中时由内置 `"builtin_identity"` 基于物品 ID + `CUSTOM_MODEL_DATA` + 规范化 `CUSTOM_DATA` 的 SHA-256 兜底。

### 6.3 条件解锁与隐藏策略（`ShopAccessPolicy` / `ShopAccessRegistry`）

服务端通过 `ShopAccessRegistry.register(policy)` 挂接商品可见性与解锁规则：

- 返回值 `AccessDecision`：`AccessDecision.ALLOW`、`AccessDecision.locked(Component reason)`、`AccessDecision.hidden()`。
- 多策略合成顺序：**`HIDDEN > LOCKED > ALLOW`**（遇首个 `HIDDEN` 立即短路；异常或返回 `null` 按 fail-open 放行）。
- `evaluate(player, scope, entryId, stack, authoritative)` 中：`authoritative == false` 用于列表快照构建（可读缓存）；`true` 为交易终审（必须读权威状态）。
- `playerViewFingerprint(player, scope)` 在影响结果的玩家条件变化时返回不同 `long`，通知宿主自动失效视图缓存。

```java
ShopAccessRegistry.register(new ShopAccessPolicy() {
    @Override
    public AccessDecision evaluate(ServerPlayer player, ShopScope scope, String entryId, ItemStack stack, boolean authoritative) {
        if (scope == ShopScope.MALL && isVipOnlyEntry(entryId) && !hasRank(player)) {
            return AccessDecision.locked(Component.literal("需达到工匠 3 级解锁"));
        }
        return AccessDecision.ALLOW;
    }

    @Override
    public long playerViewFingerprint(ServerPlayer player, ShopScope scope) {
        return getPlayerRankLevel(player);
    }
});
```

### 6.4 活动防套利资格校验（`QuoteEligibility`）

位于 `cn.autoforged.module_shop.api.catalog`，仅限服务端主线程调用，防止促销打折后出现“低买高卖”或混合实体币套利：

- `QuoteEligibility.Snapshot snap = QuoteEligibility.snapshot(ShopScope.DAILY_BUYBACK)`：一次性建 O(1) 预索引快照。
- `QuoteEligibility.Block block = snap.check(entryId, stack)`：返回 `NONE`（可参与活动）、`MISSING`（条目不存在）、`MIXED_PAYMENT`（混合支付不合规）、`REVERSE_TRADE`（与反向市场或出货箱形成套利闭环）。
- `QuoteEligibility.refreshQuotes()`：活动启停或批量调价后调用，递增行情版本、清缓存并广播最新快照。

---

## 七、动态经济、国库清算与出货箱钩子（EconomyExtensions）

所在包：`cn.autoforged.module_shop.api.eco`（API 1.9+）。统一由 `EconomyExtensions` 线程安全注册与卸载：

- 注册 `id` 必须匹配正则 **`[a-z0-9_.:-]{1,64}`**，同 `id` 覆盖旧实例，返回 `AutoCloseable` 注销句柄。
- 全部三类钩子均按 **`priority()` 升序**（同优先级按 `id` 字典序）链式执行；推荐活动类用 `priority = 5`，生态/国库类用 `priority = 10`。零注册时 `volatile` 零开销短路，单钩子异常隔离不拖垮交易。

### 7.1 动态报价修正（`PriceQuoteModifier`）

注册：`EconomyExtensions.registerPriceQuoteModifier(id, modifier)`（自动触发 `notifyQuotesChanged()`）。

- `PriceQuoteResult quote(PriceQuoteContext ctx)`：按 `TradeScope`（`MALL` / `DAILY_SHOP` / `DAILY_BUYBACK` / `SHIPPING`）返回改价、批量积分总价、单次最大数量或拒收；不修改返回 `PriceQuoteResult.unchanged()`。
- `long viewFingerprint(@Nullable UUID playerId, TradeScope scope)`：当影响报价的个人/全服状态变化时返回新指纹。
- `boolean acceptsSellStack(TradeScope scope, ItemStack template, ItemStack candidate)`：过滤可出售的背包物品格（任一返回 `false` 即跳过）。
- **无副作用铁律**：`quote(...)` 会在预览与刷新快照时高频调用，**严禁在其中扣减点数、改写库存或写入持久化状态**。

#### 多语言徽标与提示协议（`i18n:`）

`PriceQuoteResult` 与 `ShippingModifierResult` 的 `badge`、`marketHint` 与拒收键均支持 `i18n:<翻译键>` 或带参 `i18n:<翻译键>|<参数1>|<参数2>`，客户端自动按玩家语言渲染：

```java
EconomyExtensions.registerPriceQuoteModifier("my_addon:promo", new PriceQuoteModifier() {
    @Override
    public int priority() {
        return 5;
    }

    @Override
    public PriceQuoteResult quote(PriceQuoteContext ctx) {
        if (ctx.scope() == TradeScope.DAILY_BUYBACK && isBoosted(ctx.entryId())) {
            return PriceQuoteResult.builder()
                    .priceMultiplier(1.25D)
                    .badge("i18n:badge.my_addon.hot")
                    .marketHint("i18n:hint.my_addon.boost|+25%")
                    .build();
        }
        return PriceQuoteResult.unchanged();
    }
});
```

### 7.2 国库清算与货架补货控制（`TreasuryClearingHook`）

注册：`EconomyExtensions.registerTreasuryClearingHook(id, hook)`。覆盖 13 类 `ClearingKind`（`MALL_BUY`、`DAILY_SHOP_BUY`、`DAILY_BUYBACK_SELL`、`BUYBACK_ALL_BONUS`、`SHIPPING_SETTLE`、`AUCTION_FEE`、`AUCTION_SETTLE`、`STALL_FEE`、`STALL_SETTLE`、`EXCHANGE_DEPOSIT`、`EXCHANGE_WITHDRAW`、`SYSTEM_FEE`、`SYSTEM_PAYOUT`）及三向 `ClearingDirection`（`INFLOW` / `OUTFLOW` / `TAX`）：

| 方法 | 作用 |
| --- | --- |
| `availableOutflowBudget(kind, playerId, quotaDay)` | 返回国库当前可兑付上限（默认 `Long.MAX_VALUE`，返回 `0` 暂停星币兑付，多钩子取最小值） |
| `beforeSettle(ClearingContext ctx)` | 扣款/扣物前裁决：`allow()`、`deny(key, fallback)`、`capStarAmount(max)`、`cap(maxStar, maxItems)`、`adjustTax(tax)`；实体币交易 `ctx.physicalCurrency() == true` 时星币国库通常应直接放行 |
| `afterSettle(ClearingContext ctx, long actualStarAmount, int actualItemCount)` | 余额与物品变更**提交成功后**调用，用于更新国库台账或统计 |
| `resolveMallRestockTarget(entryId, stack, currentStock, stockMax, defaultTarget)` | 干预有限库存、非永久限购、非个人库存购物城货架的定时补货目标；返回 `<= currentStock` 时跳过本次补货 |

### 7.3 出货箱 5 步无副作用结算管道（`ShippingModifier`）

注册：`EconomyExtensions.registerShippingModifier(id, modifier)`。宿主严格按以下 5 步执行：

1. `beginShippingPass(playerId, gameDay, preview)`（可配合 `extraDailyLimit(playerId, baseDailyLimit)` 增加个人出货日上限）
2. 逐格逐件调用无副作用 `evaluate(ShippingQuoteContext ctx)` -> 返回 `ShippingModifierResult`（支持 `priceMultiplier`、`minBasePriceFloor`、`fixedUnitPrice`、`ruleDailyMaxMultiplier`、`maxAllowedCount`、`useSpecialtyChannel`、`categoryTag`、`badge`、`bonusApplied` 或 `reject(...)`；拒收物品原样留在出货箱绝不销毁）
3. 权威结算通过日限额与国库检查后，逐件触发 `onUnitAccepted(ctx, finalUnitPrice, applied)`（**唯一允许扣减专注点/职业体力等消耗资源的回调点**）
4. `finally` 块保证执行 `endShippingPass(playerId, gameDay, preview)`
5. 权威结算提交后发布 `ShippingSettledEvent`

### 7.4 受控调节购物城货架库存

```java
// 仅服务端主线程调用；delta/minStock/maxStock 均以可售「份数」为单位（非散件数）
// 条目不存在、无限库存、永久限购或非主线程均返回 -1；成功时自动递增 quoteRevision
int nextStock = EconomyExtensions.adjustMallStock(entryId, -2, 0, 64);
```

---

## 八、事件订阅（ApiEvents）

通过 `ModuleShopApi.events().addListener(...)` 订阅。所有事件继承 `net.neoforged.bus.api.Event`，均在**业务事务提交成功后**发布、**不可取消**，且单个监听器抛异常会被隔离记日志，绝不影响已完成事务或其他监听器。

### 8.1 全部 11 类事件一览（`cn.autoforged.module_shop.api.event`）

| 事件类 | 触发时机 | 公开访问方法 |
| --- | --- | --- |
| `BalanceChangedEvent` | 余额增减提交后 | `playerId()`, `oldBalance()`, `newBalance()`, `delta()`（正=收入/负=支出）, `reason()` |
| `MailCreatedEvent` | 创建新邮件后 | `playerId()`, `source()`, `money()`, `itemCount()`, `title()` |
| `RewardGrantedEvent` | `RewardApi.grantOnce` 成功 | `playerId()`, `requestId()`, `money()`, `itemCount()`, `reason()` |
| `PurchaseCompletedEvent` | 每日商店 / 购物城成交 | `playerId()`, `source()` (`daily`/`mall`/`api`), `itemId()`, `item()`（副本）, `count()`, `totalPaid()` |
| `SellCompletedEvent` | 每日收购成交 | `playerId()`, `source()` (`buyback`/`api`), `itemId()`, `item()`（副本）, `count()`, `totalEarned()` |
| `AuctionBidPlacedEvent` | 拍卖出价成功 | `playerId()`, `auctionId()`, `amount()` |
| `DemandCreatedEvent` | 求购单创建成功 | `playerId()`, `demandId()`, `rewardMoney()`, `lineCount()` |
| `StallListedEvent` | 玩家摊位上架成功 | `playerId()`, `stallIndex()`, `stack()`（副本）, `count()`, `price()` |
| `SignInCompletedEvent` | 玩家每日签到完成 | `playerId()`, `day()`, `streak()`, `money()` |
| `ShopCatalogChangedEvent` | 商品目录增删改 / 重载 | `scope()`, `kind()` (`ADDED`/`REMOVED`/`UPDATED`/`RELOADED`), `affectedEntryIds()` |
| `ShippingSettledEvent` | 出货箱权威结算提交后 | `playerId()`, `gameDay()`, `totalPayout()`, `specialtyPayout()`, `totalItemsCount()`, `physicalPayouts()`（`tierKey -> count`）, `lines()`（`List<SettledLine>`） |

`ShippingSettledEvent.SettledLine` 记录字段：`(itemId, stack, count, unitPriceApplied, lineTotal, ruleLine, categoryTag, qualityBadge, bonusApplied)`（附兼容别名 `professionId()`、`usedFocus()`）。

### 8.2 订阅示例

```java
ModuleShopApi.events().addListener(PurchaseCompletedEvent.class, e -> {
    if ("mall".equals(e.source()) && e.totalPaid() >= 1000L) {
        onBigMallPurchase(e.playerId(), e.item(), e.count(), e.totalPaid());
    }
});

ModuleShopApi.events().addListener(ShippingSettledEvent.class, e -> {
    for (ShippingSettledEvent.SettledLine line : e.lines()) {
        recordCategoryShipment(e.playerId(), line.categoryTag(), line.count(), line.lineTotal());
    }
});
```

---

## 九、商品展示覆写、右键菜单、浮层、媒体与模板扩展

### 9.1 商品展示覆写（`ItemPresentationApi`，仅客户端）

按 `priority()` **降序**（同优先级按 `id` 升序）逐字段合并覆写名称、媒体 ID 与详情标识；对未翻牌每日商品（`!ctx.revealed()`）宿主强制返回 `PresentationPatch.EMPTY` 防剧透：

- `AutoCloseable ItemPresentationApi.register(ItemPresentationProvider source)`
- `PresentationPatch.of(displayName, mediaId, detailId, revision)`（空白串自动视为不覆写）
- 数据变更后调用 `ItemPresentationApi.notifyChanged()` 递增 `presentationRevision()`。

### 9.2 统一右键菜单与顶栏批量多选（`ItemContextMenuApi`，仅客户端）

- `AutoCloseable register(MenuSpec spec)`：向商品右键菜单注入动作或子菜单。
  - 硬约束：第三方**禁止**注册 `Slot.DANGER`、子菜单最多 1 层嵌套（违者抛 `IllegalArgumentException`）；未翻牌商品返回空菜单；`Slot.DISPLAY` 限前 5 项；`Slot.EXTENSION` 超过 2 项自动折叠进 `module_shop:more` 子菜单。
- `AutoCloseable registerBatch(BatchSpec spec)`：向顶栏「多选」批量工具条注入动作（接收 `BatchSelectionContext(pageId, selected, adminUnlocked, parentScreen)`）。

### 9.3 全局 Skija 顶层浮层（`ShopOverlayApi`，仅客户端）

- `AutoCloseable ShopOverlayApi.register(int zOrder, ShopOverlay overlay)`：绘制按 `zOrder` 升序，输入事件（`mouseClicked` / `mouseScrolled` / `keyPressed`）按**逆序自顶向下**派发。
- `OverlayFrame` 提供主面板矩形、屏幕宽高、鼠标坐标、`dtMs`、`HoveredSlot`（含 `DisplayContext` 与槽位矩形）及 `shiftDown`；`suppressesVanillaTooltip(frame)` 返回 `true` 时可替换原版物品提示框。

### 9.4 SHA-256 媒体库（`ShopMediaApi` / `ClientShopMediaApi`）

- **服务端 `ModuleShopApi.media()`**：`saveVerified(byte[])`、`exists(sha256)`、`readMeta(sha256)`；长期引用图片的附属**必须**调用 `registerReferenceCollector(ownerId, collector)` 登记引用，避免媒体被 GC 清理。保存前须自行校验调用者权限。
- **客户端 `ClientShopMediaApi`**：`pickLocalImage(picked, error)`、`uploadFileWithPrecheck(file, maxSidePx, callback)`、`ensureLoaded(id)`、`getSkiaImage(id)`、`getSkiaThumbnail(id, size)`、`getDimensions(id)`、`isFetching(id)`。
  > **生命周期红线**：`getSkiaImage` / `getSkiaThumbnail` 返回的 Skija `Image` 仅限当帧渲染线程借用，**严禁缓存持有或调用 `close()`**。

### 9.5 `.mshop` 模板扩展（`TemplateExtensionApi`）

通过 `ModuleShopApi.templates().register(new TemplateExtension(id, exportJsonSupplier, importJsonConsumer, referencedMediaCollector))` 注册后，服主导出或导入 `.mshop` 商店模板时会自动带走附属的 JSON 配置段与引用的媒体文件（自动以 `"template:" + id` 登记媒体 GC 引用）。

---

## 十、管理员权限与后台管理扩展（AdminAuth / AdminExtensions）

### 10.1 客户端管理入口注册（`AdminExtensions`，`Dist.CLIENT`）

所有注册 `id` 须匹配 `[a-z0-9_]{1,48}`，同 `id` 重复注册保留首次；仅对 OP 2 级显示，点击前宿主自动校验并接管管理员密码锁：

| 方法签名 | 效果 |
| --- | --- |
| `registerAdminAction(id, labelSupplier, applicableModes, onClick)` | 在指定管理页顶栏（`AdminMode.SHOP` / `BUYBACK` / `MALL`）挂载动作按钮 |
| `registerAdminPage(id, labelSupplier, pageSupplier)` | 在 `/shop admin` 顶部「选择模块」下拉列表注册内嵌管理页（实现 `AddonPage`） |
| `exposeInDirectory(id)` | 将已通过 `registerAdminPage` 注册的页面同步展示在「拓展目录」中，仅管理员可见；返回拓展目录可调 `frame.host().openModule("extensions")` |

### 10.2 服务端强鉴权（`AdminAuthApi`）

客户端隐藏仅用于防误触。附属服务端收到**任何**管理写操作网络包时，首行必须调用：

```java
if (!ModuleShopApi.adminAuth().requireUnlockedAdmin(player)) {
    return; // 权限不足或密码锁未解锁时，宿主已自动发提示并弹解锁框
}
```

仅需静默检查状态（不弹框提示）时使用 `ModuleShopApi.adminAuth().canEditAdmin(player)`。

---

## 十一、客户端导航页签与内置 UI 套件（ShopModules / AddonPage / V2）

> **仅客户端（`Dist.CLIENT`）使用**。

### 11.1 注册拓展页面（`ShopModules`）

- `ShopModules.registerPage(id, nameSupplier, pageSupplier, fallbackScreenSupplier)`（推荐）：嵌入商店主窗口内容区，AtomLib 不可用时自动切到 `fallback` Screen。
- `ShopModules.register(id, nameSupplier, screenSupplier)`：点击后打开独立二级 Screen，返回上一级调用 `ShopModules.back()`。
- **单实例生命周期**：`AddonPage` 在整个客户端生命周期仅创建一次；每次窗口缩放或快照重绘时都会再次调用 `init(AddonPageHost host)`，`SkiaTextField` 必须在此重建并调用 `host.registerInput(field.editBox())`；页面切走时在 `cancelInput()` 内让输入框失焦隐藏，避免截获全局按键；输入框获焦时 `isInputFocused()` 返回 `true` 以屏蔽 `1~9` 快捷键。

### 11.2 `AddonPageHost` 能力一览

| 方法 | 说明 |
| --- | --- |
| `screen()` / `font()` / `registerInput(EditBox)` / `textTooltip(Component)` | 基础宿主接入与悬停文字提示 |
| `items()` | 返回 `ItemOverlay` 真实物品绘制层（需判空，旧主模组可能返回 `null`） |
| `balance()` / `currencyName()` / `physicalCurrencyEnabled()` / `physicalTiers()` / `activeCurrency()` / `activeBalance()` / `activeCurrencyName()` | 虚拟星币与实体货币实时快照 |
| `openModule(String moduleId)` | 跳转至内置页签或任意 `ShopModules` 注册页面 |

### 11.3 打入 `-api.jar` 的公开 UI 套件速查

以下类均已随 `-api.jar` 分发，可直接编译调用，使附属界面与主模组保持原生一致：

| 类（包路径） | 核心能力 |
| --- | --- |
| `V2` (`client.ui.v2`) | 尺寸常量 `ROW=15`、`HEAD=15`、`BAR=32`、`FOOT=26`、`CTRL=16`、`ICON=12`、`R=6`；字号 `FS=7`、`FS_S=6`、`FS_XS=5.25`、`FS_T=9.5`；四档文字 `text`/`medium`/`semibold`/`bold`；`button` / `buttonNested`（`Btn`: `NORMAL`/`PRIMARY`/`DANGER`/`GHOST`/`DISABLED`）；`segmented` / `segmentedNested` / `segmentedRight`；`tag` / `badge`；`foot` / `footInStage`；`money` / `signed`；`columns` / `columnsMin`；矢量 `icon` / `iconButton` |
| `ListTable` (`client.ui.v2`) | 高性能虚拟滚动表格（推荐放静态字段以跨重建保留滚动与排序）：`layout(...)`、`render(c, items, mx, my, dt, rows, painter)`、`button(...)`、`hitZone(...)`、`click(mx, my)`、`wheel(...)`、滚动条拖拽 `overBar/pressBar/dragBar/releaseBar` |
| `Draw` (`client.ui.render`) | Apple G² 连续曲率 Squircle 绘图：`fill`、`stroke`、`shadow`、`outerShadow`、`clipRounded`、`gradientV/H/D`、`topRim`、`hairline`、`chevron`、`cross`、`beginOpacity`、`alpha`、`lerp` |
| `Text` / `StyledText` (`client.ui.render`) | 基线光学居中 `Text.drawLine`、`Text.wrapped`、`Text.sanitize`；`StyledText` 支持 `§0-§f` / `§l` 富文本并在浅色主题自动压深配色 |
| `ItemOverlay` (`client.ui.render`) | 真实 MC 物品图标层：`add` / `addNoHover`、`pushClip` / `popClip`、`row` / `slot`（接入右键菜单与悬停浮层）。注意：**勿访问其 `public final BatchBar batch` 字段**（`BatchBar` 不在 `-api.jar`） |
| `ItemNames` (`client.ui`) | 清洗物品名中的 PUA 图标字符与 `§` 码，`display(DisplayContext)` 自动尊重 `ItemPresentationApi` 覆写 |
| `SkiaTextField` / `Button` / `ScrollController` / `Motion` (`client.ui.widget`) | 统一交互控件：`SkiaTextField` 支持 `placeholder`、`searchIcon`、`capsule`、`nested(true)`、`clearable`、`onChange`、`onSubmit`；`Motion` 提供 `hover` / `approach` / `Spring` / `Clock` |
| `SkiaFrame` (`client.ui.render`) | 独立 `Screen` 接入 Skija 画布：`SkiaFrame.draw(graphics, canvas -> ...)`、`unitsToGui()`、`restoreVanillaState()` |
| `UiRenderMode` *(仅 26.3)* | 查询 26.3 渲染后端状态：`get()` (`GL`/`SOFTWARE`/`LEGACY`)、`isSoftware()`、`isLegacy()` |

> **编译边界提醒**：`PriceSpecEditor` 虽随 `widget/**` 打入，但公开方法引用了未公开的内部数据类，第三方请勿引用；`SkiaDialog`、`LiquidGlass`、`UITheme` 均为内部类，第三方请统一使用 `ShopTheme` + `V2` + `Draw` 公开接口。

---

## 十二、UI 设计规范（iOS 26 液态玻璃 · visionOS 空间玻璃 · 8u 栅格）

Module-Shop 2.1.2 采用**双模式光学玻璃体系**：壁纸模式下呈 **iOS 26 Liquid Glass** 五层级折射景深；玩家切换到「实景透视」壁纸时，宿主自动切换为 **visionOS Spatial Glass**（悬浮主玻璃板 + 悬空外挂导航 + 向内雕刻凹槽 + 光标跟随镜面扫光）。

**第三方零成本自动适配**：只要严格通过公开 `ShopTheme`、`V2` 与 `HomeWidgetKit` 绘制，你的页面与小组件在浅色、深色、自定义壁纸与实景透视模式下都会自动继承原生光学效果，**无需手写皮肤分支**。

### 12.1 四条不可动摇的底层原理

1. **内容优先，零多余装饰**：靠玻璃边界、微光与留白建立秩序。严禁画不透明大色块盖住壁纸，严禁在卡片顶部或底部画彩色装饰横线。
2. **严禁“玻璃叠玻璃”（严格 L0–L3 分层）**：L0 受控背景 → L1 嵌套内容与降级控件 → L2 悬浮玻璃表面 → L3 强隔离模态弹窗。凡位于 `contentStage`、`glassCard` 或模态弹窗**内部**的卡片与控件，必须降级为轻量平面或嵌套控件（`stageCard`、`buttonNested`、`segmentedNested`、`SkiaTextField.nested(true)`）。
3. **严格同心几何**：每向内缩进一层，圆角精确减去内边距（`R_inner = R_outer - padding`）。
4. **全场景 WCAG 2.1 AA 对比度（>= 4.5:1）**：颜色每帧实时从 `ShopTheme` 读取（禁止缓存到静态字段），彩色文字一律经 `ShopTheme.adaptiveAccent(color)` 自动校准（深色提亮 46%、浅色压实 38%）。

### 12.2 表面选择决策树（人类 & AI 速查）

```text
当前要绘制的元素位于哪一层？
├─ A. 独立浮在壁纸 / 实景上的一级控件（顶栏按钮、工具条分段器、主搜索框）
│     -> V2.button(...) / V2.segmented(...) / SkiaTextField（默认 nested=false） / ShopTheme.glassPill(...)
├─ B. 独立浮在壁纸 / 实景上的一级面板或小组件
│     ├─ 紧凑 KPI 指标卡 / 快捷磁贴      -> ShopTheme.clearCard(c, x, y, w, h, ShopTheme.CARD_R, hover)
│     ├─ 侧栏 / 阅读卡 / 仪表盘大卡       -> ShopTheme.glassCard(c, x, y, w, h, ShopTheme.CARD_R, hover)
│     └─ 密集商品网格 / 表格 / 表单舞台   -> ShopTheme.contentStage(c, x, y, w, h)  [默认 R=12u]
│     （以上三项在「实景透视」下已由宿主自动转为 visionOS 内嵌凹槽，附属无需判断）
├─ C. 位于 contentStage / glassCard / 弹窗内部的次级容器或控件（严禁再叠玻璃）
│     ├─ 内部子卡片 / 分组块              -> ShopTheme.stageCard(c, x, y, w, h, ShopTheme.STAGE_CARD_R, hover)
│     ├─ 嵌套输入框 / 按钮 / 分段器        -> SkiaTextField.nested(true) / V2.buttonNested(...) / V2.segmentedNested(...)
│     └─ 舞台内底栏状态胶囊               -> V2.footInStage(c, stageX, footY, stageW, left, right)
└─ D. 第三方独立模态弹窗（独立 Screen）
      -> 先画克制全屏暗幕 Draw.fill(c, 0, 0, vw, vh, 0, ShopTheme.dark() ? 0x56040812 : 0x34081222)
      -> 再画 Tier 5 弹窗外框 ShopTheme.dialogPanel(c, px, py, pw, ph)  [R=12u]
      -> 内部子区用 ShopTheme.stageCard(..., ShopTheme.STAGE_CARD_R, hover) + nested 控件
```

### 12.3 `8u` 同心栅格与几何常量表

主窗口逻辑尺寸上限 `800u × 440u`（`1u ≈ 2.5px @ 1080p`）：

| 常量 | 数值 | 职责 | 同心校验 |
| --- | --- | --- | --- |
| `ShopTheme.WINDOW_RADIUS` | `20.0F` | 商店主外壳外圆角 | — |
| `ShopTheme.GAP` | `8.0F` | 页面四边外边距、顶栏下边距、独立卡片间距 | `12 + 8 = 20` |
| `ShopTheme.CARD_R` | `12.0F` | 一级卡片、内容舞台 `contentStage`、模态弹窗 `dialogPanel` 圆角 | `12 + 8 = 20` |
| `ShopTheme.STAGE_PAD` | `6.0F` | 内容舞台内部四边对称内边距 | `6 + 6 = 12` |
| `ShopTheme.STAGE_CARD_R` | `6.0F` | 舞台内轻卡 `stageCard`、弹窗子区与底栏胶囊圆角 | `6 + 6 = 12` |
| `ShopTheme.DOCK_H` | `24.0F` | 顶部悬浮 Dock 高度（圆角 `12u`） | `8 + 4 = 12` |
| `ShopTheme.CTRL_GAP` | `5.0F` | 工具条内控件水平间距 | — |
| `V2.CTRL` | `16.0F` | 全胶囊按钮 / 输入框 / 分段器高度（`R = h * 0.5 = 8u`） | — |
| `V2.BAR` | `32.0F` | 顶栏占位高度（`8u + 16u + 8u`） | — |
| `V2.FOOT` | `26.0F` | 底栏占位高度（`12u` 胶囊 + `6u` 同心底距 + `8u` 外边距） | `6 + 6 = 12` |

### 12.4 `ShopTheme` 五层级表面 API 一览

| 层级 | 公开方法 | 适用场景 |
| --- | --- | --- |
| Tier 1 · 悬浮胶囊 | `ShopTheme.glassPill(c, x, y, w, h, hover)` | 悬浮工具条胶囊、信息岛 |
| Tier 2 · 清透卡片 | `ShopTheme.clearCard(c, x, y, w, h, r, hover)` | 紧凑 KPI 卡、快捷磁贴、拓展入口卡 |
| Tier 3 · 柔雾卡片 | `ShopTheme.glassCard(c, x, y, w, h, r, hover)` | 独立侧栏、Bento 仪表盘大卡、表单工作区 |
| Tier 4 · 内容舞台 | `ShopTheme.contentStage(c, x, y, w, h)` | 密集商品网格、表格、任务树、股市与盲仓大厅 |
| Tier 4 内层轻卡 | `ShopTheme.stageCard(c, x, y, w, h, STAGE_CARD_R, hover)` | `contentStage` 或弹窗内部子卡片（零二次模糊） |
| Tier 5 · 强隔离弹窗 | `ShopTheme.popupPanel(c, x, y, w, h, r)` / `dialogPanel(c, x, y, w, h)` | 独立二级弹窗、右键菜单、下拉浮层 |

### 12.5 四档字重与对比度规范

| 语义角色 | 调用方法 | 字重 | 推荐字号 | 颜色 |
| --- | --- | --- | --- | --- |
| 页面主标题 / KPI 大数字 | `V2.bold(...)` | 700 Bold | `V2.FS_T` (`9.5F`) ~ `14F` | `ShopTheme.text()` |
| 卡片标题 / 区块标题 / 主按钮 | `V2.semibold(...)` | 600 SemiBold | `V2.FS` (`7.0F`) ~ `8.4F` | `ShopTheme.text()`（主按钮用 `0xFFFFFFFF`） |
| 徽章药丸 / 状态标签 / 金额 | `V2.medium(...)` | 500 Medium | `V2.FS_XS` (`5.25F`) ~ `V2.FS_S` (`6.0F`) | `ShopTheme.adaptiveAccent(color)` / `ShopTheme.text()` |
| 正文描述 / 副标题 / 时间戳 | `V2.text(...)` | 400 Regular | `V2.FS_XS` (`5.25F`) ~ `V2.FS` (`7.0F`) | `ShopTheme.text2()` / `ShopTheme.text3()` |

- 徽章统一使用 `V2.tag(c, label, color, x, cy)` 或 `HomeWidgetKit.pill(...)`；亮绿 `#34D399`、亮金 `#FBBF24` 等高亮度实心底色上须配深墨字 `0xFF111827` 而非纯白。
- 图标与文字同行时，图标中心 `cy` 与 `Text.drawLine` 的 `cy` 取同一几何中线。

### 12.6 标准工作台 `AddonPage` 骨架（100% 可对 `-api.jar` 编译）

- **范式 A（工作台型：表格 / 网格 / 列表）**：顶行 `V2.CTRL` 胶囊工具条 → 中部铺 `ShopTheme.contentStage` → 内部内收 `STAGE_PAD (6u)` 放 `ListTable` 或 `stageCard` → 底部 `V2.footInStage`。
- **范式 B（Bento 仪表盘型：多栏总览）**：不铺 `contentStage`，直接在背景上按 `ShopTheme.GAP (8u)` 排布 `clearCard` / `glassCard`，卡片内部次级项用 `stageCard`。

```java
@Override
public void render(Canvas c, AddonFrame f) {
    float stageX = f.x() + ShopTheme.GAP;
    float stageRight = f.x() + f.w() - ShopTheme.GAP;
    float stageW = Math.max(40.0F, stageRight - stageX);
    float barY = f.y() + ShopTheme.GAP;
    float cy = barY + V2.CTRL * 0.5F;

    float tw = V2.bold(c, "示例模块", V2.FS_T, ShopTheme.text(), stageX, cy, 80.0F, Text.Align.LEFT);
    float sx = stageX + tw + ShopTheme.GAP;
    this.segRects = V2.segmented(c, new String[]{"全部", "进行中"}, this.tabIndex, sx, barY, null);

    float actionW = V2.buttonWidth("新建");
    float actionX = stageRight - actionW;
    V2.button(c, "新建", V2.Btn.PRIMARY, actionX, barY, actionW, V2.CTRL, 0.0F);

    float searchX = V2.segmentedRight(this.segRects) + ShopTheme.CTRL_GAP;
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
    V2.footInStage(c, stageX, footY, stageW, "共 10 条", "点击查看详情");
}
```

### 12.7 UI 发布前 10 条二元验收红线

1. **零玻璃叠玻璃**：`contentStage`、`glassCard`、`dialogPanel` 内部没有二次调用 `glassCard` / `clearCard` / `glassPill`。
2. **零不透明底板**：不用 `0xFFFFFFFF`、`ShopTheme.card() | 0xFF000000` 或纯黑全屏背景盖掉壁纸与暗幕。
3. **严格同心圆角**：外壳 `20u` → 卡片/舞台/弹窗 `12u`（距 `8u`）→ 内卡/底栏 `6u`（距 `6u`）；按钮/分段器全胶囊 `h × 0.5`。
4. **双轨嵌套控件**：玻璃面板/弹窗内的输入框使用 `SkiaTextField.nested(true)`，嵌套按钮/分段器用 `V2.buttonNested` / `V2.segmentedNested`。
5. **零装饰横条**：卡片顶/底及文字下方无彩色装饰细条。
6. **每帧动态读主题**：不缓存 `ShopTheme` 颜色，不硬编码旧皮肤名判断。
7. **对比度过 WCAG AA**：彩色文字走 `ShopTheme.adaptiveAccent`；亮实心徽标配 `0xFF111827`。
8. **小组件托管外壳**：保持 `hostDrawsCardChrome() == true`，无数据时调用 `HomeWidgetKit.emptyState(...)` 避免中段大片空白。
9. **窄屏安全**：在 `854×480`（GUI 2）与 `1920×1080`（GUI 4）下验证全部声明尺寸与工具条，不越界、不裁字。
10. **输入与状态清理**：页面切走调用 `cancelInput()`，监听 `ClientPlayerNetworkEvent.LoggingOut` 清空客户端缓存快照防切服串显。

---

## 十三、错误码速查与发布前工程自检

### 13.1 `ApiErrorCode` 全量速查（14 项）

| 错误码 | 含义 | 建议处理方式 |
| --- | --- | --- |
| `NONE` | 成功 | — |
| `INVALID_ARGUMENT` | 参数非法（空 UUID、负数、空 `requestId` 等） | 修正调用参数，勿重试 |
| `UNKNOWN_PLAYER` | 该 UUID 无商店账户记录 | 确认玩家至少进入过一次服务器 |
| `WRONG_THREAD` | 非服务端主线程调用 | 用 `server.execute(...)` 切回主线程 |
| `INSUFFICIENT_FUNDS` | 星币或实体币余额不足 / 无法找零 | 提示玩家，勿重试 |
| `LIMIT_EXCEEDED` | 达到余额上限 | 改发金钱邮件或提示玩家消费 |
| `MAILBOX_FULL` | 目标玩家邮箱已满 | 提示玩家先清理邮箱 |
| `DUPLICATE_REQUEST` | 幂等 `requestId` 已消费 | 视为已发放完成，**严禁换 key 重试** |
| `DISABLED` | 目标功能在服务器配置中关闭 | 检查对应配置开关 |
| `NO_PERMISSION` | 缺少 OP 2 级权限或未解锁管理密码锁 | 服务端调用 `adminAuth().requireUnlockedAdmin(player)` |
| `PLAYER_OFFLINE` | 目标操作要求玩家在线（如购买、实体币扣款） | 等待玩家上线后再执行 |
| `PRICE_CHANGED` | 报价与 `expectedPrice` 不一致 | 重新拉取最新商品视图并请玩家确认 |
| `SOLD_OUT` | 售罄、个人限购满额或被策略拒收 | 刷新库存与访问状态 |
| `INTERNAL_ERROR` | 内部异常 | 排查服务端日志中的 `module_shop_api` 记录 |

### 13.2 发布前工程自检清单

- **只对 `-api.jar` 编译**：切勿把主模组完整 JAR 放进 `compileOnly`，从构建期杜绝误引用闭源内部类。
- **专用服字节码检查**：用单元测试扫描主类 `.class`，确认不含 `api/client/` 或 `humbleui/skija` 引用。
- **无副作用评估**：确认 `PriceQuoteModifier.quote`、`ShippingModifier.evaluate` 与 `ShopAccessPolicy.evaluate` 无任何持久化写入或资源扣除。
- **运行期版本守卫**：启动期检查 `ApiVersion.atLeast(1, 10)`（或你实际依赖的最低次版本号），给出清晰升级提示。
