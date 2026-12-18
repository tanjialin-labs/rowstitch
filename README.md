# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**Bulk editing, with room to think.**

Select notes in Obsidian Bases, combine property rules, and see exactly what will change before applying them. All features are free, including unlimited templates.

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## Select your notes

Drag down **Status** in a native Bases table and right-click **RowStitch · Edit selected notes…**. The editor starts with the property you clicked. For scattered rows, choose **Select rows**. Shift-click a checkbox to extend the range across pages. Right-click another row to edit it alone without losing the selection.

Try this on three notes. Set Status to `In review`, add a **Condition** of `Draft`, then append `spring-index` to Tags. Every note gets the tag. Only drafts change status. Open **Preview changes**, apply, then choose **Undo this batch** to try it again.

**More actions → Export CSV / Export Markdown** uses saved values and defaults to the visible columns, including formulas, from either selection mode. Review the column names or choose note properties and optionally include the file path. If the view is unavailable, select columns explicitly.

![RowStitch · Native Bases](docs/images/native-selection.png)

## One selection, several properties

Text, numbers, dates and checkboxes support exact conditions. Lists and tags match a whole item. **Fill empty** keeps existing values. **Clear value** keeps the key and **Remove property** deletes it. In the preview, individual list items have separate labels, including items with commas.

![RowStitch · Edit selection](docs/images/edit-selection.png)

## Preview, apply, undo

Search the preview by name or path and filter to changes or skipped notes. Filters only change what you see. **Apply** counts every note that will change. For a single note, open **More actions → Batch history**, search and choose **Undo only this note**. The last ten pending batches survive restarts. Deleted notes can be restored while their backup exists.

![RowStitch · Preview](docs/images/batch-preview.png)

## Keep your workflow close

Templates save conditions and values. **Restore previous rules** brings back your draft after loading a template or reusing the last rules. Each Base view remembers its display mode. Disabling RowStitch leaves native tables readable.

![RowStitch · Export selection](docs/images/export-selection.png)

## Installation

Enable Bases on **Obsidian Desktop 1.15.1 or later**. Open **Settings → Community plugins → Browse**, search for **RowStitch**, then install and enable it. For manual installation, copy **main.js**, **manifest.json** and **styles.css** from the [latest release](https://github.com/tanjialin-labs/rowstitch/releases/latest) into `.obsidian/plugins/rowstitch/` in your vault.

## Privacy and license

RowStitch runs locally: no account, activation, analytics or background network requests. Notes, templates and batch history stay in your vault. Support images are bundled. Links to GitHub open only when selected. Source is maintained privately; public releases include readable JavaScript. See the [license](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md).

<a id="support"></a>

Knowing RowStitch has a place in your day means a lot. [A note about how you use it](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml) is always welcome. If you feel like leaving a little coffee money, thank you — any amount is appreciated. Every feature stays free.

<details>
<summary>PayPal</summary>

<p><img src="docs/support/online-wallet.png" alt="PayPal" width="224"></p>

</details>

<details>
<summary>Alipay</summary>

<p><img src="docs/support/alipay.png" alt="Alipay" width="224"></p>

</details>

<details>
<summary>WeChat Pay</summary>

<p><img src="docs/support/wechat.png" alt="WeChat Pay" width="224"></p>

</details>
