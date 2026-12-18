# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**まとめて整えて、考える余白を。**

Obsidian Bases でノートを選び、複数のプロパティルールを組み合わせ、変更内容を確認してから適用できます。テンプレート数の制限を含め、有料機能はありません。

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## ノートを選ぶ

標準の Bases テーブルでステータス列をドラッグし、右クリックから **RowStitch · Edit selected notes…** を選ぶと、その列のプロパティが開きます。離れた行は **Select rows** で選択します。Shift キーを押しながらチェックボックスをクリックすると、ページをまたいで範囲選択できます。別の行を右クリックしても選択は残ります。

3 件のノートで試してみましょう。ステータスを「確認中」に設定し、**Condition** に元の値「下書き」を入力します。さらにタグ `spring-index` を追加します。全件にタグが付き、下書きだけが確認中に変わります。**Preview changes** で確認して適用し、**Undo this batch** で元に戻せます。

**More actions → Export CSV / Export Markdown** では、どちらの選択方法でも表示列と数式の結果が初期設定です。列名を確認し、必要に応じてノートのプロパティやファイルパスを選べます。ビューを取得できない場合は列を選択してください。書き出すのは保存済みの値です。

![RowStitch · Native Bases](docs/images/native-selection.png)

## 一つの選択で、複数のプロパティ

テキスト、数値、日付、チェックボックスは元の値と照合し、リストとタグは項目単位で照合します。**Fill empty** は空欄だけを埋めます。**Clear value** はキーを残し、**Remove property** はプロパティを削除します。コンマを含む項目もプレビューで区別できます。

![RowStitch · Edit selection](docs/images/edit-selection.png)

## プレビュー、適用、取り消し

プレビューは名前やパスで検索し、変更やスキップを絞り込めます。絞り込みは表示だけに反映され、**Apply** には変更する全件数が表示されます。1 件だけ戻すには **More actions → Batch history** で検索し、**Undo only this note** を選びます。再起動後も未取り消しの直近 10 バッチが残ります。削除したノートはバックアップが残っていれば復元できます。

![RowStitch · Preview](docs/images/batch-preview.png)

## いつもの作業を手元に

テンプレートには条件と値も保存されます。テンプレートや前回のルールを読み込んだ後は **Restore previous rules** で編集中のルールに戻せます。表示モードはビューごとに記憶され、無効化後も標準のテーブルが使えます。

![RowStitch · Export selection](docs/images/export-selection.png)

## インストール

**Obsidian デスクトップ版 1.15.1 以降** で Bases を有効にします。**設定 → コミュニティプラグイン → 閲覧** で **RowStitch** を検索し、インストールして有効にします。手動の場合は[最新リリース](https://github.com/tanjialin-labs/rowstitch/releases/latest)の **main.js**、**manifest.json**、**styles.css** を保管庫の `.obsidian/plugins/rowstitch/` に配置します。

## プライバシーとライセンス

処理はローカルで実行され、アカウントやアクティベーションは不要です。分析データの収集やバックグラウンド通信はありません。ノート、テンプレート、履歴は保管庫内に保存され、支援用QRコードも同梱されています。GitHub リンクは選択時のみ開きます。ソースは非公開で管理し、公開リリースには読める JavaScript を含めます。[ライセンス](LICENSE)と[第三者の権利表記](THIRD-PARTY-NOTICES.md)をご覧ください。

<a id="support"></a>

RowStitch が日々の作業に役立っていると知ることが、何より励みになります。[使い方のお話](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml)も歓迎です。コーヒー代を少し、というお気持ちにも感謝します。金額は自由で、すべての機能は無料のままです。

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
