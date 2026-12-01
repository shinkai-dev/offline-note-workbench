# Offline Note Workbench

A browser-based Markdown notebook that stores notes locally.

Offline Note Workbench saves notes in the browser's IndexedDB database—not in cloud storage or as files on your computer. It is designed for quick notes you want to keep close at hand, such as work research notes or personal reminders, without creating a document file or placing them in your usual folders or cloud services.

> “Not worth turning into a file, but not something I want in my usual folders or cloud.” A simple place to keep those notes inside your browser.

## Features

- **Single HTML file** — CSS and JavaScript are bundled into one file. Download it and open it in a supported browser.
- **Browser-based storage** — Notes are stored in IndexedDB and are not created as ordinary documents in your folders.
- **Offline use** — No external libraries, CDNs, or APIs are required. The app works without an internet connection.
- **Markdown editing** — Live preview and three layouts: editor, split view, and preview.
- **Note organization** — Full-text search, tags, pinning, sorting, and manual drag-and-drop ordering.
- **History and recovery** — Automatic version history, snapshots, and recovery from the trash.
- **Backup and export** — JSON backup, Markdown/text/HTML export, and CSV note-list export.
- **Personalized display** — Four themes, editor fonts, font size, line spacing, and content width settings.
- **Keyboard control** — Command palette and keyboard shortcuts.
- **English and Japanese UI** — English is the default. Change the display language in Settings; the choice is saved in the browser. First-run guide and Markdown cheat-sheet notes are also created in English when English is selected.

## Getting started

1. Download [`offline-note-workbench.html`](./offline-note-workbench.html).
2. Open the downloaded HTML file in a supported browser.
3. Select **New note** in the sidebar and start writing.

Your notes are saved automatically in the browser. No installation or account is required.

### Where your notes are stored

Notes and settings are stored in IndexedDB in the browser you use. They are not created as ordinary files in your Documents folder.

Data is managed separately for each browser and browser profile. There is no automatic synchronization between browsers or computers.

## Main functionality

### Markdown editor

- Live Markdown preview
- Editor, split, and preview modes
- Headings, bold, italic, strikethrough, and highlight
- Bulleted, numbered, and task lists
- Quotes, code blocks, tables, and links
- Language labels and copy controls for code blocks
- Interactive task lists in the preview
- Find and replace within a note
- Automatic list continuation and indentation handling

### Note management

- Create and duplicate notes
- Full-text search
- Tags and tag filtering
- Pin notes
- Sort by update time, creation time, title, or character count
- Manual drag-and-drop ordering
- Saved views for search and filter conditions
- Move notes to the trash and restore them
- Notes in the trash are automatically deleted after 30 days
- Bulk operations on multiple notes

### History and backup

- Note version history (automatic snapshots every 10 minutes, up to 25 versions)
- Manual snapshots
- Full JSON backup of all notes
- Restore or merge from pasted JSON backup text
- Export individual notes as Markdown, text, or HTML
- Export the note list as CSV (with BOM)
- Backup reminders after a number of changes

### Display and controls

- Light theme
- Dark theme
- Graphite dark theme
- Lime dark theme
- Sans-serif, serif, and monospace editor fonts
- Adjustable font size, line spacing, and maximum content width
- Scroll synchronization in split view
- Focus mode
- Command palette
- English and Japanese interface language

## Keyboard shortcuts

