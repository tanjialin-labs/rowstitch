# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**批次整理，心中有數。**

在 Obsidian Bases 選取筆記，組合多個屬性規則，確認每篇筆記的變更後再套用。所有功能免費，範本數量不限。

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## 選取需要整理的筆記

在原生 Bases 表格的狀態欄拖曳選取，按右鍵選 **RowStitch · Edit selected notes…**，編輯器會帶入該屬性。用 **Select rows** 勾選不相鄰的列，按住 Shift 點選核取方塊可跨頁連選。按右鍵單獨編輯其他列也會保留選取範圍。

選三篇筆記試試。將狀態設為「待審」，在 **Condition** 填入原值「草稿」，再附加標籤 `spring-index`。三篇都會加上標籤，只有草稿改變狀態。展開 **Preview changes**，套用後點 **Undo this batch** 即可復原。

從 **More actions → Export CSV / Export Markdown** 匯出時，兩種選取方式預設都採用可見欄位和公式結果。可核對欄名、自選筆記屬性，另行勾選檔案路徑。無法讀取檢視時需自行選欄。只會匯出已儲存的值。

![RowStitch · Native Bases](docs/images/native-selection.png)

## 一次選取，多個屬性

文字、數字、日期與核取方塊依原值比對，清單和標籤依完整項目比對。**Fill empty** 只填空值。**Clear value** 保留屬性名稱，**Remove property** 移除整個屬性。預覽會分開顯示清單項目，包括含逗號的項目。

![RowStitch · Edit selection](docs/images/edit-selection.png)

## 預覽、套用、復原

可依名稱或路徑搜尋預覽、只看變更或略過的筆記。篩選只影響預覽，套用按鈕會顯示變更總數。在 **More actions → Batch history** 搜尋後點 **Undo only this note** 即可單篇復原。重新啟動後仍保留最近十個待復原批次。只要備份仍在，就能還原刪除的筆記。

![RowStitch · Preview](docs/images/batch-preview.png)

## 保留常用工作流程

範本會儲存條件與目標值。套用範本或重用上次規則後，點 **Restore previous rules** 可找回草稿。每個 Base 檢視會記住顯示模式，停用後仍可使用原生表格。

![RowStitch · Export selection](docs/images/export-selection.png)

## 安裝

請在 **Obsidian 桌面版 1.15.1 或更新版本** 啟用 Bases。到 **設定 → 社群外掛 → 瀏覽** 搜尋 **RowStitch**，安裝並啟用。手動安裝時，將[最新版本](https://github.com/tanjialin-labs/rowstitch/releases/latest)的 **main.js**、**manifest.json** 和 **styles.css** 放入儲存庫內的 `.obsidian/plugins/rowstitch/`。

## 隱私與授權

外掛在本機執行，不需要帳號或啟用授權，不收集分析資料，不發出背景網路請求。筆記、範本與批次歷程保存在資料庫內，支持用的 QR 碼隨外掛打包。GitHub 連結僅在點選時開啟。原始碼於私人儲存庫維護，公開發行檔案包含可讀的 JavaScript。詳見[授權](LICENSE)與[第三方聲明](THIRD-PARTY-NOTICES.md)。

<a id="support"></a>

如果 RowStitch 已成為你日常的一小部分，我會很開心。[分享一點使用感受](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml)，就是很好的鼓勵。如果你也願意留一點咖啡錢，謝謝你，金額隨意。所有功能始終免費。

<details>
<summary>PayPal</summary>

<p><img src="docs/support/online-wallet.png" alt="PayPal" width="224"></p>

</details>

<details>
<summary>支付寶</summary>

<p><img src="docs/support/alipay.png" alt="支付寶" width="224"></p>

</details>

<details>
<summary>微信支付</summary>

<p><img src="docs/support/wechat.png" alt="微信支付" width="224"></p>

</details>
