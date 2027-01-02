# Module-Shop 公共 API · 开发者使用文档（API 1.10.0）

> 授权：本公共 API 文档及公开 API 组件（`cn.autoforged.module_shop.api.**`，不含 `api.internal`）按 [MIT License](../LICENSE) 发布；基于官方 API 开发的第三方附属可自由选择许可证。本仓库仅分发 API Components；完整模组本体的授权与分发不包含在本仓库中。
>
> **小组件与首页扩展专册**：准备开发首页/个人总览小组件（`HomeWidget` / `HomeWidgetKit`）、首页大卡片展位（`HomeSpotlightApi`）或拓展目录后台管理页的作者，请配合阅读 [home-widgets-guide.md](home-widgets-guide.md)。  
> **液态玻璃 & 空间玻璃 UI 设计规范**：开发任意附属界面、弹窗或小组件前，请务必先阅读 [ui-design-spec.md](ui-design-spec.md)（含设计思路、L0–L3 光学分层、iOS 26 五层级液态玻璃、visionOS 实景透视空间玻璃、`8u` 同心栅格与 AI 编码代理速查协议）。

> 当前版本：Module-Shop **2.1.2 / 2.1.3**，公共 API **1.10.0**（2.1.3 与 2.1.2 公共 API 字节码 100% 一致，Maven 坐标继续使用 `2.1.2`；运行期校验请使用 `ApiVersion.atLeast(1, 10)`；1.10.0 保持对 `1.x` / `1.9.0` 附属 100% 二进制与源码兼容），对应 Minecraft **1.21.1 / NeoForge 21.1.248**。
> **多平台说明**：本仓库同时分发 Minecraft 1.21.1 / NeoForge 21.1.248、1.20.1 / Forge 47.4.9、26.3 / NeoForge 26.3.0.119 与 26.3 / Fabric Loader 0.20.1 的 API 1.10.0 制品。本文以 NeoForge 1.21.1 的接口与依赖示例为主；各平台 Maven 坐标与客户端编译前置见仓库 [README](../README.md)，按功能域（星币、邮件、小组件、UI 规范等）速查请见 [api-guide-by-category.md](api-guide-by-category.md)。  
> 版本演进：
> - `1.1.0`：客户端侧栏扩展点 `ShopModules`（第 10 节）
> - `1.2.0`：`ShopTheme` 7 套动态皮肤、渐变端点、柔光与弹窗底板（第 10 节）
> - `1.3.0`：UI v2 列表视觉层 `V2` / `ListTable` 与物品层 `AddonPageHost.items()`（第 10 节）
> - `1.5.0`：双独立账本 / 分层实体货币与附属活跃货币 `CurrencyUnit`（第 3 节）
> - `1.6.0`：稳定条目 ID、商品目录 `ShopCatalogApi`、访问策略 `ShopAccessPolicy`、管理按钮 `AdminExtensions` 与鉴权 `AdminAuthApi`（第 11、12 节）
> - `1.7.0`：管理页内嵌模块 `AdminExtensions.registerAdminPage`（第 12 节）
> - `1.8.0`：商品双正交身份 `EntryKey` / `BlueprintKey`、展示覆写 `ItemPresentationApi`、统一右键菜单与多选 `ItemContextMenuApi`、浮层 `ShopOverlayApi`、SHA-256 媒体库 `ShopMediaApi` 与模板扩展 `TemplateExtensionApi`（第 13 节）
> - `1.9.0`：发现首页 / 个人页模块化小组件 `HomeWidget` / `HomeWidgets` / `HomeWidgetKit`、首页大卡片活动展位 `HomeSpotlightApi`（第 13 节）、**`ShopTheme` Apple WWDC25 五层级液态玻璃表面绘制 API 与 `8u` 同心栅格常量 / 四档字重（第 9 节）**、拓展目录管理入口 `AdminExtensions.exposeInDirectory`（第 11 节）、购物城只读分类 `ShopCatalogApi.categories/entryCategoryIds` 与防套利资格校验 `QuoteEligibility`（第 10 节）、可插拔经济引擎钩子 `api.eco.*` 与出货结算完成事件 `ShippingSettledEvent`（第 14 节）
> - **`1.10.0`（当前）**：类 iOS WidgetKit 声明式自动小组件规范——新增 `HomeWidget.Surface`（发现首页 / 个人档案与资产中枢双画布自由投放）、`HomeWidget.Category`（六大语义分类与默认画布自动路由）、`supportedSurfaces()` / `defaultSurfaces()` / `defaultSizeFor(Surface)` / `description()` / `Context.surface()`、`HomeWidgets.visibleFor(Surface)` 与 `HomeWidgetKit.emptyState(...)`；宿主自动按声明严筛尺寸菜单与跨画布一键投放（第 13 节）

