# RowStitch

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [Deutsch](README.de.md)

**Gemeinsam ordnen. Mit Überblick.**

Wähle Notizen in Obsidian Bases aus, kombiniere Eigenschaftsregeln und prüfe jede Änderung vor dem Anwenden. Alle Funktionen sind kostenlos, auch unbegrenzt viele Vorlagen.

![RowStitch · Story Ledger](docs/images/story-ledger.png)

## Notizen auswählen

Markiere in einer nativen Bases-Tabelle mehrere Zellen der Statusspalte und wähle per Rechtsklick **RowStitch · Edit selected notes…**. Die angeklickte Eigenschaft ist bereits ausgewählt. Mit **Select rows** kannst du einzelne Zeilen markieren und mit Umschalt-Klick einen Bereich über mehrere Seiten auswählen. Ein Rechtsklick auf eine andere Zeile lässt die Auswahl bestehen.

Probiere es mit drei Notizen aus. Setze den Status auf „In Prüfung“, gib unter **Condition** den bisherigen Wert „Entwurf“ ein und ergänze das Tag `spring-index`. Alle drei erhalten das Tag. Nur Entwürfe wechseln den Status. Prüfe **Preview changes**, wende die Regeln an und wähle **Undo this batch**.

**More actions → Export CSV / Export Markdown** exportiert gespeicherte Werte. Beide Auswahlarten verwenden standardmäßig die sichtbaren Spalten samt Formelergebnissen. Prüfe die Spalten oder wähle Eigenschaften und optional den Dateipfad aus. Ist die Ansicht nicht verfügbar, wählst du die Spalten selbst.

![RowStitch · Native Bases](docs/images/native-selection.png)

## Eine Auswahl, mehrere Eigenschaften

Text, Zahlen, Datumswerte und Kontrollkästchen werden auf Gleichheit geprüft, Listen und Tags auf einen vollständigen Eintrag. **Fill empty** füllt nur leere Werte. **Clear value** behält den Schlüssel, **Remove property** entfernt ihn. Die Vorschau zeigt Listeneinträge mit Kommas als Einheit.

![RowStitch · Edit selection](docs/images/edit-selection.png)

## Vorschau, Anwenden, Rückgängig

Durchsuche die Vorschau nach Namen oder Pfad und filtere nach Änderungen oder übersprungenen Notizen. Die Filter wirken nur auf die Anzeige. **Apply** zählt alle Änderungen auf Notizebene. Unter **More actions → Batch history** kannst du mit **Undo only this note** eine einzelne Notiz wiederherstellen. Die letzten zehn offenen Stapel bleiben nach einem Neustart erhalten. Gelöschte Notizen lassen sich wiederherstellen, solange die Sicherung existiert.

![RowStitch · Preview](docs/images/batch-preview.png)

## Deinen Ablauf griffbereit halten

Vorlagen speichern auch Bedingungen und Zielwerte. Mit **Restore previous rules** holst du deinen Entwurf zurück, nachdem du eine Vorlage oder die letzten Regeln geladen hast. Jede Ansicht merkt sich ihren Anzeigemodus. Native Tabellen bleiben auch ohne RowStitch lesbar.

![RowStitch · Export selection](docs/images/export-selection.png)

## Installation

Aktiviere Bases in **Obsidian Desktop ab 1.15.1**. Suche unter **Einstellungen → Community-Erweiterungen → Durchsuchen** nach **RowStitch**, installiere und aktiviere die Erweiterung. Für die manuelle Installation kopiere **main.js**, **manifest.json** und **styles.css** aus der [aktuellen Version](https://github.com/tanjialin-labs/rowstitch/releases/latest) in `.obsidian/plugins/rowstitch/` in deinem Vault.

## Datenschutz und Lizenz

RowStitch arbeitet lokal, ohne Konto, Aktivierung, Nutzungsanalyse oder Netzwerkanfragen im Hintergrund. Notizen, Vorlagen und Verlauf bleiben im Vault. Die QR-Codes sind enthalten. GitHub-Links öffnen sich nur beim Anklicken. Der Quellcode wird privat verwaltet; öffentliche Veröffentlichungen enthalten lesbares JavaScript. Es gelten die [Lizenz](LICENSE) und die [Drittanbieterhinweise](THIRD-PARTY-NOTICES.md).

<a id="support"></a>

Zu wissen, dass RowStitch einen Platz in deinem Alltag hat, bedeutet mir viel. [Ein paar Worte über deinen Einsatz](https://github.com/tanjialin-labs/rowstitch/issues/new?template=share-your-story.yml) sind immer willkommen. Wenn du etwas Kaffeegeld dalassen möchtest: Danke, jeder Betrag freut mich. Alle Funktionen bleiben kostenlos.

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
