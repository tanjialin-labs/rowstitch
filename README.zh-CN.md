# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**批量整理，心中有数。**

在 Obsidian Bases 中选中笔记，组合多个属性规则，确认每篇笔记的变化后再应用。所有功能免费，模板数量不限。

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## 选中需要整理的笔记

在原生 Bases 表格里沿状态列拖选，右键点 **RowStitch · 批量整理…（Edit selected notes…）**，面板会自动带入该属性。选不连续的行时，点 **勾选行（Select rows）**，按住 Shift 点击复选框可跨页连选。右键其他行时也能单独编辑这一篇，保留原选区。

选三篇笔记试试。例如，将状态设为 `In review`，点 **条件（Condition）**，填入原值 `Draft`，再给标签追加 `spring-index`。三篇都会带上这个标签，只有原状态为 `Draft` 的笔记会改变状态。展开 **逐篇预览（Preview changes）**，应用后点 **撤销本次整理（Undo this batch）** 即可恢复。

在 **更多操作 → 导出 CSV / 导出 Markdown** 中，两种选区默认都导出当前可见列和公式结果。导出前可核对列名，或切换到 **自选笔记属性（Choose note properties）** 并单独勾选文件路径。无法读取视图时需手动选列。导出使用已保存的值，不包含尚未应用的规则。

![RowStitch · Native Bases](docs/images/native-selection.png)

## 一次选区，多个属性

文本、数字、日期和复选框按原值匹配，列表和标签按完整项目匹配。**只补空白** 保留已有值。**清空值** 保留属性名，**删除属性** 则移除整个属性。列表预览逐项显示，含逗号的项目也能看清。

![RowStitch · Edit selection](docs/images/edit-selection.png)

## 预览、应用、撤销

按名称或路径搜索预览，点 **将修改** 或 **跳过** 查看对应的笔记。筛选只改变预览范围，应用按钮显示实际修改总数。要单独恢复一篇，打开 **更多操作 → 批次历史（Batch history）**，搜索后点 **仅撤销此篇（Undo only this note）**。重启后仍可撤销最近十个待处理批次，已删除笔记需要保留回收站备份才能恢复。

![RowStitch · Preview](docs/images/batch-preview.png)

## 留住常用工作流

模板会保存条件和目标值。套用模板或复用上次规则后，可点 **恢复上一步规则** 找回草稿。每个 Base 视图分别记住显示模式。停用插件后，表格和嵌入文档仍可用原生视图打开。

![RowStitch · Export selection](docs/images/export-selection.png)

## 安装

需要 **Obsidian 桌面版 1.15.1 或更新版本**，并启用 Bases。在 **设置 → 第三方插件 → 浏览** 里搜索 **RowStitch**，安装并启用。手动安装时，从[最新发布版](https://github.com/tanjialin-labs/rowstitch/releases/latest)下载 **main.js**、**manifest.json** 和 **styles.css**，放入库内 `.obsidian/plugins/rowstitch/`。

## 隐私与许可

插件在本地运行，不需要账号或激活，不收集分析数据，不发起后台网络请求。笔记、模板和批次历史保存在库内，支持二维码随插件打包。GitHub 链接仅在点击时打开。源码在私有仓库维护，公开发行文件包含可读 JavaScript。详见[许可](LICENSE)和[第三方声明](THIRD-PARTY-NOTICES.md)。

<a id="support"></a>

如果 RowStitch 已经成为你日常的一小部分，我会很开心。[分享一点使用感受](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml)，就是很好的鼓励。如果你也愿意留一点咖啡钱，谢谢你，金额随意。所有功能始终免费。

<details>
<summary>PayPal</summary>

<p><img src="docs/support/online-wallet.png" alt="PayPal" width="224"></p>

</details>

<details>
<summary>支付宝</summary>

<p><img src="docs/support/alipay.png" alt="支付宝" width="224"></p>

</details>

<details>
<summary>微信支付</summary>

<p><img src="docs/support/wechat.png" alt="微信支付" width="224"></p>

</details>
