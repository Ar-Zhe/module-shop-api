# Module Shop API

Module Shop 面向第三方附属开发者的独立、公开 API 仓库。

本仓库仅分发 **API Components**：公共接口、事件、DTO、随 API 制品分发的辅助 UI 适配类与公开 API 文档。上述内容均按 [MIT License](LICENSE) 授权，可自由用于商业或非商业附属开发；第三方附属可自行选择许可证。Module Shop 完整模组本体采用 All Rights Reserved，不包含在本仓库中，也不由本仓库的 Maven 坐标提供。

## 当前版本（2.1.2 · 100% 兼容 Module-Shop 2.1.3）

| Module-Shop 模组 | Minecraft / 平台 | 公共 API | Maven groupId | Maven artifactId | Maven version |
| --- | --- | --- | --- | --- | --- |
| 2.1.2 / 2.1.3 | 1.21.1 / NeoForge 21.1.248 | 1.10.0 | `cn.autoforged.module_shop` | `module-shop-api-neoforge` | `2.1.2` |
| 2.1.2 / 2.1.3 | 1.20.1 / Forge 47.4.9 | 1.10.0 | `cn.autoforged.module_shop` | `module-shop-api-forge` | `2.1.2` |
| 2.1.2 / 2.1.3 | 26.3 / NeoForge 26.3.0.119 | 1.10.0 | `cn.autoforged.module_shop` | `module-shop-api-neoforge-26.3` | `2.1.2` |
| 2.1.2 / 2.1.3 | 26.3 / Fabric Loader 0.20.1（Fabric API 0.170.0+26.3） | 1.10.0 | `cn.autoforged.module_shop` | `module-shop-api-fabric-26.3` | `2.1.2` |

模组版本与 `ApiVersion.API_VERSION` 相互独立；**2.1.2 与 2.1.3 对应的公共 API 均为 `1.10.0`**（运行期请使用 `ApiVersion.atLeast(1, 10)` 检测，1.x 主版本内 100% 向后兼容 `1.9.0` 及更早附属）。这些制品是供附属模组**编译期**使用的 API JAR，不是可单独运行的模组；运行期由玩家或服务器已安装的对应平台完整 Module-Shop 2.1.2 / 2.1.3 提供实现。

> **2.1.3 兼容说明**：`Module-Shop 2.1.3` 仅包含本体前端多选与单购弹窗互斥修复、购物城整模组导入批次/总池上限拆分与顶栏窄宽图标细节打磨，**四平台公共 API（1.10.0）字节码与源码较 `2.1.2` 100% 零变动**。为保持 Maven 仓库精简与元数据稳定，本仓库不重复发布 `2.1.3` 坐标；面向 `2.1.2` 或 `2.1.3` 的第三方附属统一继续依赖下方 `2.1.2` Maven 坐标即可，无需重新编译。

> **artifactId 说明**：NeoForge 1.21.1 与 Forge 1.20.1 保留自 2.0.0 起使用的短名称 `module-shop-api-neoforge` / `module-shop-api-forge`。Minecraft 26.3 平台把版本标识带入 artifactId，避免与 1.21.1 的同名 NeoForge 制品混淆。同一版 Maven 依赖请按实际游戏版本与加载器四选一，不要混用。

### 2.1.2 同步内容

- 公共 MIT API 升级至 **1.10.0**：落地类 iOS WidgetKit 声明式自动小组件规范——新增 `HomeWidget.Surface`（发现首页 / 个人总览双画布自由投放）、`HomeWidget.Category`（六大语义分类与默认画布自动路由）、`supportedSurfaces()` / `defaultSurfaces()` / `defaultSizeFor(Surface)` / `description()` / `Context.surface()`、`HomeWidgets.visibleFor(Surface)` 与 `HomeWidgetKit.emptyState(...)`；宿主自动按声明严筛尺寸菜单与跨画布一键投放。
- 同步 **iOS 26 液态玻璃 + visionOS 实景透视空间玻璃**双模式光学体系与 `ShopTheme` WCAG AA 自适应对比度升级；第三方通过 `ShopTheme` / `V2` / `HomeWidgetKit` 公开 API 零成本自动继承双模式视觉。
- 覆盖 NeoForge 1.21.1、Forge 1.20.1、NeoForge 26.3、Fabric 26.3 四个平台，全量提供二进制包与源码包（`sources` classifier，含中文 Javadoc）。
- 新增按功能域拆分的完整速查手册 [`docs/api-guide-by-category.md`](docs/api-guide-by-category.md)（按星币、邮件、小组件、商品目录、交易事件、经济钩子、权限后台、客户端页签与 UI 规范 13 大类整理）。
- 历史版本 `2.0.0`、`2.1.0` 的制品、目录与校验文件完整保留，未覆盖任何旧版本。

