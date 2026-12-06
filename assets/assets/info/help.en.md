# MEMDAPP — USER MANUAL

**Document version:** 1.1 (for Memdapp 0.2.7)

---

## 1. WHAT IS MEMDAPP

**Memdapp** is a note editor for working with text and lists. The name comes from "memo drop" — a small note you want to save.

### Key features:
- Two types of notes: text and list.
- **Streams** — collections of notes to combine before exporting into various formats.
- **Spaces** — thematic sections for grouping notes and streams.
- Tags and labels for additional organization.
- Synchronization with Yandex Disk and Google Drive cloud storage (optional).
- Export to TXT, Markdown, HTML, EPUB, DOCX.
- Import from JSON and Google Keep.
- Dark and light themes, customizable font and width.

The application works on **Web**, **Android**, and **Linux**. Synchronization is optional: the application works completely without it, and all notes are stored locally.

---

## 2. INSTALLATION

### 2.1. WEB
Open https://memdapp.github.io/ in your browser. This is a mirror of https://web.memd.space/ — recommended as more stable.

No installation is required. Data is stored locally in the browser (IndexedDB). Synchronization is optional — you can use the app without it (see Section 3). Synchronization requires Yandex or Google authorization (see Section 10).

### 2.2. ANDROID
Download the APK file:
- `arm64` — for most modern devices;
- `armv7` — for older devices.

Files are available on the releases page: https://memdapp.github.io/ or directly from GitHub Releases: https://github.com/memdapp/bin/releases

Allow installation from unknown sources if prompted by the system. After installation, open the application.

### 2.3. LINUX
Two options:
- **`.deb`** — for Debian/Ubuntu and derivatives:
  ```bash
  sudo dpkg -i memdapp-linux-amd64-release.deb
  ```
- **`.tar.gz`** — universal archive:
  ```bash
  tar -xzf memdapp-linux-amd64-release.tar.gz
  ./memdapp
  ```

Files are also available on the releases page (see 2.2).

---

## 3. FIRST LAUNCH

On first launch, the application creates local storage and opens the main screen — the list of notes.

An empty list means there are no notes yet. Tap the **"+"** button in the bottom right corner to create your first note.

On the left (on wide screens) or via the menu button (on narrow screens), the sidebar opens — there you will find:
- Authorization (for syncing with Yandex Disk or Google Drive);
- Streams;
- Additional list;
- Trash;
- Export data, Import data, Downloads;
- Synchronization;
- Information;
- App version.

### 3.1. SYNCHRONIZATION IS OPTIONAL
The application works completely without synchronization. All notes are stored locally on the device. Synchronization is only needed to make the same notes available on multiple devices.

If synchronization is not needed:
- do not connect Yandex or Google authorization;
- to transfer data between devices, use **"Export data"** (Section 12.2) and **"Import data"** (Section 12.3);
- for backups — also use **"Export data"**.

At the same time, all other features (notes, streams, spaces, tags, exporting to files) work in full.

---

## 4. NOTE

A note is the basic unit of content. There are two types:

### 4.1. TEXT
Plain text with formatting: bold, italic, underline, strikethrough, links, lists, quotes, code blocks, headings.

### 4.2. LIST
A checklist of items. For each item, you can set:
- title;
- checkbox (completed / not completed);
- description;
- label;
- date;
- counter;
- link.

Which fields to display is configured in the list menu (**"Field settings"**).

### 4.3. CREATING A NOTE
On the main screen, tap **"+"** and select the type: **"Text"** or **"List"**. The note will be created in the current space.

### 4.4. EDITING
Open a note from the list. In the top bar:
- **"Edit" / "Read-only"** — toggle mode;
- **"Settings"** — document properties (read-only, blur, tags, label, space, date, trash);
- **"List"** — manage streams and additional list;
- **"Download"** — export document (see Section 12);
- **"Customize"** — editor parameters (toolbar, font, width);
- **"Copy"** — copy to clipboard (text, markdown, HTML).

### 4.5. DELETION
In document settings, select **"Move to trash"**. You can restore it from the trash (Section 9.5).

---

## 5. STREAM

A **stream** is a collection of notes. Its main purpose is to combine several notes for export into a single file (EPUB, DOCX, Markdown, HTML, TXT). For example, book chapters or collection articles.

### 5.1. CREATING A STREAM
In the sidebar, select **"Streams" -> "Add stream"**. Or tap **"+"** on the streams screen.

### 5.2. ADDING NOTES TO A STREAM
Open a note -> **"List" -> "Toggle streams"** -> check the desired streams.

### 5.3. SORTING NOTES IN A STREAM
On the stream screen, tap **"Sort"**. Drag and drop notes into the desired order. The order is saved for export.

