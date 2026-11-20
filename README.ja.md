# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**まとめて整えて、考える余白を。**

Obsidian Bases でノートを選び、複数のプロパティルールを組み合わせ、変更内容を確認してから適用できます。テンプレート数の制限を含め、有料機能はありません。

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## ノートを選ぶ

標準の Bases テーブルで範囲をドラッグし、右クリックで **RowStitch · Edit selected notes…** を開きます。**Select rows** では離れた行や絞り込み結果全体を、ページをまたいで選択できます。

![RowStitch · Native Bases](docs/images/native-selection.png)

## 一つの選択で、複数のプロパティ

テキスト、数値、日付、チェックボックスの設定に対応。タグやリストは追加・削除・置換でき、空の値だけを埋めることもできます。リスト内のコンマや内部リンクは保持されます。**Clear value** は値を空にし、**Remove property** はプロパティ自体を削除します。

![RowStitch · Edit selection](docs/images/edit-selection.png)

## プレビュー、適用、取り消し

ノートごとの変更を確認でき、適用ボタンは実際に変わる件数を表示します。結果画面や **Batch history** から取り消せます。未取り消しの直近10バッチは再起動後も残り、ノート単位で復元できます。削除したノートもバックアップが残っている間は復元できます。

![RowStitch · Preview](docs/images/batch-preview.png)

## いつもの作業を手元に

テンプレートを数の制限なく保存・更新・改名できます。CSV と Markdown の書き出しに対応し、チェックボックス表示では表示列と現在の数式結果を含めます。Base ビューごとの表示モードも記憶します。プラグインを削除しても Base と埋め込み表は標準のテーブルとして使えます。

![RowStitch · Export selection](docs/images/export-selection.png)

## インストール

Bases を有効にした **Obsidian デスクトップ版 1.15.1 以降**が必要です。[最新リリース](https://github.com/tanjialin-labs/rowstitch/releases/latest)から **main.js**、**manifest.json**、**styles.css** を取得し、保管庫の `.obsidian/plugins/rowstitch/` に配置してコミュニティプラグインで有効にします。審査の承認後、公式ディレクトリからインストールできるようになります。

## プライバシーとライセンス

処理はローカルで実行され、アカウントやアクティベーションは不要です。分析データの収集やバックグラウンド通信はありません。ノート、テンプレート、履歴は保管庫内に保存され、支援用QRコードも同梱されています。GitHub リンクは選択時のみ開きます。ソースは非公開で管理し、公開リリースには読める JavaScript を含めます。[ライセンス](LICENSE)と[第三者の権利表記](THIRD-PARTY-NOTICES.md)をご覧ください。

<a id="support"></a>

RowStitch が日々の作業に役立っていると知ることが、何より励みになります。[使い方のお話](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml)も歓迎です。コーヒー代を少し、というお気持ちにも感謝します。金額は自由で、すべての機能は無料のままです。

<details>
<summary>PayPal</summary>

![PayPal](docs/support/paypal.png)

[PayPal](https://raw.githubusercontent.com/tanjialin-labs/rowstitch/main/docs/support/paypal.png)

</details>

<details>
<summary>Alipay</summary>

<p><img src="docs/support/alipay.png" alt="Alipay" width="224"></p>

</details>

<details>
<summary>WeChat Pay</summary>

<p><img src="docs/support/wechat.png" alt="WeChat Pay" width="224"></p>

</details>
