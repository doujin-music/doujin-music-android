# 同人音軌（doujin-music-android）

[doujin-music-archiver](https://github.com/doujin-music/doujin-music-archiver) 的独立 Android 曲库客户端，基于 Kotlin 与 Jetpack Compose 构建。
专注于同人音乐与角色歌的专辑检索、创作者溯源、双语歌词阅读与实体碟信息查询（不包含音频播放或抓轨归档功能）。

## 核心功能

- **多维检索与排序**：支持关键词、社团、作者与数据来源组合筛选，可在曲库、收藏与作者主页切换「默认排序」「最新发行」或「最早发行」。
- **署名与创作者主页**：分别展示专辑级与分轨级职务署名及原曲溯源信息，点击拥有档案的创作者即可进入主页按职务浏览参与作品。
- **多版本与双语对照歌词**：点击音轨右侧「词」按需加载原文、罗马字、翻译与时间轴歌词。
  同时存在原文与译文时默认开启「译」逐行对照（优先中文译文，支持切换译本与单/双语复制）。
- **实体唱片与购碟入口**：查看专辑不同版次的介质、盘号、发行日与条码，区分已核验商品与待核实候选链接，并提供外部商店快捷搜索。
- **离线示例与分库收藏**：未连接服务端时可随时体验内置离线示例曲库。
  本地收藏按服务端地址隔离保存，切换示例或迁移地址不会丢失。

## 连接曲库服务

在应用内打开「设置 → 曲库服务」，填写服务端的 HTTP 或 HTTPS 根地址（例如 `https://music.example.com`）。
地址可保留反向代理路径前缀，无需附加 `/api`，点击「连接并保存」验证加载成功后即生效。
如需体验离线模式，可在同一页面点击「浏览示例」。

- **Android 模拟器本机联调**：填写 `http://10.0.2.2:8787`。
- **USB 真机本机联调**：在电脑端执行 `adb reverse tcp:8787 tcp:8787`，应用内填写 `http://127.0.0.1:8787`。
- **公网部署建议**：使用 HTTPS 并在反向代理或网关层仅放行下列只读 `GET` 接口，将服务端归档与管理接口保持私有。

| 接口 | 用途 |
| --- | --- |
| `/api/catalog` | 浏览、检索、筛选与按发行日期排序专辑 |
| `/api/catalog/tracks` | 加载专辑分轨、职务署名与原曲信息 |
| `/api/catalog/releases` | 加载实体唱片版次、条码与商店链接 |
| `/api/catalog/artist` | 加载创作者主页、职务统计与参与作品 |
| `/api/catalog/lyrics` | 按需读取单首音轨的多版本歌词 |

## 环境要求与构建

- **开发环境**：JDK 21、Android SDK 36（仓库自带 Gradle Wrapper，对应 Gradle 8.13），可直接用 Android Studio 打开根目录。
- **运行系统**：Android 8.0 及以上（`minSdk = 26`）。

在仓库根目录执行构建、单元测试与 Lint 检查：

```sh
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

构建完成后，调试安装包位于 `app/build/outputs/apk/debug/app-debug.apk`。

## 本机调试配置（可选）

可在已被 Git 忽略的 `gradle/catalog/res/values/catalog.xml` 中为本机 `debug` 构建配置默认曲库地址（第一项为默认地址，后续项可填写旧地址用于平滑迁移连接与收藏）：

```xml
<resources>
    <string-array name="catalog_servers" translatable="false">
        <item>https://music.example.com</item>
    </string-array>
</resources>
```

如需在调试包中信任自签名或私有 CA，可在 `gradle/catalog/res/xml/network_security_config.xml` 中仅为对应域名配置信任锚。
公开分发安装包前，请确认未打包任何私人服务地址或证书配置。

## 许可证

本项目基于 [MIT 许可证](LICENSE) 开源。