| Action | Shortcut |
|---|---|
| Command palette | `Ctrl + K` / `⌘ + K` |
| Save now | `Ctrl + S` / `⌘ + S` |
| New note | `Alt + N` |
| Find and replace in note | `Ctrl + F` / `⌘ + F` |
| Sidebar search | `/` |
| Bold | `Ctrl + B` / `⌘ + B` |
| Italic | `Ctrl + I` / `⌘ + I` |
| Strikethrough | `Ctrl + Shift + X` / `⌘ + Shift + X` |
| Export menu | `Ctrl + Shift + E` / `⌘ + Shift + E` |
| Toggle view mode | `Ctrl + \` / `⌘ + \` |
| Indent / outdent | `Tab` / `Shift + Tab` |
| Continue list | `Enter` |
| Close / exit focus mode | `Esc` |

`Ctrl` / `⌘` is the modifier key for your operating system.

## Backing up and deleting data

### Backup

In **Settings → Data**, you can back up all notes as JSON. To restore, paste the backup JSON as text into the restore interface.

Browser storage may be cleared by browser settings, private browsing, cleanup utilities, or the environment. Back up important notes regularly.

### Delete all data

In **Settings → Data**, you can delete all app data. A confirmation dialog appears before deletion. The operation removes notes (including those in the trash), version history, saved views, settings, and backup metadata. This cannot be undone. Export a JSON backup first if you need to keep anything.

## Privacy and important notes

- Offline Note Workbench stores notes in the browser's IndexedDB and does not send them to an external server.
- There are no accounts or cloud synchronization.
- Data stored in IndexedDB is not protected by app-level encryption or access controls.
- The app cannot protect notes from other people who can use the same browser profile or access your device.
- This storage method makes notes less visible in ordinary file lists, but it is not a way to securely hide secrets.
- Do not use it to store passwords, credentials, customer data, or confidential information. Follow your organization's information-handling rules when using it for work.
- If browser storage is unavailable, a warning is displayed. In that state, your content may not persist after closing the tab.

## Browser support

Designed for modern desktop browsers that support IndexedDB. When opening an HTML file directly, local-file storage behavior may vary by browser. If a storage warning appears, try another browser or review your browser's local-file settings.

---

# 日本語

ブラウザだけで使える、ローカル保存型のMarkdownメモ帳です。

Offline Note Workbench は、ノートをクラウドや通常のローカルファイルではなく、ブラウザ内のデータベース（IndexedDB）に保存します。仕事中の調査メモや個人的な記録など、ファイルにするほどではないけれど手元に残しておきたい情報を気軽に書き留められます。

> 「ファイルにするほどではない。でも、いつものフォルダやクラウドには置きたくない。」そんな情報をブラウザの中にさっと残すためのメモ帳です。

## 特徴

- **HTMLファイル1つで動作** — CSS・JavaScriptを内包した単一ファイル構成。ダウンロードしてブラウザで開くだけで使えます。
- **ブラウザ内に保存** — ノートはIndexedDBに保存。通常の文書ファイルとしてフォルダに作成されません。
- **オフライン利用** — 外部ライブラリ、CDN、APIへの依存はありません。ネット接続なしで利用できます。
- **Markdown編集** — ライブプレビュー、編集・分割・プレビューの3つの表示モード。
- **ノート管理** — 全文検索、タグ、ピン留め、並び替え、ドラッグによる手動並び替え。
- **履歴と復元** — バージョン履歴の自動保存、スナップショット、ゴミ箱からの復元。
- **バックアップと書き出し** — JSONバックアップ、Markdown・テキスト・HTML形式の書き出し、CSV形式での一覧出力。
- **表示の調整** — 4種類のテーマ、フォント、文字サイズ、行間、本文幅の設定。
- **キーボード操作** — コマンドパレットや各種ショートカット。
- **日英切り替え** — 英語がデフォルト。設定画面から日本語に切り替えでき、選択はブラウザに保存されます。初回作成されるガイドとMarkdownチートシートも、英語選択時は英語で作成されます。

## はじめかた

1. [`offline-note-workbench.html`](./offline-note-workbench.html) をダウンロードします。
2. ダウンロードしたHTMLファイルを、対応ブラウザで開きます。
3. 左側の「新規メモ」からノートを作成し、本文を書き始めます。

入力した内容は自動的にブラウザ内へ保存されます。インストールやアカウント登録は不要です。

### 保存先について

ノートや設定などのデータは、利用しているブラウザのIndexedDBに保存されます。通常のファイルとしてドキュメントフォルダなどに作成されるわけではありません。

保存データはブラウザやプロファイルごとに管理されます。別のブラウザや別のPCへ自動同期する機能はありません。

## 主な機能

### Markdownエディタ

- Markdownのライブプレビュー
- 編集・分割・プレビューの3モード
- 見出し、太字、斜体、取り消し線、ハイライト
- 箇条書き、番号付きリスト、タスクリスト
- 引用、コードブロック、表、リンク
- コードブロックの言語ラベルとコピー操作
- プレビュー上で操作できるタスクリスト
- ノート内検索・置換
- リスト入力の自動継続やインデント操作

### ノート管理

- ノートの新規作成・複製
- 全文検索
- タグ付けとタグによる絞り込み
- ピン留め
- 更新日時、作成日時、タイトル、文字数などによる並び替え
- ドラッグによる手動並び替え
- 検索条件や表示条件を保存するビュー
- ゴミ箱への移動と復元
- ゴミ箱内のノートは30日経過後に自動削除
- 複数ノートの一括操作

### 履歴・バックアップ

- ノートのバージョン履歴（10分ごとの自動保存、最大25世代）
- 任意のスナップショット保存
- JSON形式で全ノートをバックアップ
- JSONバックアップを貼り付けて復元・マージ
- ノート単位でMarkdown・テキスト・HTMLを書き出し
- ノート一覧をCSVで書き出し（BOM付き）
- 変更が一定数たまった際のバックアップ案内

### 表示・操作

- ライトモード
- ダークモード
- ダークモード（グラファイト）
- ダークモード（ライム）
- 本文フォントの切り替え（ゴシック・明朝・等幅）
- 文字サイズ、行間、本文の最大幅の調整
- 分割表示時のスクロール同期
- 集中モード
- コマンドパレット
- 英語・日本語の表示切り替え

## キーボードショートカット

| 操作 | ショートカット |
|---|---|
| コマンドパレット | `Ctrl + K` / `⌘ + K` |
| 今すぐ保存 | `Ctrl + S` / `⌘ + S` |
| 新規メモ | `Alt + N` |
| メモ内検索・置換 | `Ctrl + F` / `⌘ + F` |
| サイドバー検索 | `/` |
| 太字 | `Ctrl + B` / `⌘ + B` |
| 斜体 | `Ctrl + I` / `⌘ + I` |
| 取り消し線 | `Ctrl + Shift + X` / `⌘ + Shift + X` |
| 書き出しメニュー | `Ctrl + Shift + E` / `⌘ + Shift + E` |
| 表示モード切替 | `Ctrl + \` / `⌘ + \` |
| インデント / 解除 | `Tab` / `Shift + Tab` |
| リストの自動継続 | `Enter` |
| 閉じる・集中モード解除 | `Esc` |

※ `Ctrl` / `⌘` は、利用するOSに応じた修飾キーです。

## データのバックアップと全消去

### バックアップ

設定画面の「データ」から、全ノートをJSON形式でバックアップできます。復元するときは、バックアップJSONの内容をテキストとして貼り付けます。

ブラウザのストレージは、ブラウザの設定やプライベートブラウジング、利用環境のクリーンアップなどによって消去される場合があります。大切なノートは定期的にバックアップしてください。

### 全データの削除

設定画面の「データ」から全データを削除できます。確認ダイアログの後、ノート（ゴミ箱内を含む）、バージョン履歴、保存ビュー、設定、バックアップ情報を削除します。この操作は取り消せません。必要なデータは事前にJSONバックアップを取得してください。

## プライバシーと注意事項

- ノートはブラウザのIndexedDBに保存され、アプリから外部サーバーへ送信されません。
- アカウント登録やクラウド同期はありません。
- IndexedDBに保存されたデータは、暗号化やアクセス制限によって保護されるものではありません。
- 同じブラウザプロファイルを利用できる人や、端末自体にアクセスできる人からデータを守る機能はありません。
- 通常のファイル一覧から見つけにくい保存方式ですが、秘密情報を安全に隠すための仕組みではありません。
- パスワード、認証情報、顧客情報、機密情報などの保管には使用しないでください。仕事で利用する場合は、所属組織の情報管理ルールに従ってください。
- ブラウザのストレージが利用できない場合、画面上に警告が表示されます。その状態では内容がタブを閉じた後に保持されない可能性があります。

## 動作環境について

IndexedDBに対応した最新のデスクトップブラウザでの利用を想定しています。HTMLファイルを直接開く方法では、ブラウザによってローカルファイルの保存動作が異なる場合があります。保存に関する警告が表示された場合は、別のブラウザで試すか、利用環境の設定を確認してください。


### v3 localization fix
- Language selection now resolves exact UI catalog entries only; it no longer replaces substrings in text.
- Product name and user-authored note content remain unchanged.
- Japanese remains the default language.


## Language / 言語

Japanese is the default UI language. Choose English or Japanese in Settings. The product name `Offline Note Workbench` and user-authored note content (titles, body, tags) are not translated. / 初期表示は日本語です。設定から English / 日本語を選択できます。製品名とユーザー作成のノート内容は翻訳されません。
