# TabLite v0.13.0-beta.1

**macOS Apple Silicon · Beta**

[下载 DMG / Download DMG](https://github.com/gfushilu07-arch/browsercraft/releases/download/v0.13.0-beta.1/TabLite-0.13.0-beta.1-arm64.dmg) · [ZIP](https://github.com/gfushilu07-arch/browsercraft/releases/download/v0.13.0-beta.1/TabLite-0.13.0-beta.1-arm64-mac.zip) · [源码 / Source](https://github.com/gfushilu07-arch/browsercraft/releases/download/v0.13.0-beta.1/TabLite-0.13.0-beta.1-corresponding-source.tar.gz) · [校验清单 / Checksums](https://github.com/gfushilu07-arch/browsercraft/releases/download/v0.13.0-beta.1/SHA256SUMS.txt)

DMG SHA-256

```text
1699da390d97751eadc09e4ff2d7dca26c2e64362adc5c17eb76318deafddf54
```

TabLite 是一款可以让 Agent 在后台处理网页的 Mac 浏览器。你可以继续使用自己的标签，在任务需要确认时接手操作，再把同一页交还给 Agent。

## 第一次使用

- 在苹果菜单的 **关于本机** 中确认使用 Apple 芯片。这个版本只面向 Apple Silicon Mac。
- 下载 `TabLite-0.13.0-beta.1-arm64.dmg` 和 `SHA256SUMS.txt`。在下载目录打开终端，运行下方命令。逐位对照清单中同名 DMG 的摘要。如果不一致，请勿打开。
- 打开 DMG，将 TabLite 拖入 **应用程序**。也可以选择 ZIP，解压后移动 `TabLite.app`。两种方式任选其一。
- 启动后可以直接跳过设置，或选择语言、空间、图标、标签方向和搜索引擎。可从 Chrome 或 Safari 导入书签和最近 180 天的访问记录。

```sh
shasum -a 256 TabLite-0.13.0-beta.1-arm64.dmg
```

## 建议先试

1. 在地址栏输入 `lite://connect`，进入 **打开 Agent 工作区 → 开始演示**。无需账号或模型，就能看到 Agent 整理三站行程。蓝色水波表示 Agent 正在操作。点击 **接管** 修改第一站，再点 **交还给 Agent** 查看结果。
2. 在同一空间打开文章和研究笔记本，选择一段文字，查找引文并导出带出处的 Markdown。确认分享前检查接收方、内容和完整网址。
3. 在 **更多 → 网页助手…** 选择按需下载内置模型，或连接自己运行的本机服务。桌面 Agent 需另行配对。初次连接建议使用临时会话和只读权限。

## 公测限制与更新

- 需要额外 DRM 认证的流媒体尚未验收，本版不保证可播放。
- 首次跳过设置后，Agent 演示预览曾出现超时。如果遇到空白预览，请从 `lite://connect` 重新打开演示。
- 首次使用 TabLite 需要全新安装。旧版 BrowserCraft 和 Flow 的资料、内部链接和 Agent 授权不会迁移。请保留原浏览器和原始资料，重新配对客户端。
- 各个人资料分开保存浏览数据。匹配的密码候选默认可来自其他个人资料，可在 **设置 → 常规 → 已保存的密码** 中关闭。
- 内置模型需另行下载约 491 MB。内存紧张时，尤其是在使用 CPU 推理时，摘要、翻译和网页对比可能较慢。请核对重要信息。停止任务无法撤回网站已经收到的操作。
- 在 **设置 → 关于** 核对版本与 Beta 渠道，在 **设置 → 常规** 检查更新。首个 TabLite 测试版面向全新安装，跨版本自动更新仍待两个已发布版本实测。`beta-mac.yml` 和 `.blockmap` 文件供更新程序使用。
- 对应源码、依赖锁文件、许可和构建说明见 `TabLite-0.13.0-beta.1-corresponding-source.tar.gz`。

[反馈问题](https://github.com/gfushilu07-arch/browsercraft/issues/new)时请提供版本、macOS 版本、芯片、操作步骤和预期结果。反馈公开可见，请先移除账号、私人网址、配对配置和截图里的敏感信息。

---

## English

TabLite is a Mac browser for working alongside an agent. Keep using your own tabs while it works in the background. Take control of the task when it needs input and return the same page to the agent.

### Install on Apple silicon

Choose **About This Mac** from the Apple menu to check your chip. Download `TabLite-0.13.0-beta.1-arm64.dmg` and `SHA256SUMS.txt`. Run the command above in the download folder. Compare the entire digest with the line for the same DMG. If it differs, do not open the file. Drag TabLite into **Applications**, or unzip `TabLite-0.13.0-beta.1-arm64-mac.zip` and move the app there.

Start fresh. BrowserCraft and Flow data, links and client grants do not migrate. Keep your old browser and data. Setup can import Chrome or Safari bookmarks and the last 180 days of history. Pair your clients again.

### Try a task

Open `lite://connect` and choose **Open Agent workspace → Start demo**. The offline itinerary needs no account or model. Watch for blue ripples while the agent works, take over to edit a stop, then choose **Return to Agent**.

Use the research notebook to save quotations and sources as Markdown. When sharing, check the recipient, content and full URL. For a desktop client, start with a temporary session and read-only access. Stopping a task cannot undo completed website actions.

### Limits and updates

- Streaming services that require additional DRM certification have not been verified.
- The first agent demo preview once timed out after skipping setup. If the preview stays blank, reopen the demo from `lite://connect`.
- Matching passwords from other profiles may appear by default. Change this in **Settings → General → Saved passwords**.
- The optional built-in model downloads about 491 MB. Summaries, translations and page comparisons can slow down under memory pressure, especially with CPU inference. Check important details. You can also connect a local service you run yourself.
- Check **Settings → About** for the version and Beta channel. Check for updates under **Settings → General**. This first beta targets fresh installs. Cross-version updates still require two published TabLite versions for testing. The updater uses `beta-mac.yml` and the `.blockmap` files.
- Find the source, dependency lockfile, licenses and build steps in `TabLite-0.13.0-beta.1-corresponding-source.tar.gz`.

[Report an issue](https://github.com/gfushilu07-arch/browsercraft/issues/new) with the app version, macOS version, chip, steps and expected result. Reports are public. Remove account details, private URLs, client configuration and sensitive information from screenshots.
