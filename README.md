# Module Shop API

Module Shop 面向第三方附属开发者的独立、公开 API 仓库。

本仓库仅分发 **API Components**：公共接口、事件、DTO、随 API 制品分发的辅助 UI 适配类与公开 API 文档。上述内容均按 [MIT License](LICENSE) 授权，可自由用于商业或非商业附属开发；第三方附属可自行选择许可证。Module Shop 完整模组本体采用 All Rights Reserved，不包含在本仓库中，也不由本仓库的 Maven 坐标提供。

## 当前版本（2.1.0）

| Module-Shop 模组 | Minecraft / 平台 | 公共 API | Maven groupId | Maven artifactId | Maven version |
| --- | --- | --- | --- | --- | --- |
| 2.1.0 | 1.21.1 / NeoForge 21.1.248 | 1.9.0 | `cn.autoforged.module_shop` | `module-shop-api-neoforge` | `2.1.0` |
| 2.1.0 | 1.20.1 / Forge 47.4.9 | 1.9.0 | `cn.autoforged.module_shop` | `module-shop-api-forge` | `2.1.0` |
| 2.1.0 | 26.3 / NeoForge 26.3.0.119 | 1.9.0 | `cn.autoforged.module_shop` | `module-shop-api-neoforge-26.3` | `2.1.0` |
| 2.1.0 | 26.3 / Fabric Loader 0.19.5+（Fabric API 0.170.0+26.3） | 1.9.0 | `cn.autoforged.module_shop` | `module-shop-api-fabric-26.3` | `2.1.0` |

模组版本与 `ApiVersion.API_VERSION` 相互独立；2.1.0 对应的公共 API 为 **1.9.0**。这些制品是供附属模组**编译期**使用的 API JAR，不是可单独运行的模组；运行期由玩家或服务器已安装的对应平台完整 Module-Shop 2.1.0 提供实现。

> **artifactId 说明**：NeoForge 1.21.1 与 Forge 1.20.1 保留自 2.0.0 起使用的短名称 `module-shop-api-neoforge` / `module-shop-api-forge`。新增的 Minecraft 26.3 平台把平台标识带入 artifactId，避免与 1.21.1 的同名 NeoForge 制品混淆。同一版 Maven 依赖请按实际游戏版本与加载器四选一，不要混用。

### 2.1.0 同步内容

- 公共 MIT API 更新至 **1.9.0**：新增 `HomeWidget` / `HomeWidgets` / `HomeWidgetKit`、`HomeSpotlightApi`、`ShopTheme` 五层级液态玻璃表面绘制 API、`AdminExtensions.exposeInDirectory`、`ShopCatalogApi.categories`、`QuoteEligibility` 与 `api.eco.EconomyExtensions` 等扩展点。
- 覆盖 NeoForge 1.21.1、Forge 1.20.1、NeoForge 26.3、Fabric 26.3 四个平台，各自使用对应平台 2.1.0 Release 的公共 API 制品。
- 2.1.0 起同时在 Maven 与 GitHub Release 中提供二进制包与源码包（`sources` classifier）。
- 2.0.0 的旧制品、旧版本目录与校验文件继续保留；本仓库没有升级或覆盖历史版本。

## Maven 仓库

静态 Maven 仓库（GitHub Pages）：

```text
https://ar-zhe.github.io/module-shop-api/maven/
```

目录遵循标准 Maven 布局，包含 JAR、POM、`maven-metadata.xml`，以及 MD5 / SHA-1 / SHA-256 校验文件。2.1.0 的 `-sources.jar` 以 `sources` classifier 发布，便于 IDE 查看接口源码与中文 Javadoc。

### Gradle（Groovy DSL）

```groovy
repositories {
    maven {
        url = uri('https://ar-zhe.github.io/module-shop-api/maven')
    }
}

dependencies {
    // 按实际的 Minecraft / 加载器版本四选一
    compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge:2.1.0'              // 1.21.1 / NeoForge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-forge:2.1.0'              // 1.20.1 / Forge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge-26.3:2.1.0'      // 26.3 / NeoForge
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-fabric-26.3:2.1.0'        // 26.3 / Fabric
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
    compileOnly("cn.autoforged.module_shop:module-shop-api-neoforge:2.1.0")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-forge:2.1.0")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-neoforge-26.3:2.1.0")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-fabric-26.3:2.1.0")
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
    <version>2.1.0</version>
    <scope>provided</scope>
  </dependency>
  <!-- 其他平台把 artifactId 换为对应坐标：
       module-shop-api-forge、module-shop-api-neoforge-26.3、module-shop-api-fabric-26.3 -->
</dependencies>
```

这些 POM 不声明运行时传递依赖；请在你的模组工程中继续提供 Minecraft、加载器、AtomLib、Fabric API、Skija 等平台或客户端编译依赖，并在加载器元数据中声明 `module_shop` 为必需依赖。API 文档中的示例默认以 NeoForge 1.21.1 为主；其余平台的制品名、加载器元数据及客户端前置可参考上方平台表。

## API 文档（API 1.9.0）