---

## 1. 接入方式（无需访问闭源主模组源码）

第三方附属只需在编译期引入公开 MIT API 制品即可完成全部开发与测试，运行期由玩家/服务器安装的完整 `Module-Shop 2.1.2+` 提供实现：

### 方式 A：通过公开 Maven 仓库依赖（推荐）

```groovy
repositories {
    maven {
        url = uri('https://ar-zhe.github.io/module-shop-api/maven')
    }
}

dependencies {
    compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge:2.1.2'
}
```

### 方式 B：本地 `libs/` 引入 API JAR + 源码 Javadoc 包

从官方 Release 或公开 API 仓库下载 `module-shop-api-neoforge-2.1.2.jar`（以及可选的 `module-shop-api-neoforge-2.1.2-sources.jar` 供 IDE 查看完整中文 Javadoc），放入工程 `libs/`：

```groovy
dependencies {
    compileOnly files('libs/module-shop-api-neoforge-2.1.2.jar')
    testImplementation files('libs/module-shop-api-neoforge-2.1.2.jar')
}
```

> 若附属包含客户端界面、小组件或管理内嵌页（使用了 `Canvas` / `V2` / `Draw` / `HomeWidgetKit`），还需在编译期引入客户端 UI 前置 **AtomLib 0.4.0+**（详见 [home-widgets-guide.md](home-widgets-guide.md#7-独立附属工程模板开箱即编)）。纯服务端经济/任务附属无需 AtomLib。

### `neoforge.mods.toml` 依赖声明

```toml
[[dependencies.your_addon]]
    modId="module_shop"
    type="required"
    versionRange="[2.1.2,)"
    ordering="AFTER"
    side="BOTH"
```

---

## 2. 三条硬规则

| 规则 | 说明 |
| --- | --- |
| **服务端主线程** | 所有写操作与受控调库必须在服务端主线程调用；否则返回 `WRONG_THREAD`（或 `-1`）。异步任务请通过 `server.execute(...)` 切回主线程 |
| **只用 `ApiResult` 判断成败** | 不要解析 `message()` 文本做业务分支；一律检查 `isOk()` + `code()` |
| **奖励写操作要幂等** | 发放任务/活动奖励请使用 `RewardApi.grantOnce(...)` 并传入跨重启稳定的 `requestId` |

---

## 3. 接口总览

### 3.1 `ModuleShopApi` 服务端核心门面

| 门面 | 核心方法 | 说明 |
| --- | --- | --- |
| `economy()` | `balance(UUID)` / `balanceView(UUID)` / `maxBalance()` / `add(...)` / `take(...)` | 虚拟星币读写；`add` 超上限自动转金钱邮件，`take` 余额不足整笔失败 |
| | `activeCurrency()` / `resolveCurrency(String)` / `balanceActive(...)` / `addActive(...)` / `takeActive(...)` | API 1.5 双账本/分层实体货币自适应读写 |
| `items()` | `give(UUID, ItemStack)` / `giveAll(UUID, List<ItemStack>)` | 在线进背包 / 满包转物品邮件；离线直发邮件 |
| `mail()` | `sendItemMail(...)` / `sendMoneyMail(...)` / `mailbox(UUID)` / `unclaimed(UUID)` | 发送物品/金钱邮件与邮箱只读快照 |
| `history()` | `history(UUID, int limit)` / `record(...)` | 只读流水查询（`limit <= 200`）与只记账不动余额的账单写入 |
| `daily()` | `signIn(UUID)` / `canSignToday(UUID)` / `activities()` | 签到状态与活动日程只读查询 |
| `reward()` | `grantOnce(UUID, requestId, items, money, reason)` | 持久化幂等发奖（重复 `requestId` 返回 `DUPLICATE_REQUEST`） |
| `shop()` | `dailyShop(UUID)` / `mall()` / `buyback(UUID)` / `buyDaily(...)` / `buyMall(...)` / `sellBuyback(...)` | 只读商品视图与服务端权威复核交易（含拍卖、求购、摊位） |
| `catalog()` | `entries(ShopScope)` / `find(ShopScope, String)` / `invalidatePlayerView(UUID)` / `invalidateAllViews()` | 只读商品配置池查询与视图缓存失效（API 1.6） |
| | **`categories(ShopScope)` / `entryCategoryIds(ShopScope, String)`** | **只读查询购物城等自定义分类名称与商品所属分类 ID（API 1.9）** |
| `adminAuth()` | `canEditAdmin(ServerPlayer)` / `requireUnlockedAdmin(ServerPlayer)` | OP 2 级权限 + 管理员密码锁校验（API 1.6） |
| `media()` | `saveVerified(byte[])` / `exists(sha256)` / `readMeta(sha256)` / `registerReferenceCollector(...)` | SHA-256 去重媒体库与 GC 引用登记（API 1.8） |
| `templates()` | `register(TemplateExtension)` | 随 `.mshop` 模板一键导入/导出附属配置段（API 1.8） |
| `events()` | `addListener(...)` | 订阅业务已提交的只读通知事件（第 9 节） |

### 3.2 静态扩展注册表

| 注册入口 | 所在包 | 运行端 | 用途 |
| --- | --- | --- | --- |
| `ShopAccessRegistry` | `api.access` | 服务端 | 商品条件解锁 / 隐藏策略（API 1.6） |
| `QuoteEligibility` | `api.catalog` | 服务端 | **活动防套利资格快照 `snapshot(scope)` 与全服报价刷新 `refreshQuotes()`（API 1.9）** |
| `EconomyExtensions` | `api.eco` | 服务端 | **动态报价、国库清算、出货箱修正与购物城受控调库（API 1.9）** |
| `ShopModules` | `api.client` | 仅客户端 | 商店功能导航与拓展目录的附属内容页 / 二级界面（API 1.1） |
| `AdminExtensions` | `api.client` | 仅客户端 | 管理页顶部动作按钮、内嵌管理页与 **拓展目录曝光 `exposeInDirectory`（API 1.6/1.7/1.9）** |
| `HomeWidgets` / `HomeWidgetKit` | `api.client` | 仅客户端 | **发现首页与个人页模块化小组件注册与开箱包装套件（API 1.9）** |
| `HomeSpotlightApi` | `api.client` | 仅客户端 | **发现首页大卡片活动展位轮播与防剧透快照摘要（API 1.9）** |
| `ItemPresentationApi` / `ItemContextMenuApi` / `ShopOverlayApi` | `api.client` | 仅客户端 | 商品展示覆写、统一右键菜单与批量工具条、全局 Skija 浮层（API 1.8） |

---

## 4. 返回码（`ApiErrorCode`）

| 码 | 含义 | 调用方处理建议 |
| --- | --- | --- |
| `NONE` | 成功 | — |
| `INVALID_ARGUMENT` | 参数非法（空 UUID / 负数 / 空 `requestId`） | 修正参数，勿重试 |
| `UNKNOWN_PLAYER` | 该 UUID 无账户记录 | 确认玩家进过服务器 |
| `WRONG_THREAD` | 非服务端主线程 | 通过 `server.execute(...)` 投递主线程 |
| `INSUFFICIENT_FUNDS` | 余额不足 | 提示玩家，勿重试 |
| `LIMIT_EXCEEDED` | 达到余额上限 | 可改发邮件奖励 |
| `DUPLICATE_REQUEST` | 幂等键已消费 | 视为已发放成功，严禁换 key 重试 |
| `MAILBOX_FULL` | 邮箱已满 | 提示玩家清理邮箱 |
| `PLAYER_OFFLINE` | 操作要求玩家在线 | 玩家上线后再触发 |
| `PRICE_CHANGED` | 单价与查询时不一致 | 重新查询最新报价后再交易 |
| `SOLD_OUT` | 售罄 / 份额满 / 被策略拒收 | 刷新库存或状态 |
| `NO_PERMISSION` | 无管理员权限或未解锁密码锁 | 走 `adminAuth().requireUnlockedAdmin(player)` |
| `DISABLED` | 目标功能未启用 | 检查对应开关 |
| `INTERNAL_ERROR` | 内部异常 | 查服务端日志 `module_shop_api` |

---

## 5. 典型用法

### 5.1 幂等发奖（每日任务 / 里程碑）

```java
ApiResult<Void> r = ModuleShopApi.reward().grantOnce(
        player.getUUID(),
        "mytasks:daily-" + LocalDate.now() + ":" + taskId,
        List.of(new ItemStack(Items.DIAMOND, 3)),
        100L,
        "每日任务：" + taskId);
```

### 5.2 自动跟随服务器活跃货币收发款（API 1.5+）

```java
ApiResult<Long> debit = ModuleShopApi.economy().takeActive(uuid, 200L, "盲仓门票");
if (debit.isOk()) {
    ModuleShopApi.economy().addActive(uuid, 500L, "盲仓奖金");
}
```

### 5.3 离线奖励邮件与自定义账单流水

```java
ModuleShopApi.mail().sendItemMail(uuid, "离线奖励", "上线后领取", List.of(new ItemStack(Items.EMERALD, 5)));
ModuleShopApi.history().record(uuid, "my_addon_buy", "我的附属", -200L, "兑换限定道具");
```

---

## 6. 红线清单（不要做的事）

- ❌ 不要尝试引用 `ShopManager`、`ShopSavedData`、`PlayerAccount`、`ClientShopData` 等闭源内部类（不在 `-api.jar` 中，无兼容保证）。
- ❌ **严禁在专用服务端（Dedicated Server）加载 `api.client.**` 或 `io.github.humbleui.skija.*` 类**：客户端注册必须隔离在独立的 `@EventBusSubscriber(..., value = Dist.CLIENT)` 类中。
- ❌ 不要在 `PriceQuoteModifier.quote` 或 `ShippingModifier.evaluate` 中执行扣专注点、改库存等副作用（预览与快照会高频调用；副作用必须放到 `onUnitAccepted` 或 `afterSettle`）。
- ❌ 不要用编译期常量 `ApiVersion.API_VERSION` 做运行期版本判断（`javac` 会内联常量）；请使用 `ApiVersion.atLeast(1, 10)`。

---

## 7. 权限模型与版本兼容

- **权限分级**：玩家自操作（`PLAYER`）、服务端附属主线程写入（`SYSTEM`）、管理员写操作（`ADMIN`，必须用 `ModuleShopApi.adminAuth().requireUnlockedAdmin(player)` 鉴权）。
- **兼容承诺**：`1.x` 主版本内**只增不改**；对旧版 `1.x` 编译的附属在新版 `Module-Shop` 上无需重编即可运行。无附属注册时所有扩展点均为 `volatile` 空快照零开销短路。

---

## 8. 事件 API（`ModuleShopApi.events()`）

所有事件仅在业务事务提交成功后发布，不可取消，且单个监听器异常不会影响已提交的事务或其他监听器：

| 事件 | 触发时机 | 核心字段 |
| --- | --- | --- |
| `BalanceChangedEvent` | 余额增减提交后 | `playerId, oldBalance, newBalance, delta, reason` |
| `MailCreatedEvent` | 创建邮件后 | `playerId, source, money, itemCount, title` |
| `RewardGrantedEvent` | `grantOnce` 成功 | `playerId, requestId, money, itemCount, reason` |
| `PurchaseCompletedEvent` | 每日商店 / 购物城成交 | `playerId, source, itemId, item, count, totalPaid` |
| `SellCompletedEvent` | 每日收购成交 | `playerId, source, itemId, item, count, totalEarned` |
| `AuctionBidPlacedEvent` | 拍卖出价成功 | `playerId, auctionId, amount` |
| `DemandCreatedEvent` | 求购单创建成功 | `playerId, demandId, rewardMoney, lineCount` |
| `StallListedEvent` | 玩家摊位上架成功 | `playerId, stallIndex, stack, count, price` |
| `SignInCompletedEvent` | 签到完成 | `playerId, day, streak, money` |
| `ShopCatalogChangedEvent` | 目录增删改 / 重载（API 1.6） | `scope, kind, affectedEntryIds` |
| **`ShippingSettledEvent`** | **出货箱权威结算提交后（API 1.9）** | **`playerId, gameDay, totalPayout, specialtyPayout, totalItemsCount, physicalPayouts, lines`** |

---

## 9. 客户端扩展点：拓展目录页面、液态玻璃 `ShopTheme` 与 UI v2（API 1.1–1.3 / 1.9）

```java
// 仅在客户端（Dist.CLIENT）的 FMLClientSetupEvent 中注册：
ShopModules.registerPage("my_addon_main",
        () -> Component.translatable("tab.my_addon.main"),
        MyAddonPage::new,
        MyAddonFallbackScreen::new);
```

- **`AddonPageHost`**：提供 `screen()`、`font()`、`registerInput(EditBox)`、`textTooltip(Component)`、`balance()`、`currencyName()`、`items()`（物品图标层）、`physicalCurrencyEnabled()` / `activeCurrency()` / `activeBalance()`，以及 **`openModule(String moduleId)`**（支持内置模块键如 `"home"` / `"personal"` / `"extensions"` / `"mall"` / `"daily"` / `"buyback"` 及任意附属注册 ID）。
- **Apple WWDC25 五层级液态玻璃 & visionOS 实景空间玻璃 `ShopTheme`（API 1.9 / 2.1.1 光学强化）**：
  - 2.1.x 已统一为浅色 / 深色双态 + 5 套官方液态玻璃壁纸（含「实景透视」实时 3D 游戏背景）+ 双层自定义壁纸；请每帧实时读取 `ShopTheme.text()` / `text2()` / `text3()` / `dark()` 与 `ShopTheme.adaptiveAccent(color)`（2.1.1 强化为深色提亮 `46%`、浅色压实 `38%`，稳过 WCAG 2.1 AA），勿缓存到静态字段。
  - **四档字重**：`ShopTheme.regular()`（400）、`medium()`（500）、`semibold()`（600）、`bold()`（700），配合 `V2.text / medium / semibold / bold`。
  - **8u 同心栅格常量**：`ShopTheme.WINDOW_RADIUS` (`20`)、`GAP` (`8`)、`CARD_R` (`12`)、`STAGE_PAD` (`6`)、`STAGE_CARD_R` (`6`)、`CTRL_GAP` (`5`)、`DOCK_H` (`24`)。
  - **五层级玻璃表面绘制 + visionOS 自动承接**：`glassPill`（Tier 1 悬浮胶囊）、`clearCard`（Tier 2 清透卡）、`glassCard`（Tier 3 柔雾卡）、`contentStage` + `stageCard`（Tier 4 统一舞台与内层轻卡，杜绝玻璃叠玻璃）、`popupPanel` / `dialogPanel`（Tier 5 强隔离弹窗）。当玩家切换至「实景透视」壁纸时，`clearCard` / `glassCard` / `contentStage` 会自动转为 visionOS 内嵌凹槽（`spatialWell`），第三方附属无需任何额外判断即可原生适配。
  - 完整设计思路、L0–L3 光学分层、弹窗/容器规范与 AI 速查决策树请见专册：[ui-design-spec.md](ui-design-spec.md)。
- **UI v2 绘制套件（已打入 `-api.jar`）**：`V2`（含 `V2.footInStage`、`V2.segmentedRight`、`V2.tag`、`V2.button`）、`Draw`、`Text`、`ListTable`、`ItemOverlay`、`ItemNames`、`SkiaTextField`、`ScrollController`、`Button`、`Motion`。

---

## 10. 商店目录、购物城分类、访问策略与防套利资格（API 1.6 / 1.9）

- **稳定条目 ID**：每件商品拥有跨重排/改价不变的 `entryId`；长期配置与绑定一律存 `entryId`。
- **只读目录与购物城分类（`ShopCatalogApi`）**：
  - `entries(ShopScope)` / `find(ShopScope, entryId)` 返回 `CatalogEntryView`（API 1.9 扩展含 `maxStock()`、`bundleCount()`、`permanentLimit()`）。
  - **`categories(ShopScope)`**：返回当前市场配置的自定义分类映射（`categoryId -> displayName`）；每日商店/每日收购或未配置分类时返回空表，绝不猜测伪造。
  - **`entryCategoryIds(ShopScope, String entryId)`**：返回指定商品归属的自定义分类 ID 集合。
  - 外部条件变化后调用 `invalidatePlayerView(uuid)` 或 `invalidateAllViews()` 刷新快照。
- **访问策略（`ShopAccessPolicy` / `ShopAccessRegistry`）**：返回 `AccessDecision.ALLOW`、`AccessDecision.locked(Component)` 或 `AccessDecision.HIDDEN`（`HIDDEN` 优先于 `LOCKED`，异常按 fail-open 放行）。
- **活动防套利资格校验（`QuoteEligibility`，API 1.9）**：
  - `QuoteEligibility.snapshot(ShopScope)` 在服务端主线程一次性构建 O(1) 预索引快照，随后对批量条目调用 `snap.check(entryId, stack)` 返回 `NONE` / `MISSING` / `MIXED_PAYMENT` / `REVERSE_TRADE`（覆盖反向市场与出货箱规则）。
  - 活动启停或批量改价后调用 `QuoteEligibility.refreshQuotes()`，一次性递增行情版本、清缓存并向全服在线玩家广播最新快照。

---

## 11. 管理端扩展、拓展目录曝光与强鉴权（API 1.6 / 1.7 / 1.9）

```java
// 1. 在每日商店 / 每日收购 / 购物城管理页顶栏挂动作按钮（API 1.6）
AdminExtensions.registerAdminAction(
        "my_addon_tags",
        () -> Component.translatable("gui.my_addon.tags"),
        EnumSet.of(AdminExtensions.AdminMode.MALL),
        ctx -> Minecraft.getInstance().setScreen(new MyTagScreen(ctx.parentScreen())));

// 2. 在管理页「选择模块」下拉注册内嵌管理页（API 1.7）
AdminExtensions.registerAdminPage(
        "my_addon_admin",
        () -> Component.translatable("gui.my_addon.admin_title"),
        MyAddonAdminPage::new);

// 3. 将该管理页一并展示在「拓展目录」中，仅对管理员可见并联动密码锁（API 1.9）
AdminExtensions.exposeInDirectory("my_addon_admin");
```

服务端处理任何管理写操作包时，开头必须执行：

```java
if (!ModuleShopApi.adminAuth().requireUnlockedAdmin(player)) return;
```

---

## 12. 商品展示、右键菜单、浮层、媒体库与模板扩展（API 1.8 速查）

| 接口 / 类 | 所在包 | 核心能力 |
| --- | --- | --- |
| `EntryKey` / `BlueprintKey` / `BlueprintFingerprintRegistry` | `api.identity` | 单品级与同款蓝图级双正交身份及自定义 NBT 指纹提取 |
| `ItemPresentationApi` | `api.client` | 按优先级覆写已揭示商品名称、展示图 `mediaId` 与详情标识（未翻牌每日商品自动防剧透） |
| `ItemContextMenuApi` | `api.client` | 向统一右键菜单注入动作/子菜单；向顶栏「多选」工具条注入批量操作 |
| `ShopOverlayApi` | `api.client` | 在顶层 Skija 通道绘制悬停图文卡片或自定义浮层 |
| `ShopMediaApi` / `ClientShopMediaApi` | `api.media` / `api.client` | SHA-256 去重媒体库、GC 引用登记、客户端选图上传与只读借用 `Image` |
| `TemplateExtensionApi` | `api.template` | 随 `.mshop` 模板一键导出/导入附属配置段与引用媒体 |

---

## 13. 首页小组件与大卡片展位（API 1.9.0）

API 1.9.0 在 `cn.autoforged.module_shop.api.client` 提供三组首页扩展接口：

1. **`HomeWidgets` + `HomeWidget`**：将模块化小组件注册到商店首页与个人页画布，支持玩家右键切换尺寸（`SMALL` / `MEDIUM` / `LARGE` 等）、拖拽排布与自定义右键快捷菜单。
2. **`HomeWidgetKit`（推荐包装层）**：提供链式构造器 `HomeWidgetKit.builder(id)` 与开箱即用的 Apple Bento 绘图原语（`header`、`pill`、`progressBar`、`iconBox`、`metricCard`），十几行代码即可做出与内置卡片风格完全一致的响应式小组件。
3. **`HomeSpotlightApi`**：向发现首页的大卡片主展位注册 1~N 个轮播活动卡片，并通过 `visibleOffers(module, entryIds)` 基于当前玩家最新可见快照自动计算领衔商品与防剧透价格。

> 完整尺寸规范、双画布说明、可直接复制运行的示例代码与独立附属工程模板，请见专册：[home-widgets-guide.md](home-widgets-guide.md)。

---

## 14. 经济引擎扩展钩子 `api.eco` 与出货结算事件（API 1.9.0）

### 14.1 统一注册中心：`EconomyExtensions`

所有服务端经济钩子均通过 `EconomyExtensions` 线程安全注册（`id` 须匹配 `[a-z0-9_]{1,48}`，同 `id` 重复注册覆盖旧实例，返回 `AutoCloseable` 注销句柄）：

- `registerPriceQuoteModifier(id, mod)`：动态报价、批量积分总价、交易上限与出售物品过滤（按 `priority()` 升序链式执行；推荐活动类用 `priority = 5`，生态/国库类用 `priority = 10`）。
- `registerTreasuryClearingHook(id, hook)`：覆盖 `MALL_BUY` / `DAILY_SHOP_BUY` / `DAILY_BUYBACK_SELL` / `BUYBACK_ALL_BONUS` / `SHIPPING_SETTLE` / `AUCTION_*` / `STALL_*` / `EXCHANGE_*` / `SYSTEM_*` 等 13 类通道的结算前裁决（`beforeSettle`：`allow` / `deny` / `cap` / `adjustTax`）、可用预算查询（`availableOutflowBudget`）、结算后入账（`afterSettle`）与定时补货目标调节（`resolveMallRestockTarget`）。
- `registerShippingModifier(id, mod)`：出货箱 5 步无副作用预估与权威逐件修正（`beginShippingPass` → `evaluate` → `onUnitAccepted` → `endShippingPass` → 发布 `ShippingSettledEvent`）。
- `notifyQuotesChanged()` / `quoteRevision()`：通知动态行情变更并刷新快照。
- `adjustMallStock(entryId, delta, minStock, maxStock)`：服务端主线程受控调节有限库存购物城货架库存（不满足条件返回 `-1`）。

### 14.2 多语言徽标与提示协议（`i18n:`）

`PriceQuoteResult` / `ShippingModifierResult` 的 `badge`、`marketHint` 与 `rejectReason` 均支持 `i18n:<翻译键>` 或带参格式 `i18n:<翻译键>|<参数1>|<参数2>`，客户端自动按玩家语言渲染。

```java
EconomyExtensions.registerPriceQuoteModifier("my_addon_promo", new PriceQuoteModifier() {
    @Override
    public int priority() {
        return 5;
    }

    @Override
    public PriceQuoteResult quote(PriceQuoteContext ctx) {
        if (ctx.scope() == TradeScope.DAILY_BUYBACK && isBoosted(ctx.entryId())) {
            return PriceQuoteResult.builder()
                    .priceMultiplier(1.20D)
                    .marketHint("i18n:hint.my_addon.boost|+20%")
                    .build();
        }
        return PriceQuoteResult.unchanged();
    }
});
```
