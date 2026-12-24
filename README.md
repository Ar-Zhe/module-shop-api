# Module Shop API

Module Shop 面向第三方附属开发者的独立、公开 API 仓库。

本仓库仅分发 **API Components**：公共接口、事件、DTO、随 API 制品分发的辅助 UI 适配类与公开 API 文档。上述内容均按 [MIT License](LICENSE) 授权，可自由用于商业或非商业附属开发；第三方附属可自行选择许可证。Module Shop 完整模组本体采用 All Rights Reserved，不包含在本仓库中，也不由本仓库的 Maven 坐标提供。

## 当前版本

| Module-Shop 模组 | Minecraft / 加载器 | 公共 API | Maven groupId | Maven artifactId | Maven version |
| --- | --- | --- | --- | --- | --- |
| 2.0.0 | 1.21.1 / NeoForge 21.1.248 | 1.8.0 | `cn.autoforged.module_shop` | `module-shop-api-neoforge` | `2.0.0` |
| 2.0.0 | 1.20.1 / Forge 47.4.9 | 1.8.0 | `cn.autoforged.module_shop` | `module-shop-api-forge` | `2.0.0` |

模组版本与 `ApiVersion.API_VERSION` 相互独立；本制品是供附属模组**编译期**使用的 API JAR，不是可单独运行的模组。运行期由玩家或服务器已安装的完整 Module-Shop 2.0.0 提供实现。

## Maven 仓库

静态 Maven 仓库（GitHub Pages）：

```text
https://ar-zhe.github.io/module-shop-api/maven/
```

目录遵循标准 Maven 布局，包含 JAR、POM、`maven-metadata.xml`，以及 SHA-1 / SHA-256 / MD5 校验文件。

### Gradle（Groovy DSL）

```groovy
repositories {
    maven {
        url = uri('https://ar-zhe.github.io/module-shop-api/maven')
    }
}

dependencies {
    // 二选一：按你的 Minecraft / 加载器版本选择
    compileOnly 'cn.autoforged.module_shop:module-shop-api-neoforge:2.0.0'
    // compileOnly 'cn.autoforged.module_shop:module-shop-api-forge:2.0.0'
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
    compileOnly("cn.autoforged.module_shop:module-shop-api-neoforge:2.0.0")
    // compileOnly("cn.autoforged.module_shop:module-shop-api-forge:2.0.0")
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
    <version>2.0.0</version>
    <scope>provided</scope>
  </dependency>
  <!-- Forge：artifactId 改为 module-shop-api-forge -->
</dependencies>
```

这些 POM 不声明运行时传递依赖；请在你的模组工程中继续提供 Minecraft、加载器、AtomLib、Skija 等平台或客户端编译依赖。并在加载器元数据中声明 `module_shop` 为必需依赖，详见 API 文档。

## API 文档

- [公共 API 开发者使用文档](docs/公共API-使用文档.md)：接入方式、三条硬规则、接口总览、事件、客户端扩展点、目录 / 访问策略、管理端扩展与鉴权。
- 文档正文覆盖 API 1.0–1.6；API 1.7 / 1.8 新增扩展点的准确签名请查看本仓库 JAR 内 `cn.autoforged.module_shop.api` 的公共类型与成员。

## 制品校验

| 文件 | 大小（字节） | SHA-256 |
| --- | ---: | --- |
| `module-shop-api-neoforge-2.0.0.jar` | 200911 | `8c1ea17ce4ca27bbb1badd2f16d8621f65aaac2f102afc3803021ee32219bbc3` |
| `module-shop-api-forge-2.0.0.jar` | 202376 | `642f0822d6f9e36f9cc7c7b3efa45eb83547eb16dd9adf12e00c99f1fc719ff5` |

每个 JAR 内均包含 `META-INF/LICENSE-MODULE-SHOP-API`。

## 目录结构

```text
.
├── LICENSE
├── README.md
├── docs/
│   └── 公共API-使用文档.md
└── maven/
    └── cn/autoforged/module_shop/
        ├── module-shop-api-neoforge/2.0.0/
        └── module-shop-api-forge/2.0.0/
```

## 许可

本仓库及其中 API 制品采用 [MIT License](LICENSE)，版权人为 Ar Zhe 与 ChatMiao。完整模组本体、内部实现与专有资源不在本仓库的授权或分发范围内；需要运行 Module Shop 时，请从官方渠道获取完整模组，并遵守其 All Rights Reserved 许可。

## 维护者：发布新版本

1. 在 Module Shop 对应平台分支完成构建与测试，生成带 `-api` classifier 的 JAR。
2. 核对 JAR 只含公共 API 与随 API 分发的 UI 适配/许可文件，确认内嵌 MIT 许可与校验值。
3. 将 JAR 以 `module-shop-api-<loader>-<version>.jar` 发布到该版本的 Maven 目录，同时更新 POM、`maven-metadata.xml` 和校验文件。
4. 更新本 README 的版本表、校验表与文档；提交并推送 `main`，等待 GitHub Pages 部署后匿名验证 JAR / POM 可下载。