### 5.4. EXPORTING A STREAM
On the stream screen, tap **"Download"** and choose a format (see Section 12). In EPUB and DOCX, you can enable **"Show headings"** — note titles will then become chapter headings.

---

## 6. SPACES, TAGS, LABELS

### 6.1. SPACE
A thematic section. Notes and streams belong to one space. Switch spaces in the top bar of the main screen (button with the area name).

- **Create a new space:** in the space selection window, enter a name and tap **"Add"**.
- **Grouped spaces:** in settings, there is **"Grouped spaces"** — you can combine several spaces into groups (book, work, home, etc.) for quick switching.

### 6.2. TAGS
A tag is a short label for filtering. One note can have multiple tags. Filter by tags — the hash button in the top bar of the main screen.

### 6.3. LABEL
A label is a single text marker per note (for example, "important", "draft"). Displayed in the note list. Toggled on and off in document settings.

---

## 7. ADDITIONAL LIST

The **additional list** is a sidebar with reference notes that should stay visible while working on another document.

> **Example usage:** you are writing a book. You have a separate note (or several) with a list of characters and their brief descriptions. To keep this list in view while writing text, you add it to the "Additional list" of the current space. The note remains in its own space, but is displayed in the sidebar next to the editor.

### 7.1. HOW TO ADD A NOTE TO THE ADDITIONAL LIST
Open a note -> **"List" -> "Toggle additional materials"** -> check the desired spaces.

Or in the sidebar, select **"Additional list"** — this opens the list of notes added to the current space.

### 7.2. HOW TO REMOVE A NOTE FROM THE ADDITIONAL LIST
In the **"Additional list"** sidebar -> long press on the note -> **"Remove from additional list"**.

### 7.3. HOW IT DIFFERS FROM A STREAM
A stream is a collection for export (notes are combined into a single file). An additional list is reference materials visible in the sidebar while working. A note can be in both a stream and an additional list simultaneously — they are unrelated.

---

## 8. EDITOR

### 8.1. TOOLBAR
By default, the formatting toolbar is at the top. In app settings, you can:
- move the toolbar to the bottom;
- hide the toolbar.

On narrow screens, the toolbar can be swiped left/right.

### 8.2. FORMATTING
Available: bold, italic, underline, strikethrough, link, clear formatting, numbered list, bulleted list, checklist, quote, code block, heading level 3.

### 8.3. DISPLAY SETTINGS
In app settings:
- font: regular or Serif;
- font scale;
- line spacing;
- maximum text width;
- two panes (on wide screens);
- sidebar on the right.

---

## 9. SEARCH AND FILTERS

### 9.1. SEARCH
Magnifying glass button in the top bar of the main screen. Searches by note title and content.

### 9.2. SPACE FILTER
Button with the space name. Shows notes only from the selected space. Long press — toggle "occurred / all" mode.

### 9.3. TAG FILTER
Hash button. Select tags — only notes containing all selected tags will remain. Long press — reset.

### 9.4. SORTING
Arrows button. Sort by title, creation date, modification date, event date. Long press — toggle direction.

### 9.5. TRASH
Trash button. Shows deleted notes and streams. In the trash, you can restore them or delete permanently.

---

## 10. SYNCHRONIZATION

### 10.1. WHY USE IT
Synchronization is optional. The application works completely without it — all notes are stored locally. Synchronization is only needed for working with the same notes across multiple devices.

**Yandex Disk** and **Google Drive** are supported.

### 10.2. CONNECTING AN ACCOUNT

#### 10.2.1. YANDEX
1. In the sidebar, select **"Authorization"**.
2. Tap **"Yandex auth (ru)"** or **"Yandex auth (com)"**.
3. Log in to your Yandex account in the browser.
4. Return to the app — the token will be added automatically.

#### 10.2.2. GOOGLE DRIVE
1. In the sidebar, select **"Authorization"**.
2. Tap **"Google Authorization"**.
3. The app will redirect you to Google. Log in to your account and confirm permissions.
4. After confirmation, you will return to the app via the authorization server. The token will be added automatically.
5. Then select **"Synchronization"** in the sidebar. The sync interface is the same as for Yandex: the "Sync: N" counter, sync restart, cache clearing, and other actions are available in the same way.

For syncing with Google Drive, just like Yandex Disk, an encryption key is required — see Section 11.

### 10.3. ENCRYPTION KEY
Synchronization requires an encryption key — see Section 11. Without a key, synchronization does not work: data on the cloud drive (Yandex Disk or Google Drive) is stored encrypted, and the key is the only way to read it.

The key must be **THE SAME** on all devices syncing with the same cloud drive. If you enter a different key on a new device, it will not be able to read data already saved on the drive by other devices.