## Maven 仓库

静态 Maven 仓库（GitHub Pages）：

```text
https://ar-zhe.github.io/module-shop-api/maven/
```

目录遵循标准 Maven 布局，包含 JAR、POM、`maven-metadata.xml`，以及 MD5 / SHA-1 / SHA-256 校验文件。`-sources.jar` 以 `sources` classifier 发布，便于 IDE 查看接口源码与中文 Javadoc。

### Gradle（Groovy DSL）

```groovy
repositories {
    maven {
        url = uri('https://ar-zhe.github.io/module-shop-api/maven')
    }
}

dependencies {
    // 按实际的 Minecraft / 加载器版本四选一
    compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge:2.1.2'              // 1.21.1 / NeoForge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-forge:2.1.2'              // 1.20.1 / Forge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge-26.3:2.1.2'      // 26.3 / NeoForge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-fabric-26.3:2.1.2'        // 26.3 / Fabric
}
```

### Gradle（Kotlin DSL）

```kotlin
repositories {
    maven {
        url = uri("https://ar-zhe.github.io/module-shop-api/maven")
    }
}

dependencies {
    compileOnly("cn.autoforged.module_shop:module-shop-api-neoforge:2.1.2")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-forge:2.1.2")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-neoforge-26.3:2.1.2")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-fabric-26.3:2.1.2")
}
```

### Maven

```xml
<repositories>
  <repository>
    <id>module-shop-api</id>
    <url>https://ar-zhe.github.io/module-shop-api/maven/</url>
  </repository>
</repositories>

<dependencies>
  <dependency>
    <groupId>cn.autoforged.module_shop</groupId>
    <artifactId>module-shop-api-neoforge</artifactId>
    <version>2.1.2</version>
    <scope>provided</scope>
  </dependency>
  <!-- 其他平台把 artifactId 换为对应坐标：
       module-shop-api-forge、module-shop-api-neoforge-26.3、module-shop-api-fabric-26.3 -->
</dependencies>
```

这些 POM 不声明运行时传递依赖；请在你的模组工程中继续提供 Minecraft、加载器、AtomLib、Fabric API、Skija 等平台或客户端编译依赖，并在加载器元数据中声明 `module_shop` 为必需依赖。API 文档中的示例默认以 NeoForge 1.21.1 为主；其余平台的制品名、加载器元数据及客户端前置可参考上方平台表。

## API 文档（API 1.10.0）

