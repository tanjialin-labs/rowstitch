# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**批量整理，心中有数。**

在 Obsidian Bases 中选中笔记，组合多个属性规则，确认每篇笔记的变化后再应用。所有功能免费，模板数量不限。

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## 选中需要整理的笔记

在原生 Bases 表格中拖选区域，右键选择 **RowStitch · Edit selected notes…**。选择 **Select rows** 可勾选不相邻的行，或全选筛选结果，支持跨页选择。

![RowStitch · Native Bases](docs/images/native-selection.png)

## 一次选区，多个属性

支持文本、数字、日期、复选框，以及标签和列表的追加、移除、替换；也可以只填充空值。列表中的逗号和内部链接会完整保留。**Clear value** 清空值但保留属性；**Remove property** 删除属性。

![RowStitch · Edit selection](docs/images/edit-selection.png)

## 预览、应用、撤销

应用前逐篇核对，按钮显示实际会改变的篇数。可以从结果页撤销，也可以在 **Batch history** 中逐篇恢复最近十个待撤销批次，重启后仍保留。移入回收站的笔记可在备份仍存在时恢复。

![RowStitch · Preview](docs/images/batch-preview.png)

## 留住常用工作流

模板可不限数量地保存、更新和重命名。支持导出 CSV 或 Markdown，勾选模式会包含显示列和当前公式结果。每个 Base 视图分别记住显示模式。卸载插件后，Base 文件和嵌入表格仍可作为原生表格使用。

![RowStitch · Export selection](docs/images/export-selection.png)

## 安装

需要 **Obsidian 桌面版 1.15.1 或更新版本**并启用 Bases。从[最新发布版](https://github.com/tanjialin-labs/rowstitch/releases/latest)下载 **main.js**、**manifest.json**、**styles.css**，放入库内 `.obsidian/plugins/rowstitch/`，然后在第三方插件中启用 RowStitch。通过审核后，将支持从社区插件目录安装。

## 隐私与许可

插件在本地运行，不需要账号或激活，不收集分析数据，不发起后台网络请求。笔记、模板和批次历史保存在库内，支持二维码随插件打包。GitHub 链接仅在点击时打开。源码在私有仓库维护，公开发行文件包含可读 JavaScript。详见[许可](LICENSE)和[第三方声明](THIRD-PARTY-NOTICES.md)。

<a id="support"></a>

如果 RowStitch 已经成为你日常的一小部分，我会很开心。[分享一点使用感受](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml)，就是很好的鼓励。如果你也愿意留一点咖啡钱，谢谢你，金额随意。所有功能始终免费。

<details>
<summary>PayPal</summary>

![PayPal](docs/support/paypal.png)

[PayPal](https://raw.githubusercontent.com/tanjialin-labs/rowstitch/main/docs/support/paypal.png)

</details>

<details>
<summary>支付宝</summary>

<p><img src="docs/support/alipay.png" alt="支付宝" width="224"></p>

</details>

<details>
<summary>微信支付</summary>

<p><img src="docs/support/wechat.png" alt="微信支付" width="224"></p>

</details>