Transferring the key to a new device:
- **"Show key QR code"** on the old device -> **"Scan existing key"** on the new device;
- **"Download as file"** (`.memd.key`) on the old device -> **"Load existing key"** on the new device.

For details, see Section 11.3.

### 10.4. HOW IT WORKS
The application periodically checks for changes on the cloud drive and uploads its own. In the sidebar, there is a **"Sync: N"** counter — this is the number of notes waiting to be synced.

If something goes wrong, in the sidebar (long press on **"Synchronization"**) the following are available:
- **"Clear sync cache"**;
- **"Fill sync stack"**;
- **"Restart sync"**.

### 10.5. DISCONNECTING
In the sidebar, tap the current authorization -> **"Clear authorization"**. Data on the cloud drive will remain, but the app will stop working with it until you authorize again and enter the key.

### 10.6. GOOGLE DRIVE NOTES
Synchronization with Google Drive is available in the regular version of the app. A separate "Google Authorization [!DEV]" item is no longer required.

Connection steps:
- **"Authorization" -> "Google Authorization"**;
- redirect to Google;
- sign in to account and confirm permissions;
- return to app via authorization server;
- select **"Synchronization"**.

Visually, working with Google Drive in the app does not differ from working with Yandex Disk. Synchronization also requires an encryption key (Section 11).

---

## 11. ENCRYPTION KEY

### 11.1. PURPOSE
The encryption key is a password used to encrypt data before sending it to cloud storage (Yandex Disk or Google Drive). The cloud service sees only an encrypted set of bytes and cannot read the contents of the notes. Without the key, no one, including Yandex or Google, can read your data.

> **IMPORTANT:** the encryption key is required on **EVERY** device where you want to read data from the cloud drive. Data on the drive is encrypted with a single key. If you enter a different key on a new device (or do not enter one at all), the app cannot decrypt what is already on the drive, and you will see an empty list or a decryption error.

Therefore, when connecting a new device:
- either transfer the existing key (QR code, `.memd.key` file, scanning);
- or, if the key is lost, data on the drive cannot be recovered — you will have to start with a clean drive.

### 11.2. CREATION
1. In the sidebar, select **"Authorization"**.
2. Tap the desired account (Yandex or Google) — key icon.
3. Select **"Generate new key"**.
4. The app will create a random key and save it locally.

### 11.3. SAVING THE KEY
When exporting a key (to a file or QR code), setting a password is mandatory. The key cannot be saved or transmitted in plain text — only encrypted with a password.

This is intentional: if the `.memd.key` file or QR code falls into the hands of a third party, they will not be able to recover the key and read your data on the drive without the password.

The password must contain:
- at least 12 characters;
- letters;
- numbers;
- special characters (`!@#$%^&*`, etc.).

The key can be saved in several ways. In each case, you will be required to set a password:
- **"Show key QR code"** — for transferring to another device via scanning. The QR code contains the password-encrypted key;
- **"Download as file"** (in the QR dialog) — save to a `.memd.key` file. The file contains the password-encrypted key;
- **"Load existing key"** — load from a `.memd.key` file. When loading, you must enter the password used to encrypt the file when saving;
- **"Scan existing key"** — scan a QR code from another device. When scanning, you must enter the password used to encrypt the QR code.

These same methods are used to **TRANSFER** the key to another device. Procedure:
1. On the old device: **"Show key QR code"** or **"Download as file"**.
2. On the new device: **"Scan existing key"** or **"Load existing key"**.
3. Enter the password used to encrypt the file (or used when displaying the QR code).
4. After successful decryption, the key is applied, and data from the cloud drive becomes accessible.

### 11.4. IMPORTANT
- The key cannot be saved or transmitted in plain text. A password is always required. This protects against leaks: even if a `.memd.key` file or QR code is obtained by a third party, it is useless without the password.
- The password for the file/QR code is **NOT the same** as the key itself. The password protects the transfer of the key, while the key encrypts the data on the drive. Do not confuse them.
- If you forget the password for the `.memd.key` file or QR code, it will be impossible to recover the key from that file.
- If you lose the key, data on the cloud drive cannot be recovered. Store the key in a safe place.

When changing the key (**"Overwrite key"**), data on the cloud drive is overwritten with the new key. Afterward, you must update the key on all other devices, otherwise they will not be able to sync.

### 11.5. DELETING THE KEY
**"Delete key"** — the key is removed locally. Access to the cloud drive is lost until you enter the key again.

---

## 12. EXPORT AND IMPORT

