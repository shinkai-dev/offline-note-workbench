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
- **Backup and export** — JSON backup (download or copy as text), Markdown/text/HTML export, and CSV note-list export.
- **Personalized display** — Four themes, editor fonts, font size, line spacing, and content width settings.
- **Keyboard control** — Command palette and keyboard shortcuts.
- **English and Japanese UI** — English is the default. On first launch, a short dialog points out that the display language can be changed in Settings; the choice is saved in the browser. The first run also creates both English and Japanese versions of the guide and the Markdown cheat sheet (four notes), with the English guide first.

## Getting started

1. Download [`index.html`](./index.html).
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
- Full JSON backup of all notes (download as a file, or copy as text)
- Restore or merge from pasted JSON backup text
- Export individual notes as Markdown, text, or HTML
- Export the note list as CSV (with BOM)
- Backup reminders after a number of changes

### Display and controls

- Light theme
- Dark theme
- Yellow dark theme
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

In **Settings → Data**, you can back up all notes as JSON, either by downloading a file or by copying the backup as text. To restore, paste the backup JSON as text into the restore interface; the app never reads files.

Browser storage may be cleared by browser settings, cleanup utilities, or storage pressure. Notes opened in a private (incognito) window are deleted when the browser closes. Back up important notes regularly.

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

## Localization notes

- UI strings are translated from a catalog where each string is created; the static app shell is matched against the catalog as whole entries only. User-authored note content (titles, bodies, tags) is never processed.
- The product name `Offline Note Workbench` is not translated.
- English is the default language. Choose English or Japanese in Settings.