- [公共 API 开发者使用文档](docs/public-api.md)：接入方式、三条硬规则、接口总览、事件、客户端扩展点、目录 / 访问策略、管理端扩展、经济扩展与鉴权。
- [附属 UI 设计规范](docs/ui-design-spec.md)：Apple WWDC25 五层级液态玻璃、`8u` 同心栅格、双色对比度与组件规范。
- [小组件与首页扩展开发指南](docs/home-widgets-guide.md)：`HomeWidget` / `HomeWidgetKit`、`HomeSpotlightApi`、后台拓展目录管理页与独立附属工程模板。

文档由 Module Shop 2.1.0 主线同步并适配为 API 仓库的 MIT 授权与站内链接；完整接口签名与中文 Javadoc 以对应平台 `-sources.jar` 或二进制 API JAR 为准。各平台 API 版本均为 1.9.0，但加载器元数据、客户端事件总线和编译前置不同，请按上方平台表选择制品。

## 制品校验（2.1.0）

| 平台 | Maven 文件 | 大小（字节） | SHA-256 |
| --- | --- | ---: | --- |
| NeoForge 1.21.1 | `module-shop-api-neoforge-2.1.0.jar` | 304443 | `54f226058800600fd5e461925ddac194868f2c8d0a1bf9445bd28ad2332f328b` |
| NeoForge 1.21.1 | `module-shop-api-neoforge-2.1.0-sources.jar` | 117672 | `5dd4fa6dc51774e5e389cab676cfd0ff082879564bf18406203070230718e054` |
| Forge 1.20.1 | `module-shop-api-forge-2.1.0.jar` | 306834 | `1050d317e158be5b94ca57941eb05b1198a2f8c909a41432ce37bad15aaeae2b` |
| Forge 1.20.1 | `module-shop-api-forge-2.1.0-sources.jar` | 117640 | `96a41acd8f649f88d8e21ca6fa7df4f46332607feda14338fe42a124e62f4495` |
| NeoForge 26.3 | `module-shop-api-neoforge-26.3-2.1.0.jar` | 318411 | `9e764cc24562ca33b21c9883a9af81c50249967edb74fccd7af1337ccafecf34` |
| NeoForge 26.3 | `module-shop-api-neoforge-26.3-2.1.0-sources.jar` | 117618 | `7a9babb8a1a423ad81611897004253ec9785c7133adb1dde9e21eead07ae2d83` |
| Fabric 26.3 | `module-shop-api-fabric-26.3-2.1.0.jar` | 323589 | `b8a5f00e5a06c8a1ca49a2749c7b829fa44fa5f2035eccf29d9cd9f70ea2c09d` |
| Fabric 26.3 | `module-shop-api-fabric-26.3-2.1.0-sources.jar` | 120118 | `a92e31a00206cbf06a314bba0dab3471f5962b1224e596a022ba396dddac2ced` |

每个 2.1.0 JAR 内均包含 `META-INF/LICENSE-MODULE-SHOP-API`（MIT）；源码包还包含对应平台的 `ApiVersion.java`，其 `API_VERSION` 为 `1.9.0`。同一版本的 `.jar`、`.pom`、`maven-metadata.xml` 及 `-sources.jar` 均发布配套校验文件，GitHub Release 另附 `SHA256SUMS.txt`。

## 目录结构

```text
.
├── LICENSE
├── README.md
├── docs/
│   ├── public-api.md
│   ├── ui-design-spec.md
│   └── home-widgets-guide.md
└── maven/
    └── cn/autoforged/module_shop/
        ├── module-shop-api-neoforge/           # 2.0.0、2.1.0
        ├── module-shop-api-forge/              # 2.0.0、2.1.0
        ├── module-shop-api-neoforge-26.3/      # 2.1.0
        └── module-shop-api-fabric-26.3/        # 2.1.0
```

## 许可

本仓库及其中 API 制品采用 [MIT License](LICENSE)，版权人为 Ar Zhe 与 ChatMiao。完整模组本体、内部实现与专有资源不在本仓库的授权或分发范围内；需要运行 Module Shop 时，请从官方渠道获取完整模组，并遵守其 All Rights Reserved 许可。

## 维护者：发布新版本

1. 在 Module Shop 对应平台分支完成构建与测试，生成该平台的 `-api.jar` 与 `-api-sources.jar`。
2. 核对 JAR 只含公共 API、随 API 分发的 UI 适配类与 MIT 许可文件，确认 `ApiVersion.API_VERSION` 与发布说明一致。
3. 将 JAR 以 `module-shop-api-<平台>-<版本>.jar` / `-sources.jar` 发布到该版本的 Maven 目录；同步更新 POM、artifact 级与 version 级 `maven-metadata.xml`、MD5 / SHA-1 / SHA-256 校验文件。
4. 更新 README 的平台表、校验表与 API 文档，提交并推送 `main`。
5. 等待 GitHub Pages 部署后匿名验证 JAR、源码包、POM、元数据与文档；随后创建同名 GitHub Release 并上传二进制、源码包与 `SHA256SUMS.txt`，不得覆盖历史版本。