### 12.1. EXPORTING A DOCUMENT
Open a note or stream -> **"Download"**. Available formats:
- **TXT** — plain text;
- **Markdown (`.md`)** — text with markup;
- **HTML (`.html`)** — text with HTML markup;
- **EPUB (`.epub`)** — e-book;
- **DOCX (`.docx`)** — Word document.

Options:
- **"Show headings"** — note titles become chapter headings (for EPUB, DOCX, Markdown);
- **"Archive"** — pack into ZIP;
- **"Internal storage"** — save to the app's internal folder (can be downloaded later from "Downloads").

*Note regarding DOCX:* text is exported completely, but some formatting may not be preserved.

### 12.2. EXPORTING DATA (DUMP)
In the sidebar, select **"Export data"**. This is a way to save all notes and streams of the selected space into a single JSON file (or `JSON.ZIP`). Such a file can be:
- saved as a backup;
- transferred to another device;
- imported back into the application.

Options:
- **"Archive"** — pack into ZIP;
- **"Internal storage"** — save to the internal folder;
- space selection;
- stream selection (if selected, only notes included in these streams are exported).

### 12.3. IMPORTING DATA
In the sidebar, select **"Import data"**. Available options:
- **"Import `*.json`, `*.json.zip`"** — import a previously exported dump;
- **"Import JSON from Google Keep"** — import notes from Google Keep (JSON file);
- **"Import ZIP from Google Keep"** — import a Takeout archive from Google Keep.

When importing, notes are added to existing ones. Duplicates (by creation date and id) are skipped.

### 12.4. DOWNLOADS
In the sidebar, select **"Downloads"**. Files saved to internal storage are stored here. They can be:
- opened;
- saved externally (Save as);
- shared (on mobile);
- deleted;
- imported back (if it is a JSON dump);
- deduplicated ("Delete duplicates").

---

## 13. SETTINGS

Opened from the sidebar -> **"Settings"**.

- **Language:** English / Русский.
- **Grouped spaces** — combine spaces into groups.
- **Hide document tags** — hide tags in the note list.
- **Hide document labels** — hide labels in the note list.
- **Navigate to space along with document** — automatically switch space when opening a note.
- **Editor toolbar at bottom** — move the formatting toolbar to the bottom.
- **Hide editor toolbar** — hide the formatting toolbar.
- **Use Serif font** — enable Serif font in the editor.
- **Line spacing** — choose from several values.
- **Font scale** — choose from several values.
- **Maximum width** — limit text width.
- **Two panes enabled** — on wide screens, show two panes (list and editor).
- **Sidebar on the right** — position the sidebar on the right.
- **Developer mode** — for debugging (not needed by regular users).

---

## 14. COMMON ISSUES

### 14.1. "Not syncing"
Check:
- Yandex or Google authorization is completed (sidebar -> Authorization);
- encryption key is entered (key icon next to the account);
- internet connection is active;
- **"Sync: N"** counter in the sidebar — if N > 0, synchronization is in progress or waiting.

If that doesn't help — **"Restart sync"** in the sidebar.

### 14.2. "Forgot encryption key"
The key cannot be recovered. If the key was saved in a `.memd.key` file or QR code — use it. If not — data on the cloud drive cannot be read. Local data (on this device) will remain accessible.

If the key is lost, but it is still saved on another device (and the app works) — transfer the key from that device to the new one (Section 11.3). As long as at least one device remembers the key, data can be recovered.

Separately: if you forgot the password for the `.memd.key` file or QR code, but remember the key itself (or have it on another device) — use the other device or create a new file/QR with a new password. A forgotten file password cannot be recovered.

### 14.3. "Where did my data go"
Check the trash (trash button in the top bar). Deleted notes are stored there until you delete them permanently.

### 14.4. "Cannot open EPUB / DOCX"
Make sure your device has an app for reading EPUB or Word files. Files are saved to the downloads folder or the app's internal storage ("Downloads" section).

### 14.5. "Slow download from GitHub"
Release files on GitHub may download slowly in some regions. Use the mirror on our server:
`https://memd.space/dev/dl/<version>/`

For example:
`https://memd.space/dev/dl/0.2.6/memdapp-linux-amd64-release.deb`

For the web version, use https://memdapp.github.io/ — it is a mirror of https://web.memd.space/, which is more stable.

### 14.6. "Settings were lost"
Settings are stored locally and tied to the device. They are reset when reinstalling the app or clearing browser data. Synchronization does not transfer them.

### 14.7. "How to transfer data to another device"
- **Option 1 (with synchronization):** authorize on the new device, select the same cloud storage (Yandex Disk or Google Drive) as on the old device, and enter the same encryption key.
- **Option 2 (without synchronization):** on the old device, perform **"Export data"** (JSON), transfer the file, and on the new device — **"Import data"**.
