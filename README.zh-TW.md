# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**批次整理，心中有數。**

在 Obsidian Bases 選取筆記，組合多個屬性規則，確認每篇筆記的變更後再套用。所有功能免費，範本數量不限。

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## 選取需要整理的筆記

在原生 Bases 表格拖曳選取區域，按右鍵選擇 **RowStitch · Edit selected notes…**。**Select rows** 可勾選不相鄰的列或全選篩選結果，支援跨頁選取。

![RowStitch · Native Bases](docs/images/native-selection.png)

## 一次選取，多個屬性

支援文字、數字、日期、核取方塊，以及標籤與清單的新增、移除、取代；也可以只填入空值。清單中的逗號與內部連結會完整保留。**Clear value** 清空值但保留屬性；**Remove property** 刪除屬性。

![RowStitch · Edit selection](docs/images/edit-selection.png)

## 預覽、套用、復原

套用前逐篇核對，按鈕顯示實際會變更的篇數。可從結果頁復原，也可在 **Batch history** 逐篇還原最近十個待復原批次，重新啟動後仍保留。移入回收區的筆記可在備份仍存在時還原。

![RowStitch · Preview](docs/images/batch-preview.png)

## 保留常用工作流程

範本可不限數量地儲存、更新與重新命名。支援匯出 CSV 或 Markdown，勾選模式包含顯示欄位與目前公式結果。每個 Base 檢視分別記住顯示模式。移除外掛後，Base 檔案與內嵌表格仍可作為原生表格使用。

![RowStitch · Export selection](docs/images/export-selection.png)

## 安裝

需要 **Obsidian 桌面版 1.15.1 或更新版本**並啟用 Bases。從[最新發行版](https://github.com/tanjialin-labs/rowstitch/releases/latest)下載 **main.js**、**manifest.json**、**styles.css**，放入資料庫內 `.obsidian/plugins/rowstitch/`，再於社群外掛設定啟用 RowStitch。通過審核後，將支援從社群外掛目錄安裝。

## 隱私與授權

外掛在本機執行，不需要帳號或啟用授權，不收集分析資料，不發出背景網路請求。筆記、範本與批次歷程保存在資料庫內，支持用的 QR 碼隨外掛打包。GitHub 連結僅在點選時開啟。原始碼於私人儲存庫維護，公開發行檔案包含可讀的 JavaScript。詳見[授權](LICENSE)與[第三方聲明](THIRD-PARTY-NOTICES.md)。

<a id="support"></a>

如果 RowStitch 已成為你日常的一小部分，我會很開心。[分享一點使用感受](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml)，就是很好的鼓勵。如果你也願意留一點咖啡錢，謝謝你，金額隨意。所有功能始終免費。

<details>
<summary>PayPal</summary>

![PayPal](docs/support/paypal.png)

[PayPal](https://raw.githubusercontent.com/tanjialin-labs/rowstitch/main/docs/support/paypal.png)

</details>

<details>
<summary>支付寶</summary>

<p><img src="docs/support/alipay.png" alt="支付寶" width="224"></p>

</details>

<details>
<summary>微信支付</summary>

<p><img src="docs/support/wechat.png" alt="微信支付" width="224"></p>

</details>