- [按功能域分类型调用指南](docs/api-guide-by-category.md)（[在线网页版](https://chatmiao.cn/projects/module-shop-api)）：按接入矩阵、星币经济、邮件投递、首页/个人页小组件、交易签到、商品目录与访问策略、动态经济钩子、事件、展示与菜单、后台管理、客户端页签、UI 规范与错误码 13 大类组织。
- [公共 API 开发者使用文档](docs/public-api.md)：接入方式、三条硬规则、接口总览、事件、客户端扩展点、目录 / 访问策略、管理端扩展、经济扩展与鉴权。
- [附属 UI 设计规范](docs/ui-design-spec.md)：iOS 26 五层级液态玻璃 & visionOS 空间玻璃架构、`8u` 同心栅格、双色对比度与组件规范。
- [小组件与首页扩展开发指南](docs/home-widgets-guide.md)：API 1.10.0 双画布声明式 `HomeWidget` / `HomeWidgetKit`、`HomeSpotlightApi`、后台拓展目录管理页与独立附属工程模板。

文档由 Module Shop 2.1.2 主线同步并适配为 API 仓库的 MIT 授权与站内链接；完整接口签名与中文 Javadoc 以对应平台 `-sources.jar` 或二进制 API JAR 为准。各平台 API 版本均为 1.10.0，但加载器元数据、客户端事件总线和编译前置不同，请按上方平台表选择制品。

## 制品校验（2.1.2）

| 平台 | Maven 文件 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| NeoForge 1.21.1 | `module-shop-api-neoforge-2.1.2.jar` | 314657 | `74741f8d205c43bc3dc729d93cda900dc587235fff87d41e404199ceb6454fb8` |
| NeoForge 1.21.1 | `module-shop-api-neoforge-2.1.2-sources.jar` | 122998 | `a138959aff698c195b70396f39a75af615eb4f28c93a4cf4458459375c9acb7c` |
| Forge 1.20.1 | `module-shop-api-forge-2.1.2.jar` | 317014 | `693325ba75a1bb050d83f390491cc35c934290958d593e0fa4f47853fed57633` |
| Forge 1.20.1 | `module-shop-api-forge-2.1.2-sources.jar` | 122973 | `54c571b0018d72c4d01dac7bf225867878de018af566ea6b8462b41f1f7d27b3` |
| NeoForge 26.3 | `module-shop-api-neoforge-26.3-2.1.2.jar` | 328843 | `0ed3e26647034e7487adbf47a12645ef2dc1dd0188bda2e4e3edf277e12ed39f` |
| NeoForge 26.3 | `module-shop-api-neoforge-26.3-2.1.2-sources.jar` | 122944 | `0fcf69d25971c8dac4c753195bc455df63a5cd6538e43c303590a6f2aa665745` |
| Fabric 26.3 | `module-shop-api-fabric-26.3-2.1.2.jar` | 333969 | `31e6b199203a911efe4276228296e64c46be34a7dec61ff282447d35ba706a48` |
| Fabric 26.3 | `module-shop-api-fabric-26.3-2.1.2-sources.jar` | 125444 | `0325013567c3d37bf51a04bf178b54fe8242787b9cafac3adc962fcd8b6e995a` |

每个 2.1.2 JAR 内均包含 `META-INF/LICENSE` 与 `META-INF/LICENSE-MODULE-SHOP-API`（MIT）；源码包包含对应平台的 `ApiVersion.java`，其 `API_VERSION` 为 `1.10.0`。同一版本的 `.jar`、`.pom`、`maven-metadata.xml` 及 `-sources.jar` 均发布配套校验文件，GitHub Release 另附 `SHA256SUMS.txt`。

## 目录结构

```text
.
├── LICENSE
├── README.md
├── docs/
│   ├── api-guide-by-category.md
│   ├── public-api.md
│   ├── ui-design-spec.md
│   └── home-widgets-guide.md
└── maven/
    └── cn/autoforged/module_shop/
        ├── module-shop-api-neoforge/           # 2.0.0、2.1.0、2.1.2
        ├── module-shop-api-forge/              # 2.0.0、2.1.0、2.1.2
        ├── module-shop-api-neoforge-26.3/      # 2.1.0、2.1.2
        └── module-shop-api-fabric-26.3/        # 2.1.0、2.1.2
```

## 许可

本仓库及其中 API 制品采用 [MIT License](LICENSE)，版权人为 Ar Zhe 与 ChatMiao。完整模组本体、内部实现与专有资源不在本仓库的授权或分发范围内；需要运行 Module Shop 时，请从官方渠道获取完整模组，并遵守其 All Rights Reserved 许可。

## 维护者：发布新版本

1. 在 Module Shop 对应平台分支完成构建与测试，生成该平台的 `-api.jar` 与 `-api-sources.jar`。
2. 核对 JAR 只含公共 API、随 API 分发的 UI 适配类与 MIT 许可文件，确认 `ApiVersion.API_VERSION` 与发布说明一致。
3. 将 JAR 以 `module-shop-api-<平台>-<版本>.jar` / `-sources.jar` 发布到该版本的 Maven 目录；同步更新 POM、artifact 级与 version 级 `maven-metadata.xml`、MD5 / SHA-1 / SHA-256 校验文件。
4. 更新 README 的平台表、校验表与 API 文档，提交并推送 `main`。
5. 等待 GitHub Pages 部署后匿名验证 JAR、源码包、POM、元数据与文档；随后创建同名 GitHub Release 并上传二进制、源码包与 `SHA256SUMS.txt`，不得覆盖历史版本。
